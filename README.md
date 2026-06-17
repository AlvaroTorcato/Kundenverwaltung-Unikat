# Kundenverwaltung (Customer Management System)

A professional FileMaker application designed for centralized management of corporate clients and their corresponding contact persons. This software focuses on smooth daily master data maintenance, offering an intuitive interface, efficient real-time filtering, and native error handling.

## Database Schema & Architecture

The database consists of two primary tables linked via a relational inner join, utilizing global fields for UI state management and filtering.

### 1. company Table (20 Fields)
Represents the corporate clients and holds administrative, contact, financial, and global state utility fields.

* **id** (Number): Primary Key. Indexed, Auto-enter Serial, Auto-enter Calculation replaces existing value, Can't Modify Auto, Required Value, Unique.
* **name** (Text): Company Name. Indexed, Required Value, Unique.
* **street** (Text): Street Address. Required Value.
* **zip_code** (Text): Postal Code. Required Value.
* **city** (Text): City/Locality. Required Value.
* **country** (Text): Country. Required Value.
* **phone_number** (Text): Main corporate phone.
* **email** (Text): General corporate email.
* **atu** (Text): ATU/VAT Number.
* **iban** (Text): Bank Account IBAN.
* **bic** (Text): Bank SWIFT/BIC.
* **bank** (Text): Bank Institution Name.
* **account_holder** (Text): Bank Account Owner Name.
* **CreationTimestamp** (Timestamp): Creation Timestamp (Date and Time), Can't Modify Auto, Required Value, 4-Digit Year Date.
* **CreatedBy** (Text): Creation Account Name, Can't Modify Auto, Required Value.
* **ModificationTimestamp** (Timestamp): Modification Timestamp (Date and Time), Can't Modify Auto, Required Value, 4-Digit Year Date.
* **ModifiedBy** (Text): Modification Account Name, Can't Modify Auto, Required Value.
* **g_search** (Text): Global field used to store the active live-search company query string.
* **g_filter_name** (Text): Global field used to filter contact persons by first name.
* **g_filter_lastname** (Text): Global field used to filter contact persons by last name.

### 2. contacts Table (14 Fields)
Represents individual contact individuals associated with a customer company.

* **id** (Number): Primary Key. Indexed, Auto-enter Serial, Auto-enter Calculation replaces existing value, Can't Modify Auto, Required Value, Unique.
* **first_name** (Text): Contact first name. Required Value.
* **last_name** (Text): Contact last name. Required Value.
* **phone_number** (Text): Direct phone line.
* **email** (Text): Direct email address.
* **CreationTimestamp** (Timestamp): Creation Timestamp, Can't Modify Auto, Required Value, 4-Digit Year Date.
* **CreatedBy** (Text): Creation Account Name, Can't Modify Auto, Required Value.
* **ModificationTimestamp** (Timestamp): Modification Timestamp, Can't Modify Auto, Required Value, 4-Digit Year Date.
* **ModifiedBy** (Text): Modification Account Name, Can't Modify Auto, Required Value.
* **company_id** (Number): Foreign Key referencing `company::id`. Indexed.
* **g_new_firstname** (Text/Global): Global storage utility for the inline creation row first name input field.
* **g_new_lastname** (Text/Global): Global storage utility for the inline creation row last name input field.
* **g_new_phone** (Text/Global): Global storage utility for the inline creation row phone input field.
* **g_new_email** (Text/Global): Global storage utility for the inline creation row email input field.

### 3. Relationships Graph
* **Join Criteria:** `company::id = contacts::company_id`
* **Type:** One-to-Many relationship (1 Company can possess 0 to multiple Contacts).
* **Behavior:** When a specific company is selected in the master layout context, FileMaker relies on this criteria link to seamlessly populate and isolate rows within the child contacts layout/portal.

---

## Technical Script Documentation

This application relies on a modular script architecture designed to decouple operations, maintain context, optimize client-side responsiveness, and enforce rigorous transactional integrity.

### Company Operations

#### `create_new_company`
Triggered by the blue "Neuen Kunden anlegen" button. Instantiates a blank slate for entry.
* **Workflow:** Calls `New Record/Request` to generate an empty record instance. Sets the global state variable `$$is_new_company = 1` and forces an object-level refresh on `btn_cancel_company` to seamlessly toggle its structural visibility.

#### `cancel_company_creation`
Triggered by the dynamic "Erstellung abbrechen" button to rollback accidental or incomplete company creation routines.
* **Workflow:** Activates error capture mode and executes `Revert Record/Request [With dialog: Off]` to silently discard the uncommitted background record. Disposes of state memory by setting `$$is_new_company = ""` and refreshes the window context.

#### `on_company_commit`
Bound to the layout's structural `OnRecordCommit` script trigger. Serves as the central gatekeeper for data validation before transactions persist.
* **Validation Tree:** Validates that all critical business fields are present (`name`, `street`, `zip_code`, `city`, `country`).
* **Abort Logic:** If any of these fields evaluate to empty, it suppresses default error bubbling, presents a customized dialog (`"Bitte füllen Sie alle Pflichtfelder aus!"`), and halts transactional completion by issuing an explicit `Exit Script [Text Result: 0]`.
* **Success Path:** If validation flags pass cleanly, it flushes out the state variable tracking (`$$is_new_company = ""`), refreshes the cancellation button state, and terminates smoothly with `Exit Script [Text Result: 1]`.

#### `g_search`
Invoked on every keystroke trigger inside the search workspace field to deliver an advanced, real-time query experience.
* **Cursor Continuity:** Persists selections (`$start` and `$size`) to secure steady typing behavior. Wildcards queries using `*` syntax.
* **Error Handling:** Employs `Set Error Capture [On]` to trap structural search failures. If no matches exist (`LastError = 401`), it flags `$$no_results = 1` to surface a localized "Keine Ergebnisse gefunden" notification. Otherwise, it purges the alert state flag.

#### `cancel_search`
Clears out the active active global search text criteria field (`company::g_search`), invokes a structural `Show All Records` block, flushes out stale visibility state flags (`$$no_results = ""`), and updates layout object tracking elements.

### Contact Operations

#### `add_contact`
Handles validation, layout bridging, error interception, and entry commit for inserting a new contact record.
* **Transactional Safeguards:** Activates strict error capturing (`Set Error Capture [On]`). Copies user text arrays from layout global fields into decoupled local variables before bridging table contexts.
* **Data Persistence:** Dispatches focus into background table layout contexts, instantiates the row, assigns foreign key mappings (`company_id`), and commits the state silently via `Commit Records/Requests [With dialog: Off]`.
* **Validation Exception Interception:** Inspects `Get ( LastError )`. If a constraints validation rule fails (missing required values), it interrupts execution, displays an explicit message (`"Vorname und Nachname sind Pflichtfelder!"`), executes `Revert Record/Request` to clean up database allocations, and drops out early without destroying the user's unfinished inputs on the global interface.
* **Clean-up Phase:** If fully completed, flushes global creation inputs and refreshes the object target `"portal"`.

#### `cancel_contact`
Flushes the inline contact creation interface fields, resetting global entry text properties to clean empty strings (`""`).

#### `delete_contact`
Triggered by the trash icon inside the contact portal row to fulfill security verification specifications.
* **Workflow:** Triggers a modal dialog prompt (`"Ansprechpartner wirklich löschen?"`). If the user confirms selection choice 1 ("Ja"), it executes `Delete Portal Row [With dialog: Off]` to safely remove the targeted entity row.

#### `filter_contacts`
Dynamically narrows down child contact records based on asynchronous keystroke tracking variables inside First Name or Last Name inputs.

#### `reset_contact_filter`
Resets the contact grid back to baseline state by purging search filter strings, garbage-collecting memory pointers (`$$text_firstname` and `$$text_lastname`), and triggering an object redraw command on target `"portal"`.

#### `select_company`
Triggered by an explicit click action on the corporate `name` field object inside the search portal row (as shown in image_88147d.png). This script overrides default portal row navigation to programmatically update the main interface context and automatically dismiss the search workspace overlay (image_8814db.png).

* **Workflow:**
  1. **Context Capture:** Stores the targeted company identifier into a local variable (`$company_id`) using the active portal row context (`company::id`).
  2. **Record Navigation:** Executes a `Go to Related Record` block pointing back to the `company` base table occurrence using the `<Current Layout>`, instantly shifting the background focus to the selected corporate client master file.
  3. **State Housekeeping:** Clears out the global search field criteria string (`company::g_search`) to ensure a fresh, empty query interface upon subsequent interactions.
  4. **Automatic Dismissal:** Calls the native `Close Popover` step to smoothly collapse and close the search results pop-over pane without requiring additional manual clicks from the user.
  5. **Cache Flushing:** Forces a comprehensive interface redraw via `Refresh Window [Flush cached join results]`, purging internal database cache memories to guarantee that the secondary contacts portal, data fields, and calculation utilities instantly reflect the newly selected entity.

---

## User Interface Configuration Details

### Conditional Visibility Tooling
* **Search Alert Element:** The warning text block `"Keine Ergebnisse gefunden"` inside the company search pop-over contains the object definition:
  ```text
  Hide object when: $$no_results ≠ 1
  ```
* **Dynamic Company Cancellation Button:** Located directly adjacent to the creation module button. It appears only when creation states are active and fields remain uncommitted:
  ```text
  Hide object when: 
  $$is_new_company ≠ 1 
  or 
  ( 
    not IsEmpty ( company::name ) and 
    not IsEmpty ( company::street ) and 
    not IsEmpty ( company::zip_code ) and 
    not IsEmpty ( company::city ) and 
    not IsEmpty ( company::country )
  )
  ```

### Object Naming Matrix
* Contact Grid Portal Object Name: `portal`
* Search Dropdown Portal Object Name: `portal_search`
* Dynamic Alert Object Name: `text_no_results`
* Company Cancel Button Object Name: `btn_cancel_company`

### Registered System Script Triggers
* **Layout Trigger:** `OnRecordCommit` maps directly to the `on_company_commit` validation engine script.
* **Pop-over Trigger:** `OnPopoverClose` references the `cancel_search` script to perform systematic interface state cleanup operations.