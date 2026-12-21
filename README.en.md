# DESC
- Project Name: PAT (Prompt Assembly Tool)
- Tool Name: **Prompt Pocket**

A lightweight HTML tool, similar to browser bookmarks, for saving and reusing frequently used prompts.

Example scenarios: translation, discussing solutions, fixed rules for AI... etc.

> **v2.1.0 provides two usage modes:**
> - **Mode 1 · Assemble Mode**: First select a prompt template, then fill in the text for each insert marker one by one. The complete prompt is automatically assembled, and you can re-edit it or copy and use it directly.
> - **Mode 2 · Edit Mode**: First select a prompt template; the template content is loaded directly into the input field, where you can edit and fill in the variable parts directly, then copy it and send it to the AI.


## How To Use

### Run
This project is a single-HTML-file app. No dependencies are required. Open it in a browser and add it to bookmarks for quick access.

### Mode 1 · Assemble Mode (basic workflow)
1. **Select template**: Click the template selection button on the main screen, choose the target template in the popup selection dialog and confirm. After selection, the page displays the template content and the input fields corresponding to each insert marker
2. **Enter content**: Enter the corresponding content into the input fields corresponding to each insert marker such as `${user_input}` / `${user_inputN}`
3. **Assemble preview**: Click the **Assemble Prompt** button; the fully assembled complete prompt is displayed in the bottom Drawer area
4. **Edit or copy**: Directly edit the assembled result in the Drawer, or click the copy button to copy it to the clipboard with one click

### Mode 2 · Edit Mode
1. **Select template**: Switch to the **Mode 2** tab, click the template selection button and choose the target template
2. **Edit directly**: The template content is loaded into the input field; edit and fill in the content directly in this input field
3. **Copy**: Click the **Copy** button and paste it into an LLM conversation to use

### Template Management
- **Enter management screen**: Click the green **Template Management** FAB at the top-left of the main screen (outside the left edge of the card)
- **Add template**: In the management screen, click **+ New Template** at the top-left and confirm, then fill it in with the editor on the right
- **Rename**: Click the pencil icon in the editor name row → edit the name (≤30 characters) → click save (✓) or cancel (↩)
- **Edit content**: Edit template content in the editor, then click **Save** (`${user_input}` is required; use the insert button to quickly insert a plain marker or a numbered marker)
- **Revert**: Click **Revert** to discard unsaved changes and restore the last saved content
- **Delete template**: Click the trash icon in the editor name row, then confirm deletion (irreversible)
- **Template sorting**: Click the sort button to the left of the **New Template** button, adjust order using the buttons on the right side of cards; changes take effect immediately
- **Reset all templates**: Click the ⭯ button in the management page header and confirm to reset to the built-in default configuration in the file (⚠ current custom content will be cleared)
- **Export / Import**: Use the export/import buttons in the management page header, operate in the JSON editing area, then use the corresponding buttons (Export / Import / Copy / Clear)


## 📁 Project Structure

```
PAT_html/
├── Dev/                      # Files under development
│   ├── PAT_dev.html          # Development version (editable)
│   └── PAT_dev_Design.md     # Detailed design document
├── Release/                  # Multi-language release versions
├── .clinerules               # Cline rules
├── PAT_html.code-workspace   # VS Code workspace configuration
└── README.md                 # Documentation
```


## Tech Stack

- **HTML5**
- **CSS3** - Vuetify-style design; overall interaction follows the Material Design 3 specification
- **JavaScript (ES6+)** - interaction and logic
- **localStorage** - data persistence

### Main UI Components
| Component | Description |
|------|------|
| Tabs | Tab switching at the top of the main screen: **Question** (Mode 1) and **Mode 2**, with a sliding indicator |
| Overlay Page | Full-screen overlay page: Template Management / Template Sorting / Export & Import (closed only by the back button or ESC; clicking the overlay background does not close it) |
| Dialog | Confirmation dialog, driven by the `DIALOG_PRESETS` configuration table; includes the template selection dialog (single selection via chips) |
| Chip Group | Single-selection cards in the template selection dialog |
| Drawer | Bottom drawer, the display area for the Mode 1 assembled result |
| Snackbar | Top message notification |
| FAB | Floating action button (scroll page back to top / open Template Management; overlays have their own back-to-top FAB) |
| Tooltip | Hover tooltip |


## ✨ Features

### Core Features

- **Mode 1 · Assemble Mode**
  - Click **Select Template** first to load the target template. After selection, the selected template content is displayed below, and an input field is automatically generated for each insert marker in the template (`${user_input}` and numbered markers `${user_inputN}`)
  - Enter content in the input fields for each insert marker, click **Assemble Prompt**, and the fully assembled complete prompt is displayed in the bottom Drawer
  - The assembled result can be re-edited in the Drawer, or copied to the clipboard with one click
  - The template selection dialog (single selection via chips) remembers the last selected template (remembered by template key, so sorting will not break the memory)
  - The main page provides quick buttons such as **Jump to Selected Template** and **Clear** (with confirmation; clicking it when the input is empty does nothing)

- **Mode 2 · Edit Mode**
  - After clicking **Select Template**, the template content is loaded directly into an editable input field (textarea)
  - Edit and fill in content directly in the input field
  - Click the **Copy** button to copy the content of the input field with one click; no assembly is needed and no Drawer pops up

- **Multiple Insert Marker Support** (new in v2.1.0)
  - In addition to a single `${user_input}`, templates also support numbered markers (such as `${user_input1}`, `${user_input2}`, etc.) to define multiple insertion positions
  - The template editor provides a button to quickly insert a marker at the cursor position (plain marker + numbered marker)
  - Mode 1 automatically generates the corresponding number of input fields based on the markers in the template; up to **6** insert markers are supported per template (including the plain main input field)

- **Template Management Screen** (core change in v2.0)
  - Enter the full-screen overlay page through the **Template Management** FAB at the top-left of the main screen: template list on the left + template editor on the right
  - List items display template name, content character count, and last saved time (`editTime`); a red dot is shown when there are unsaved changes
  - Supports adding and deleting templates; template names can be renamed inline in the editor (up to 30 characters)
  - Unsaved edited content is temporarily stored in memory as a draft (not persisted), and an unsaved-changes prompt is shown when switching templates
  - Template content must contain the `${user_input}` embedded marker when saved
  - **Revert** can restore the edited content to the last saved content (the per-template **Reset** from v1.2 has been removed)
  - **Reset all templates** has been moved to the header of the management page (⭯ button), resetting to the built-in `DEFAULT_TEMPLATE_CONFIGS` in the file

- **Template Sorting** (new in v2.0)
  - Pin to top (enabled from the 5th template onward) / move up / move down; each move is persisted immediately
  - Sorting determines the template order in the template selection dialog
  - Sorting is disabled when there are fewer than 2 templates

- **Template Export / Import** (new in v2.0)
  - Export: exports all templates (name + content) as JSON, including `version` and `exportedAt` (local timezone) fields
  - Import: validates each item structure (`name` is non-empty and ≤30 characters, `content` is a string) before appending; **it does not overwrite** existing templates
  - Supports both `{"templates":[...]}` and top-level array JSON structures
  - Useful for syncing and sharing template data across browsers / systems (`localStorage` cannot be shared across environments)

- **Data Persistence**
  - Uses `localStorage` to automatically save template configurations and contents
  - Automatically maintains compatibility with old-version data (if the `editTime` field is missing, it is automatically filled with an empty value)

- **Multi-language Support (i18n)**
  - UI text is centrally defined in the `TEXTS` constant, making multi-language releases easier
  - Supports dynamic replacement of placeholders such as `{name}` in messages with variables
  - CJK fonts are centrally managed through the CSS variable `--font-sans-cjk`; switching language versions only requires changing this variable
  - No build tools are required; remains a single-file static HTML app

### Built-in Sample Templates
The default templates can be customized.
1. **AI-xChk (example)** — a verification template for checking answers from other AI assistants.
2. **Empty Template 1** — a blank template for users to fill in themselves.


## 🌐 Multi-language Support (i18n)

- All UI text is centrally defined in the `TEXTS` constant.
- The CJK font stack is centrally managed by the CSS variable `--font-sans-cjk`.
- Some CSS widths and size values may be affected by different language UIs.
    - css: `.dialog-card-select-tpl .tpl-select-actions .v-btn-text`

### Releasing Another Language Version

1. Copy the HTML file and change `<html lang="zh-CN">` to the target language code (for example, `ja`).
2. Translate all values in the `TEXTS` constant into the target language.
3. Change the `--font-sans-cjk` variable to the target language's CJK font stack (for example, for Japanese: `'Hiragino Sans', 'Yu Gothic', 'Noto Sans JP', 'Meiryo'`).
4. If default template contents need translation, modify the `DEFAULT_TEMPLATE_CONTENT_*` constants and `DEFAULT_TEMPLATE_CONFIGS`.

```javascript
const TEXTS = {
  pageTitle: "Prompt Pocket",
  txt_MainTab_Title: "Assemble Mode",        // Mode 1 tab, fixed English label
  txt_Mode2Tab_Title: "Edit Mode",           // Mode 2 tab, fixed English label
  btn_MainTab_Assemble: "Assemble Prompt",   // Change to the translation for the target language
  // ... other texts
};
```

### Messages with Variables

Some messages contain dynamic variables (such as template name, count, etc.), represented by placeholders like `{name}` and `{count}`:

```javascript
// Defined in TEXTS
snackbarArgMsg_TemplateCreated: "New template {name} created",

// Used in code
showSnackbar(formatText(TEXTS.snackbarArgMsg_TemplateCreated, { name: newConfig.name }));
```


## Customizing Default Templates

To modify default template content, edit the following parts in the file:

```javascript
// Set each template's meta information and defaultContent in DEFAULT_TEMPLATE_CONFIGS
// v2.0 structure: key / tabId / name / defaultContent / editTime
const DEFAULT_TEMPLATE_CONFIGS = [
  {
    key: 'LS_TEMPLATE_CONTENT_CN',
    tabId: 'settings',
    name: TEXTS.param_defaultTemplateName0,
    defaultContent: DEFAULT_TEMPLATE_CONTENT_0,
    editTime: ''
  },
  // ...
];
```

> **Notes**:
> - Default template names reference `TEXTS.param_defaultTemplateNameX`; update these values together when changing language versions.
> - New templates are automatically named `{param_newTemplateDefaultName}{number}` (for example, "Template 3"); the number is automatically assigned based on existing storage keys.
> - **Reset all templates** only restores the content defined in `DEFAULT_TEMPLATE_CONFIGS`; if `defaultContent` is empty, the template content will be empty after reset.


## Notes

1. **Browser compatibility**: Modern browsers are recommended (Chrome, Edge, Firefox)
2. **localStorage restrictions**: Some browsers may restrict localStorage access under the `file://` protocol
3. **Template saving**: Template content must contain the `${user_input}` marker before it can be saved (numbered markers `${user_inputN}` cannot be used alone)
4. **Insert marker limit**: In Mode 1, a single template supports up to 6 insert markers (including `${user_input}`)
5. **Template name**: Must not exceed 30 characters (including validation of imported data)
6. **Reset all templates**: Clears all custom templates and restores the default configuration. Use with caution; exporting a backup first is recommended
7. **Data security**: All data is stored only in the local browser and is not uploaded to any server


## 📄 Version History

| Version | Description |
|------|------|
| v2.1.0 | ① Introduced two work modes on the main screen: **Mode 1 · Assemble Mode** (select a template first → enter content for each insert marker → assemble preview in the Drawer → edit/copy) and **Mode 2 · Edit Mode** (select a template first → edit directly in the input field → copy); ② The assembly workflow order was changed to selecting a template first and then entering content; ③ Templates now support multiple insert markers (added numbered markers `${user_inputN}` for multiple insertion positions; Mode 1 automatically generates an input field for each marker, up to 6 markers in total including the plain marker); ④ The template editor provides a **numbered marker** insert button; ⑤ Mode 2 supports a quick copy button for the input field content |
| v2.0 | ① Added full-screen overlay **Template Management** screen (template list + editor, inline renaming, unsaved drafts with red dot marker, edit timestamps); ② Added template sorting screen (pin to top / move up / move down, immediate persistence); ③ Added template export/import screen (JSON append import without overwrite); ④ Added clear button with confirmation to the main input field; ⑤ Made the template selection dialog independent (aligned to input field position, remembers last selection); ⑥ Changed the former Settings Tab editing approach to the Template Management screen, and changed per-template **Reset** to **Revert**; ⑦ Increased template name length limit from 20 to 30 characters |
| v1.2 | Added multi-language support (i18n); UI text is centrally managed in the `TEXTS` constant |
| v1.1 | Initial version |

---

*Prompt Pocket - Your portable prompt pocket*