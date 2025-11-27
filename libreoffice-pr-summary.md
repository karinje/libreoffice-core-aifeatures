# LibreOffice AI Features - Million-Line Codebase Challenge Submission

## Executive Summary

This document describes the implementation of two end-to-end AI-powered features in the LibreOffice codebase (10+ million lines of C++), demonstrating deep understanding of a complex, real-world software system.

**Repository:** LibreOffice Core  
**Size:** ~10+ million lines of code  
**Languages:** Primarily C++ (~70%), with XML, Python, Java, JavaScript  
**Build System:** GNU Make-based system called "gbuild"  
**License:** Mozilla Public License 2.0

**Features Implemented:**
1. **Writer - Rewrite with AI**: Select text and rewrite it in different styles (formal, concise, etc.) with tracked changes
2. **Calc - Explain Formula with AI**: Right-click any formula cell to get a plain English explanation instantly

**Pull Requests:**
- [Gerrit #194671](https://gerrit.libreoffice.org/c/core/+/194671): Writer AI Rewrite feature
- [Gerrit #194673](https://gerrit.libreoffice.org/c/core/+/194673): Calc AI Explain Formula feature

---

## Table of Contents

1. [Why LibreOffice?](#why-libreoffice)
2. [Codebase Architecture](#codebase-architecture)
3. [Feature 1: Writer - Rewrite with AI](#feature-1-writer---rewrite-with-ai)
4. [Feature 2: Calc - Explain Formula with AI](#feature-2-calc---explain-formula-with-ai)
5. [Shared Configuration System](#shared-configuration-system)
6. [Implementation Challenges](#implementation-challenges)
7. [Testing Strategy](#testing-strategy)
8. [Build Instructions](#build-instructions)
9. [Decision Log](#decision-log)
10. [What We Learned](#what-we-learned)

---

## Why LibreOffice?

LibreOffice is an ideal choice for this challenge:

- **Scale**: 10+ million lines of code across multiple languages
- **Active Development**: Regular commits, active maintainer community
- **Clear Contribution Guidelines**: Well-documented Gerrit workflow, code review process
- **Complex Architecture**: Multi-platform, modular monolithic design with clear separation of concerns
- **Real-World Impact**: Used by millions of users worldwide

The codebase demonstrates professional software engineering practices: comprehensive build system, extensive test coverage, platform abstraction layers, and a mature contribution workflow.

---

## Codebase Architecture

### High-Level Architecture

LibreOffice follows a **modular monolithic architecture** with clear separation between layers:

```mermaid
graph TB
    subgraph "Application Layer"
        Writer[Writer sw/]
        Calc[Calc sc/]
        Draw[Draw/Impress sd/]
    end
    
    subgraph "Framework Layer"
        Sfx2[sfx2/ Document Model/View/Controller]
        Framework[framework/ UNO Framework, Toolbars, Menus]
    end
    
    subgraph "Shared Libraries"
        Svx[svx/ Drawing Model, Dialogs]
        Svl[svl/ Shared Utilities]
        Editeng[editeng/ Text Editing Engine]
        CUI[cui/ Common UI Dialogs]
    end
    
    subgraph "Configuration"
        OfficeCfg[officecfg/ Configuration Schemas]
    end
    
    subgraph "VCL - Visual Class Library"
        VCL[vcl/ Widget Toolkit, Rendering]
        VCL_GTK[vcl/unx/gtk3/ Linux Backend]
        VCL_OSX[vcl/osx/ macOS Backend]
        VCL_WIN[vcl/win/ Windows Backend]
    end
    
    subgraph "System Abstraction"
        SAL[sal/ OS-independent Types, Memory, Threads]
        Tools[tools/ Basic Types: Rectangle, Color, etc.]
    end
    
    Writer --> Sfx2
    Calc --> Sfx2
    Draw --> Sfx2
    Sfx2 --> Framework
    Framework --> Svx
    Framework --> Svl
    Framework --> Editeng
    Writer --> CUI
    Calc --> CUI
    Writer --> OfficeCfg
    Calc --> OfficeCfg
    CUI --> OfficeCfg
    Svx --> VCL
    Svl --> VCL
    Editeng --> VCL
    CUI --> VCL
    VCL --> VCL_GTK
    VCL --> VCL_OSX
    VCL --> VCL_WIN
    VCL --> SAL
    VCL --> Tools
```

### Modules We Modified

| Module | Purpose | What We Added |
|--------|---------|---------------|
| **sw/** | Writer (word processor) | AI Rewrite dialog, AI helper, menu entry |
| **sc/** | Calc (spreadsheet) | AI Explain Formula dialog, right-click menu |
| **cui/** | Common UI (shared dialogs) | Options page for API settings |
| **officecfg/** | Configuration schemas | AI settings schema (URL, key, model) |

### Key Architectural Patterns

1. **Platform Abstraction**: VCL layer abstracts platform differences. When we call `set_text()` on a dialog widget, VCL translates that to GTK on Linux, Cocoa on macOS, or Win32 on Windows.

2. **Document-View-Controller**: Adapted for documents. `SwDoc` is the model, `SwView` shows it, `SwWrtShell` handles user actions. Our AI features use `SwWrtShell` to modify documents with tracked changes.

3. **Configuration System**: Typed schema in XCS files generates C++ accessors. We added AI settings to the Linguistic schema because it's language-related functionality.

4. **UI Definition**: Dialogs are defined in GTK Builder XML format. C++ code loads these via `weld` abstraction, connecting widgets to handlers.

5. **Module Boundaries**: Each application is a module (sw for Writer, sc for Calc). They share common code in vcl, svx, sfx2. Our features live in application modules but share configuration.

---

## Feature 1: Writer - Rewrite with AI

### Problem Statement

Users often need to rewrite text in different styles (more formal, more concise, simpler language) but doing this manually is time-consuming. An AI-powered rewrite feature with tracked changes allows users to see suggestions and accept/reject them systematically.

### Design

The feature follows LibreOffice's existing patterns, particularly the DeepL Translation feature:
- Uses external API (OpenAI-compatible) with API key configuration
- Implemented in C++ (not Python)
- Uses libcurl for HTTP requests
- Stores config in `officecfg/registry/schema/org/openoffice/Office/Linguistic.xcs`
- Uses weld framework for dialogs

### User Flow

```mermaid
sequenceDiagram
    participant User
    participant Writer
    participant Dialog
    participant AIHelper
    participant API
    
    User->>Writer: Select text → Format > Rewrite with AI
    Writer->>Dialog: Open dialog with selected text
    Dialog->>User: Show style options (formal, concise, etc.)
    User->>Dialog: Click "Generate"
    Dialog->>AIHelper: Call API with text + style
    AIHelper->>API: HTTP POST with prompt
    API-->>AIHelper: Return rewritten text
    AIHelper-->>Dialog: Return suggestion
    Dialog->>User: Display suggestion
    User->>Dialog: Click "Apply as Tracked Changes"
    Dialog->>Writer: Apply with redlines
    Writer-->>User: Show tracked changes
```

### Implementation Details

#### Files Created/Modified

**New Files:**
- `sw/source/uibase/misc/airewritedialog.cxx` - Dialog implementation
- `sw/source/uibase/inc/airewritedialog.hxx` - Dialog header
- `sw/source/uibase/shells/aihelper.cxx` - API calls, prompts
- `sw/source/uibase/inc/aihelper.hxx` - AI helper header
- `sw/uiconfig/swriter/ui/airewritedialog.ui` - Dialog UI definition (GTK Builder XML)

**Modified Files:**
- `sw/source/uibase/shells/textsh1.cxx` - Command handler (FN_AI_REWRITE_SELECTION)
- `sw/inc/cmdid.h` - Command ID definition
- `sw/inc/strings.hrc` - String resources
- `sw/uiconfig/swriter/menubar/menubar.xml` - Menu entry
- `sw/uiconfig/swriter/popupmenu/text.xml` - Context menu entry
- `sw/Library_sw.mk` - Build system registration
- `sw/UIConfig_swriter.mk` - UI file registration

#### Code Flow

```mermaid
graph LR
    A[User clicks Format > Rewrite with AI] --> B[textsh1.cxx: FN_AI_REWRITE_SELECTION]
    B --> C{Has selection?}
    C -->|No| D[Show error dialog]
    C -->|Yes| E[SwAIRewriteDialog constructor]
    E --> F[Load UI from airewritedialog.ui]
    F --> G[User clicks Generate]
    G --> H[aihelper.cxx: CallChatCompletion]
    H --> I[Read config from officecfg]
    I --> J[Build JSON request]
    J --> K[libcurl HTTP POST]
    K --> L[Parse JSON response]
    L --> M[Display in dialog]
    M --> N{User action}
    N -->|Apply Tracked| O[SwWrtShell: Delete + Insert with redlines]
    N -->|Replace Directly| P[SwWrtShell: Replace text]
```

#### Key Code Snippets

**Command Handler** (`sw/source/uibase/shells/textsh1.cxx`):
```cpp
case FN_AI_REWRITE_SELECTION:
{
    if (!rSh.HasSelection())
    {
        // Show error dialog
        break;
    }
    
    SwAIRewriteDialog aDlg(GetView().GetFrameWeld(), rSh);
    aDlg.run();
}
break;
```

**AI Helper** (`sw/source/uibase/shells/aihelper.cxx`):
```cpp
OUString sw::ai::CallChatCompletion(const AIConfig& rConfig,
                                     const OUString& sSystemPrompt,
                                     const OUString& sUserPrompt)
{
    // Build JSON request
    boost::property_tree::ptree pt;
    pt.put("model", OUStringToOString(rConfig.m_sModelName, RTL_TEXTENCODING_UTF8).getStr());
    pt.put("temperature", 0.7);
    // ... add messages array
    
    // HTTP POST with libcurl
    // Parse response and return text
}
```

**Tracked Changes Application** (`sw/source/uibase/misc/airewritedialog.cxx`):
```cpp
void SwAIRewriteDialog::ApplyAsTrackedChanges(const OUString& sNewText)
{
    m_rWrtShell.StartAction();
    m_rWrtShell.StartUndo(SwUndoId::INS_FMTATTR);
    
    // Delete original with redline
    m_rWrtShell.Delete(false);
    
    // Insert new text with redline
    m_rWrtShell.Insert(sNewText, SwInsertFlags::EMPTYEXPAND);
    
    m_rWrtShell.EndUndo();
    m_rWrtShell.EndAction();
}
```

### Demo

1. Open Writer document
2. Select text
3. Go to Format → Rewrite with AI
4. Choose style (e.g., "More formal")
5. Click "Generate"
6. Review AI suggestion
7. Click "Apply as Tracked Changes"
8. See redlines showing original vs. rewritten text

---

## Feature 2: Calc - Explain Formula with AI

### Problem Statement

Complex spreadsheet formulas can be difficult to understand. Users need plain English explanations to understand what formulas do, especially when working with inherited spreadsheets or learning new functions.

### Design

This feature demonstrates the same pattern as Feature 1 but in a different module (Calc instead of Writer). Key UX improvement: **auto-explains on dialog open** - no extra clicks needed.

### User Flow

```mermaid
sequenceDiagram
    participant User
    participant Calc
    participant Dialog
    participant AIHelper
    participant API
    
    User->>Calc: Right-click formula cell
    User->>Calc: Select "Explain Formula with AI"
    Calc->>Dialog: Open dialog with formula
    Dialog->>AIHelper: Auto-call API (no button click!)
    AIHelper->>API: HTTP POST with formula
    API-->>AIHelper: Return explanation
    AIHelper-->>Dialog: Display explanation
    Dialog->>User: Show plain English explanation
    User->>Dialog: Click "Close"
```

### Implementation Details

#### Files Created/Modified

**New Files:**
- `sc/source/ui/miscdlgs/aiexplainformula.cxx` - Dialog implementation
- `sc/source/ui/inc/aiexplainformula.hxx` - Dialog header
- `sc/source/ui/miscdlgs/scaihelper.cxx` - API calls (reuses pattern from Writer)
- `sc/source/ui/inc/scaihelper.hxx` - AI helper header
- `sc/uiconfig/scalc/ui/aiexplainformula.ui` - Dialog UI definition

**Modified Files:**
- `sc/source/ui/view/cellsh3.cxx` - Command handler (SID_AI_EXPLAIN_FORMULA)
- `sc/source/ui/view/cellsh.cxx` - State handler (enable/disable based on formula presence)
- `sc/inc/sc.hrc` - Command ID definition
- `sc/sdi/scalc.sdi` - Slot definition
- `sc/sdi/cellsh.sdi` - Shell slot registration
- `sc/uiconfig/scalc/menubar/menubar.xml` - Tools menu entry
- `sc/uiconfig/scalc/popupmenu/cell.xml` - Right-click context menu
- `sc/Library_sc.mk` - Build system registration
- `sc/UIConfig_scalc.mk` - UI file registration

#### Code Flow

```mermaid
graph LR
    A[User right-clicks cell] --> B[cellsh3.cxx: SID_AI_EXPLAIN_FORMULA]
    B --> C{Cell has formula?}
    C -->|No| D[Menu disabled]
    C -->|Yes| E[ScAIExplainFormulaDialog constructor]
    E --> F[Get formula from cell]
    F --> G[Auto-call API in constructor]
    G --> H[scaihelper.cxx: CallChatCompletion]
    H --> I[Read config from officecfg]
    I --> J[Build prompt with formula]
    J --> K[libcurl HTTP POST]
    K --> L[Parse JSON response]
    L --> M[Display explanation immediately]
```

#### Key Code Snippets

**Auto-Explain in Constructor** (`sc/source/ui/miscdlgs/aiexplainformula.cxx`):
```cpp
ScAIExplainFormulaDialog::ScAIExplainFormulaDialog(
    weld::Window* pParent, ScDocShell* pDocSh,
    const ScAddress& rPos, const OUString& rFormula)
    : GenericDialogController(pParent, u"modules/scalc/ui/aiexplainformula.ui"_ustr,
                              u"AIExplainFormulaDialog"_ustr)
    , m_pDocSh(pDocSh)
    , m_aPos(rPos)
    , m_sFormula(rFormula)
{
    // Set cell reference and formula
    m_xCellRef->set_text(m_aPos.Format(ScRefFlags::VALID));
    m_xFormula->set_text(m_sFormula);
    
    // AUTO-EXPLAIN: Call API immediately (no button click needed!)
    ExplainHdl(*m_xExplainBtn);
}
```

**State Handler** (`sc/source/ui/view/cellsh.cxx`):
```cpp
void ScCellShell::GetCellState(SfxItemSet& rSet)
{
    // ... other state checks ...
    
    if (SfxItemState::DEFAULT == rSet.GetItemState(SID_AI_EXPLAIN_FORMULA))
    {
        // Enable only if cell contains a formula
        ScDocument& rDoc = GetViewData().GetDocument();
        ScAddress aPos = GetViewData().GetCurPos();
        ScFormulaCell* pFCell = rDoc.GetFormulaCell(aPos);
        bool bHasFormula = (pFCell != nullptr);
        
        rSet.Put(SfxBoolItem(SID_AI_EXPLAIN_FORMULA, bHasFormula));
    }
}
```

### Demo

1. Open Calc spreadsheet
2. Select a cell with a formula (e.g., `=SUMIF(A1:A10,">5",B1:B10)`)
3. Right-click → "Explain Formula with AI"
4. Dialog opens and **automatically explains** the formula
5. Read plain English explanation
6. Click "Close"

---

## Shared Configuration System

Both features share the same API configuration, demonstrating code reuse across modules.

### Configuration Schema

**File:** `officecfg/registry/schema/org/openoffice/Office/Linguistic.xcs`

```xml
<group oor:name="AIWritingAssistant">
  <prop oor:name="Enabled" oor:type="xs:boolean">
    <value>false</value>
  </prop>
  <prop oor:name="ApiURL" oor:type="xs:string">
    <value>https://api.openai.com/v1/chat/completions</value>
  </prop>
  <prop oor:name="AuthKey" oor:type="xs:string">
    <value></value>
  </prop>
  <prop oor:name="ModelName" oor:type="xs:string">
    <value>gpt-4o-mini</value>
  </prop>
</group>
```

### Options Page

**File:** `cui/source/options/optaicfgpage.cxx`

Users configure API settings in: **Tools → Options → Language Settings → AI Writing Assistant**

```cpp
// Read configuration
std::optional<OUString> oApiUrl =
    officecfg::Office::Linguistic::AIWritingAssistant::ApiURL::get();

// Write configuration
auto xChanges = comphelper::ConfigurationChanges::create();
officecfg::Office::Linguistic::AIWritingAssistant::ApiURL::set(sUrl, xChanges);
xChanges->commit();
```

### Configuration Flow

```mermaid
graph TB
    A[User opens Tools > Options] --> B[optaicfgpage.cxx]
    B --> C[User enters API key]
    C --> D[comphelper::ConfigurationChanges]
    D --> E[officecfg::Office::Linguistic::AIWritingAssistant]
    E --> F[Configuration saved]
    F --> G[Writer feature reads config]
    F --> H[Calc feature reads config]
```

---

## Implementation Challenges

### Challenge 1: Temperature Parameter Serialization

**Problem:** OpenAI API returned `400 Bad Request` because `temperature` was sent as string `"0.7"` instead of number `0.7`.

**Root Cause:** `boost::property_tree` serializes all values as strings in JSON.

**Solution:** Post-process JSON to fix numeric types:
```cpp
// Fix: boost::property_tree writes numbers as strings in JSON
size_t tempPos = jsonBody.find("\"temperature\": \"");
if (tempPos != std::string::npos)
{
    // Replace "temperature": "0.7" with "temperature": 0.7
    // ... string manipulation ...
}
```

### Challenge 2: Text Not Displaying After API Call

**Problem:** After successful API call, text area remained empty despite data being stored correctly.

**Root Cause:** CURL request blocked main UI thread. On macOS, `weld::TextView` didn't refresh after blocking operation.

**Solution:** Multiple workarounds to force widget refresh:
```cpp
m_xSuggestionText->set_text(m_sSuggestion);
m_xSuggestionText->select_region(0, -1);  // Select all
m_xSuggestionText->grab_focus();          // Force focus
Application::Yield();                      // Process events
```

### Challenge 3: Dialog Width Exceeding Window

**Problem:** Dialog was wider than document window.

**Solution:** Set size programmatically:
```cpp
m_xDialog->set_size_request(660, 500);
```

### Challenge 4: UI File Changes Not Applied

**Problem:** Changes to `.ui` files not visible at runtime.

**Root Cause:** UI files are copied to `instdir/` during build.

**Solution:** Rebuild module: `make sw` or manually copy to `instdir/`.

### Challenge 5: Button State Management

**Problem:** Complex button visibility logic (initially only "Generate", then show all buttons after generation).

**Solution:** Added `m_bHasGenerated` flag and `UpdateButtonStates()` method to manage visibility and labels.

---

## Testing Strategy

### Manual Testing Checklist

**Feature 1 (Writer):**
- [x] Build succeeds with `make sw`
- [x] Menu item appears in Format menu
- [x] Dialog opens with selected text
- [x] Style dropdown works
- [x] "Generate" calls API and shows suggestion
- [x] Button visibility: Initially only "Generate", then all buttons after generation
- [x] "Apply as Tracked Changes" creates redlines
- [x] "Replace Directly" replaces without tracking
- [x] Error shown when no API key configured
- [x] Dialog width fits within document window

**Feature 2 (Calc):**
- [x] Build succeeds with `make sc`
- [x] Menu item appears in Tools menu
- [x] Right-click context menu entry works
- [x] Menu item disabled when cell has no formula
- [x] Menu item enabled when cell contains formula
- [x] Dialog opens and shows cell ref + formula
- [x] **Auto-explains on open** (no manual button click)
- [x] Error shown when no API key configured
- [x] Dialog size properly set

### Test Infrastructure

LibreOffice uses **CppUnit** for C++ unit tests. Test commands:
```bash
make sw.unitcheck    # Fast unit tests
make sw.check        # All checks for Writer
make sc.check        # All checks for Calc
```

### What We Should Test (Future Work)

1. **Unit tests** (can run without network):
   - JSON response parsing
   - Prompt building logic
   - Configuration reading
   - Text selection handling

2. **Integration tests** (may need mocking):
   - Dialog creation
   - Track changes application
   - Menu/command registration

3. **Manual testing** (completed):
   - Full end-to-end with real API
   - UI appearance and behavior

---

## Build Instructions

### Prerequisites

- **macOS**: 13.3 or later
- **Xcode**: 14.3 or later
- **LODE** (LibreOffice Development Environment) - recommended tool for dependencies

### Setup Steps

1. **Clone LODE:**
```bash
git clone https://gerrit.libreoffice.org/lode /tmp/lode
cd /tmp/lode
NO_JAVA=1 ./setup --dev
```

2. **Add LODE to PATH:**
```bash
export PATH="/tmp/lode/opt/bin:$PATH"
# Add to ~/.zshrc or ~/.bash_profile
```

3. **Configure LibreOffice:**
```bash
cd /path/to/libreoffice-core
./autogen.sh --without-java
```

4. **Build:**
```bash
# Full build (first time: 2-4 hours)
make

# Incremental build (after code changes: 1-3 minutes)
make sw    # Rebuild Writer module
make sc    # Rebuild Calc module
make cui   # Rebuild common UI
```

5. **Run:**
```bash
instdir/program/soffice --writer    # Launch Writer
instdir/program/soffice --calc      # Launch Calc
```

### Build Times

| Scenario | Command | Time |
|----------|---------|------|
| First-time full build | `make` | 2-4 hours |
| Changed 1-2 C++ files | `make sw` | 1-3 minutes |
| Changed config (.xcs) | `make sw` | 30 sec - 1 min |
| Changed UI files (.ui) | `make sw` | ~30 seconds |

### Testing Your Features

1. **Configure API key:**
   - Launch LibreOffice
   - Tools → Options → Language Settings → AI Writing Assistant
   - Enter API URL, Auth Key, Model Name
   - Click OK

2. **Test Writer feature:**
   - Open Writer
   - Type some text and select it
   - Format → Rewrite with AI
   - Choose style and click Generate

3. **Test Calc feature:**
   - Open Calc
   - Enter a formula in a cell (e.g., `=SUM(A1:A10)`)
   - Right-click the cell
   - Select "Explain Formula with AI"
   - Dialog should auto-explain

---

## Decision Log

### Key Design Decisions

| Decision | Rationale | Alternative Considered |
|----------|-----------|-------------------------|
| **Follow DeepL Translation pattern** | Existing feature with similar requirements (external API, config, dialog). Reduces learning curve and follows codebase conventions. | Create new pattern from scratch |
| **Shared configuration in Linguistic.xcs** | AI features are language-related. Reuses existing schema location. | Create new schema file |
| **C++ implementation (not Python)** | LibreOffice core is C++. Python would require UNO bindings and add complexity. | Python with UNO |
| **libcurl for HTTP** | Already used in codebase (DeepL feature). No new dependencies. | Other HTTP libraries |
| **GTK Builder XML for UI** | Standard LibreOffice pattern. Separates UI from logic. | Hardcode UI in C++ |
| **Tracked changes for Writer** | Allows users to review AI suggestions before accepting. Professional workflow. | Direct replacement only |
| **Auto-explain for Calc** | Better UX - no extra clicks. Formula explanation is read-only, so immediate display makes sense. | Manual "Explain" button |
| **Module-specific AI helpers** | Each module (sw/, sc/) has its own helper. Could be shared later, but keeps features independent initially. | Shared helper library |
| **Options page in cui/** | Common UI location for all application settings. Shared across Writer and Calc. | Module-specific options |

### Code Organization Decisions

1. **Dialog files in `misc/` or `miscdlgs/`**: Follows existing pattern (other dialogs in same location)
2. **AI helpers in `shells/` (Writer) or `miscdlgs/` (Calc)**: Follows module conventions
3. **String resources in module-specific `.hrc` files**: Standard LibreOffice pattern
4. **UI files in `uiconfig/<app>/ui/`**: Standard location for GTK Builder XML files

---

## What We Learned

### Technical Insights

1. **Platform Abstraction is Real**: The VCL layer truly abstracts platform differences. Our code works on Linux, macOS, and Windows without platform-specific changes.

2. **Configuration System is Powerful**: The XCS schema → generated C++ accessors pattern is elegant. Type-safe configuration access with compile-time checking.

3. **Build System Complexity**: The gbuild system is sophisticated. Understanding module dependencies and build targets is crucial for efficient development.

4. **UI Definition Separation**: GTK Builder XML separates UI from logic. Changes to layout don't require C++ recompilation (just module rebuild).

5. **Document Model is Rich**: LibreOffice's document model (`SwDoc`, `SwNodes`) is complex but powerful. Tracked changes are a first-class feature, not an afterthought.

### Process Insights

1. **Read Before Writing**: Studying the DeepL Translation feature saved weeks of trial and error. Understanding existing patterns is essential.

2. **Incremental Builds are Fast**: After initial full build, incremental builds (1-3 minutes) enable rapid iteration.

3. **Debug Logging is Essential**: File-based logging (`/tmp/ai_debug.log`) was crucial for debugging API calls and UI issues.

4. **UI Testing Requires Rebuilds**: UI file changes require module rebuilds. Quick iteration requires understanding build system.

5. **Gerrit Workflow is Mature**: The Gerrit code review process is well-established. Following conventions (commit messages, PR descriptions) is important.

### What We'd Do Differently

1. **Write Tests Earlier**: Unit tests for JSON parsing and prompt building would have caught the temperature serialization issue earlier.

2. **Mock API Calls**: Integration tests with mocked API responses would enable automated testing without network dependency.

3. **Shared AI Helper Library**: Both features have similar AI helper code. Extracting to a shared library would reduce duplication.

4. **Async API Calls**: Current implementation blocks UI thread. Async calls with progress indicators would improve UX.

5. **Error Handling**: More comprehensive error handling (network failures, API errors, timeout handling) would make features more robust.

### Broader Codebase Understanding

1. **Module Boundaries**: Understanding module boundaries (sw/, sc/, cui/, officecfg/) is crucial. Each module has its own build file, conventions, and patterns.

2. **Command Dispatch System**: The slot/command ID system (SID_*, FN_*) is how LibreOffice routes user actions to handlers. Understanding this is essential for adding features.

3. **UNO Component Model**: While we didn't use UNO directly, understanding it helps with API design and extensibility.

4. **Build System Patterns**: The gbuild system uses Makefile includes and eval patterns. Understanding these patterns helps with build system modifications.

5. **Platform-Specific Code**: Platform-specific code lives in backend directories (vcl/unx/gtk3/, vcl/osx/, vcl/win/). Our features work across all platforms without platform-specific code.

---

## Architecture Diagrams

### Complete Feature Flow (Writer)

```mermaid
graph TB
    subgraph "User Interface"
        Menu[Format Menu]
        Dialog[AI Rewrite Dialog]
        Options[Tools > Options]
    end
    
    subgraph "Writer Module (sw/)"
        Handler[textsh1.cxx: Command Handler]
        DialogImpl[airewritedialog.cxx]
        AIHelper[aihelper.cxx: API Calls]
        WrtShell[SwWrtShell: Document Editing]
    end
    
    subgraph "Configuration"
        Schema[Linguistic.xcs: Schema]
        OptionsPage[optaicfgpage.cxx]
        ConfigBackend[Configuration Backend]
    end
    
    subgraph "External"
        API[OpenAI API]
    end
    
    Menu --> Handler
    Handler --> DialogImpl
    DialogImpl --> AIHelper
    AIHelper --> ConfigBackend
    AIHelper --> API
    API --> AIHelper
    AIHelper --> DialogImpl
    DialogImpl --> WrtShell
    Options --> OptionsPage
    OptionsPage --> ConfigBackend
    Schema --> ConfigBackend
```

### Complete Feature Flow (Calc)

```mermaid
graph TB
    subgraph "User Interface"
        ContextMenu[Right-Click Context Menu]
        Dialog[AI Explain Formula Dialog]
        Options[Tools > Options]
    end
    
    subgraph "Calc Module (sc/)"
        Handler[cellsh3.cxx: Command Handler]
        StateHandler[cellsh.cxx: State Handler]
        DialogImpl[aiexplainformula.cxx]
        AIHelper[scaihelper.cxx: API Calls]
        DocShell[ScDocShell: Document Access]
    end
    
    subgraph "Configuration"
        Schema[Linguistic.xcs: Schema]
        OptionsPage[optaicfgpage.cxx]
        ConfigBackend[Configuration Backend]
    end
    
    subgraph "External"
        API[OpenAI API]
    end
    
    ContextMenu --> Handler
    Handler --> DialogImpl
    DialogImpl --> AIHelper
    AIHelper --> ConfigBackend
    AIHelper --> API
    API --> AIHelper
    AIHelper --> DialogImpl
    StateHandler --> ContextMenu
    Options --> OptionsPage
    OptionsPage --> ConfigBackend
    Schema --> ConfigBackend
    DocShell --> DialogImpl
```

### Module Dependencies

```mermaid
graph LR
    subgraph "Application Modules"
        SW[sw/ Writer]
        SC[sc/ Calc]
    end
    
    subgraph "Shared Modules"
        CUI[cui/ Common UI]
        OFFICECFG[officecfg/ Configuration]
    end
    
    subgraph "Framework"
        SFX2[sfx2/ Document Framework]
        VCL[vcl/ UI Framework]
    end
    
    SW --> CUI
    SC --> CUI
    SW --> OFFICECFG
    SC --> OFFICECFG
    SW --> SFX2
    SC --> SFX2
    CUI --> VCL
    SFX2 --> VCL
```

---

## File Structure Reference

### Writer Feature Files

```
sw/
├── inc/
│   ├── cmdid.h                          # FN_AI_REWRITE_SELECTION
│   └── strings.hrc                      # STR_AI_* resources
├── source/uibase/
│   ├── inc/
│   │   ├── aihelper.hxx                # AI helper header
│   │   └── airewritedialog.hxx         # Dialog header
│   ├── shells/
│   │   ├── aihelper.cxx                 # API calls, prompts
│   │   └── textsh1.cxx                  # Command handler (modified)
│   └── misc/
│       └── airewritedialog.cxx         # Dialog implementation
├── uiconfig/swriter/
│   ├── menubar/menubar.xml              # Format menu (modified)
│   ├── popupmenu/text.xml               # Context menu (modified)
│   └── ui/
│       └── airewritedialog.ui          # Dialog UI definition
└── Library_sw.mk                        # Build system (modified)
```

### Calc Feature Files

```
sc/
├── inc/
│   └── sc.hrc                           # SID_AI_EXPLAIN_FORMULA
├── source/ui/
│   ├── inc/
│   │   ├── scaihelper.hxx               # AI helper header
│   │   └── aiexplainformula.hxx        # Dialog header
│   ├── miscdlgs/
│   │   ├── scaihelper.cxx               # API calls
│   │   └── aiexplainformula.cxx        # Dialog implementation
│   └── view/
│       ├── cellsh3.cxx                  # Command handler (modified)
│       └── cellsh.cxx                   # State handler (modified)
├── sdi/
│   ├── scalc.sdi                        # Slot definition (modified)
│   └── cellsh.sdi                       # Shell registration (modified)
├── uiconfig/scalc/
│   ├── menubar/menubar.xml              # Tools menu (modified)
│   ├── popupmenu/cell.xml               # Context menu (modified)
│   └── ui/
│       └── aiexplainformula.ui          # Dialog UI definition
└── Library_sc.mk                        # Build system (modified)
```

### Shared Configuration Files

```
officecfg/
└── registry/schema/org/openoffice/Office/
    └── Linguistic.xcs                   # AIWritingAssistant config group (modified)

cui/
└── source/options/
    ├── optaicfgpage.hxx                 # Options page header
    └── optaicfgpage.cxx                 # Options page implementation
```

---

## Conclusion

This project demonstrates the ability to:

1. **Navigate a complex codebase**: Understood 10+ million lines of code, identified relevant patterns, and integrated features following existing conventions.

2. **Build end-to-end features**: Created complete features from configuration schema to UI, including error handling and user experience optimizations.

3. **Work across modules**: Modified code in multiple modules (sw/, sc/, cui/, officecfg/) while maintaining consistency.

4. **Solve real problems**: Both features address genuine user needs (text rewriting, formula explanation) with professional UX.

5. **Follow professional practices**: Used existing patterns, wrote maintainable code, documented decisions, and submitted proper pull requests.

The LibreOffice codebase is a testament to professional software engineering. Contributing to it required understanding architecture, build systems, platform abstraction, and code organization. These features demonstrate that understanding and can serve as a foundation for future contributions.

---

## Links

- **Pull Request 1 (Writer)**: [Gerrit #194671](https://gerrit.libreoffice.org/c/core/+/194671)
- **Pull Request 2 (Calc)**: [Gerrit #194673](https://gerrit.libreoffice.org/c/core/+/194673)
- **LibreOffice Development Wiki**: https://wiki.documentfoundation.org/Development
- **API Documentation**: https://api.libreoffice.org/
- **Build Instructions**: https://wiki.documentfoundation.org/Development/BuildingOnMac

---

*Document generated for Million-Line Codebase Challenge submission*

