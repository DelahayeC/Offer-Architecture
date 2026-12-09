# Draft: Configure allowed usage-segmentation values

**Status:** Draft for PM review; not published to Jira.

**Jira summary:** Configure allowed usage-segmentation values per Sport/Market × Product Nature

Based on the PM's brief; no Figma design was provided.

### 📖 Story

**As a** Sport Leader or DOI editing an Offer Architecture

**I want to** select which values from an assigned usage segmentation are allowed for each Sport/Market × Product Nature

**In order to** define a governed allowlist that can later simplify value selection in SPARK and help prevent invalid references.

### 📈 ROI, Added value

* **Value-creation lever 1:** Prepare a smaller, relevant set of values for SPARK selection, reducing the effort of navigating large referentials such as the 250+ “age” values. This benefit requires a future SPARK integration.
* **Value-creation lever 2:** Enable SPARK to prevent references to values not allowed by the architecture once it consumes the allowlist. That prevention is not delivered by this story alone.

### ✅ Acceptance criteria

* For each Sport/Market × Product Nature with an assigned usage segmentation, an existing Offer Architecture editor can configure allowed values.
* The editor can search/filter and multi-select values, including when the DDFS referential contains 250+ values.
* Selectable values come only from the associated DDFS usage-segmentation referential; users cannot create values in Offer Architecture.
* New and existing architecture entries start with no values allowed. The editor’s saved selections persist and can be changed later.
* A selection applies only to its own Sport/Market × Product Nature; editing one entry does not change another.
* Search and selection controls are keyboard-operable, expose clear labels, and make selected states perceivable to assistive technology.

### 📝 Details

* Retain existing architecture editing permissions; this story does not add new editor roles.
* The brief does not specify the control’s placement or visual design. UX should define those details, including the empty state.
* SPARK filtering and validation are out of scope for this story; configuring the allowlist alone will not change what users can reference in SPARK.

### ⚠️ Dependencies / Risks

* **Needs engineering input:** Confirm how the allowlist is stored against the Sport/Market × Product Nature and its assigned DDFS segmentation.
* **Needs PM/engineering input:** Define how newly added or deprecated DDFS values affect an existing allowlist.
* Existing entries starting empty may require migration and editorial work. Since SPARK integration is out of scope, the allowlist will not yet reduce SPARK selection effort or prevent SPARK references.

### 🧪 Test cases

* **Test 1: Find and save allowed values**
  * **🔴 GIVEN** an editor is configuring a usage segmentation with more than 250 DDFS values
  * **🟡 WHEN** they search/filter, select multiple values, and save
  * **🟢 THEN** only selected values are saved and are shown when the editor reopens that architecture entry
* **Test 2: Empty initial selection and scope isolation**
  * **🔴 GIVEN** a new or existing Sport/Market × Product Nature entry
  * **🟡 WHEN** an editor opens its allowed-value configuration
  * **🟢 THEN** no values are allowed until explicitly selected, and changes remain limited to that entry
* **Test 3: Accessible selection**
  * **🔴 GIVEN** an editor is using the search and multi-select controls with a keyboard or assistive technology
  * **🟡 WHEN** they find and select a value
  * **🟢 THEN** the controls can be operated without a pointer and the selected state is perceivable

### 🔄 NRT

xxxxx

### 📚 Documentation

xxxxx

### 🥒 Gherkin/Cucumber

xxxxx

### 🚀 Release note information

xxxxx

The DDFS value-lifecycle behavior remains to be resolved before publication.
