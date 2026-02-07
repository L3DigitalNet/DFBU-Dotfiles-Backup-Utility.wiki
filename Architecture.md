# Architecture

DFBU implements clean software architecture principles with emphasis on maintainability, testability, and extensibility.

## Architecture Overview

DFBU follows the **Model-View-ViewModel (MVVM)** pattern with a component-based Model layer.

```
┌─────────────────────────────────────────────┐
│                    View                      │
│  (MainWindow, Dialogs)                      │
│  - PySide6/Qt UI                            │
│  - User input capture                        │
│  - Display updates                           │
└────────────┬────────────────────────────────┘
             │ Signals/Slots
             ↓
┌─────────────────────────────────────────────┐
│                 ViewModel                    │
│            (DFBUViewModel)                   │
│  - Presentation logic                        │
│  - State management                          │
│  - Worker thread management                  │
└────────────┬────────────────────────────────┘
             │ Method calls
             ↓
┌─────────────────────────────────────────────┐
│                   Model                      │
│         (DFBUModel - Facade)                 │
│  - Business logic coordination               │
│  - Component delegation                      │
└────────────┬────────────────────────────────┘
             │
    ┌────────┴────────┬──────────┬────────────┐
    ↓                 ↓          ↓            ↓
ConfigManager  FileOperations  BackupOrchestrator  StatisticsTracker
```

## Design Principles

### SOLID Principles

**Single Responsibility Principle (SRP)**:
- Each class has one clear purpose
- ConfigManager: Configuration I/O only
- FileOperations: File system operations only
- BackupOrchestrator: Backup coordination only

**Open/Closed Principle (OCP)**:
- Open for extension, closed for modification
- New backup strategies via composition
- Extensible validation framework

**Liskov Substitution Principle (LSP)**:
- Derived classes maintain base contracts
- Worker threads extend QThread consistently

**Interface Segregation Principle (ISP)**:
- Focused interfaces prevent unnecessary dependencies
- Protocol-based dependency injection
- Minimal required methods per interface

**Dependency Inversion Principle (DIP)**:
- High-level modules depend on abstractions
- ViewModel depends on Model interface
- Components use callback functions (abstractions)

### Confident Code Design

**Validation at Boundaries**:
- Input validation at ViewModel and configuration loading
- Core components operate on validated data
- Eliminates defensive checks throughout codebase

**Pythonic Return Types**:
- `Path | None` instead of `tuple[Path | None, bool]`
- `None` indicates failure, explicit value indicates success
- Cleaner error handling

## MVVM Layers

### View Layer

**Responsibility**: Pure UI presentation

**Components**:
- `MainWindow`: Main application window
- `AddDotfileDialog`: Dialog for adding dotfiles
- `ProfileDialog`: Profile management dialog
- `SizeWarningDialog`: File size warnings
- `RecoveryDialog`: Error recovery options
- `HelpDialog`: Help and documentation

**Restrictions**:
- ❌ NO business logic
- ❌ NO direct Model access
- ❌ NO data validation
- ✅ ONLY UI state management

### ViewModel Layer

**Responsibility**: Presentation logic and coordination

**Key Class**: `DFBUViewModel`

**Responsibilities**:
- Expose properties and commands for View
- Manage worker threads for long operations
- Emit signals for View updates
- Coordinate Model operations
- Settings persistence

**Worker Threads**:
- `BackupWorker`: Background backup operations
- `RestoreWorker`: Background restore operations
- `SizeScanWorker`: Background size analysis

**Signals**:
- `config_loaded`, `config_saved`
- `backup_started`, `backup_progress`, `backup_finished`
- `restore_started`, `restore_progress`, `restore_finished`
- `status_message`, `error_message`

### Model Layer

**Responsibility**: Business logic and data management

**Facade**: `DFBUModel` - Unified interface to components

**Components**:
1. **ConfigManager** (821 LOC): Configuration I/O and YAML management
2. **FileOperations** (686 LOC): File system operations
3. **BackupOrchestrator** (553 LOC): Backup/restore coordination
4. **StatisticsTracker** (153 LOC): Operation metrics
5. **ErrorHandler** (439 LOC): Structured error handling
6. **VerificationManager** (356 LOC): Backup verification
7. **RestoreBackupManager** (272 LOC): Pre-restore safety backups
8. **SizeAnalyzer** (~200 LOC): File size analysis
9. **ProfileManager** (145 LOC): Profile management

## Component Architecture

### ConfigManager

**Purpose**: Configuration file management

**Responsibilities**:
- Load/save YAML files (settings.yaml, dotfiles.yaml, session.yaml)
- Dotfile CRUD operations
- Exclusion management
- Configuration validation

**Key Methods**:
```python
def load_config() -> tuple[bool, str]
def save_config() -> tuple[bool, str]
def add_dotfile(dotfile: DotFileDict) -> bool
def update_dotfile(index: int, dotfile: DotFileDict) -> bool
def remove_dotfile(index: int) -> bool
```

### FileOperations

**Purpose**: All file system operations

**Responsibilities**:
- Path expansion (~, environment variables)
- File/directory copying with metadata preservation
- Archive creation and extraction
- Permission checking
- File comparison

**Python 3.14 Features**:
```python
# Path.copy() with metadata preservation
src.copy(dest, follow_symlinks=True, preserve_metadata=True)
```

### BackupOrchestrator

**Purpose**: Backup/restore coordination

**Responsibilities**:
- Mirror backup execution
- Archive backup execution
- Restore operation coordination
- Progress tracking via callbacks
- Statistics integration

**Callback Pattern**:
```python
def execute_mirror_backup(
    dotfiles: list[DotFileDict],
    progress_callback: Callable[[int], None],
    item_processed_callback: Callable[[str, str], None]
) -> None
```

### Verification System

**VerificationManager** provides integrity checking:

1. **Existence Check**: Confirms files exist in backup
2. **Size Verification**: Compares file sizes
3. **Hash Verification**: SHA-256 hash comparison (optional)

**Verification Flow**:
```python
result = verification_manager.verify_backup(source, backup)
if result.passed:
    # Backup verified
else:
    # Handle verification failure
```

### Error Handling

**ErrorHandler** categorizes and manages errors:

**Error Categories**:
- `PERMISSION`: Access denied
- `NOT_FOUND`: Missing files
- `DISK_FULL`: Storage exhausted
- `NETWORK`: Connection issues
- `UNKNOWN`: Unexpected errors

**Recovery Flow**:
```python
error_info = error_handler.handle_error(exception, context)
if error_info.is_retryable:
    recovery_dialog.show(error_info)  # Retry/Skip/Abort
```

## Threading Model

### Main Thread

- UI rendering and event processing
- User input handling
- Signal/slot connections
- Lightweight ViewModel operations

### Worker Threads

- Backup operations (BackupWorker)
- Restore operations (RestoreWorker)
- Size analysis (SizeScanWorker)
- File copying and archiving

### Thread Safety

**Thread-Safe**:
- ✅ Qt signal emissions
- ✅ Read-only Model operations
- ✅ Statistics recording (atomic)

**Not Thread-Safe**:
- ❌ Direct widget updates from workers
- ❌ Modifying shared state without locks

**Best Practice**:
```python
# ✅ Correct: Emit signal from worker
self.progress_updated.emit(50)

# ❌ Wrong: Update widget from worker
self.progress_bar.setValue(50)  # Will crash!
```

## Data Flow

### Configuration Loading

```
User Action (View)
  └─> MainWindow.on_load_config_clicked()
      └─> viewmodel.command_load_config()
          └─> model.load_config()
              └─> config_manager.load_config()
                  ├─> Read YAML files
                  ├─> Parse with ruamel.yaml
                  ├─> Validate
                  └─> Return (success, message)
              └─> Emit config_loaded signal
          └─> MainWindow.on_config_loaded()
              └─> Update UI
```

### Backup Operation

```
User Action (View)
  └─> MainWindow.on_backup_clicked()
      └─> viewmodel.command_backup()
          ├─> Create BackupWorker thread
          ├─> Set parameters
          ├─> Connect signals
          └─> Start thread
              └─> BackupWorker.run()
                  └─> orchestrator.execute_mirror_backup()
                      ├─> Emit progress_updated
                      ├─> Emit item_processed
                      └─> Emit backup_finished
                  └─> View updates in real-time
```

## Type System

### Type Hint Coverage

**100% type hint coverage with strict mypy enforcement**

**Modern Python 3.10+ Syntax**:
```python
def process(items: list[str]) -> dict[str, int]: ...
value: str | None = None
callback: Callable[[int], None] = lambda x: None
```

### TypedDict Definitions

```python
class DotFileDict(TypedDict):
    application: str
    description: str
    paths: list[str]
    tags: str

class OptionsDict(TypedDict):
    mirror: bool
    archive: bool
    compression_level: int
    max_archives: int
```

## Testing Architecture

### Test Organization

```
DFBU/tests/                          # 25 test files
├── conftest.py                      # Fixtures
├── test_model*.py                   # Model tests
├── test_viewmodel_*.py              # ViewModel tests
├── test_backup_orchestrator.py      # Orchestrator tests
└── test_*.py                        # Component tests
```

### Test Markers

```python
@pytest.mark.unit          # Fast, isolated
@pytest.mark.integration   # Multi-component
@pytest.mark.gui          # Qt/GUI tests
@pytest.mark.slow         # Tests > 1 second
```

### Coverage

- **Overall**: 82% coverage
- **Model Layer**: 95%+
- **ViewModel Layer**: 90%+
- **Test Count**: 553 tests across 25 files

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Language** | Python 3.14+ | Modern Python features |
| **GUI** | PySide6 6.6+ | Qt6 bindings |
| **Config** | ruamel.yaml | YAML with comments |
| **Testing** | pytest, pytest-qt | Unit and GUI testing |
| **Type Checking** | mypy (strict) | Static type verification |
| **Package Manager** | UV | Fast dependency management |

## Project Structure

```
DFBU/
├── dfbu_gui.py                 # Application entry point
├── gui/
│   ├── model.py                # Model facade (856 LOC)
│   ├── viewmodel.py            # ViewModel (QObject-based)
│   ├── view.py                 # PySide6 UI
│   ├── config_manager.py       # Configuration (821 LOC)
│   ├── file_operations.py      # File ops (686 LOC)
│   ├── backup_orchestrator.py  # Coordination (553 LOC)
│   ├── statistics_tracker.py   # Metrics (153 LOC)
│   ├── error_handler.py        # Errors (439 LOC)
│   ├── verification_manager.py # Verification (356 LOC)
│   ├── restore_backup_manager.py # Safety (272 LOC)
│   ├── size_analyzer.py        # Size analysis (~200 LOC)
│   ├── profile_manager.py      # Profiles (145 LOC)
│   └── protocols.py            # Protocol interfaces
├── core/
│   ├── common_types.py         # TypedDict definitions
│   └── yaml_config.py          # YAML utilities
└── tests/                      # 553 tests, 25 files
```

## Design Patterns

### Facade Pattern

**DFBUModel** provides unified interface to components:
- Single entry point for ViewModel
- Backward compatible API
- Component coordination
- Clean delegation

### Observer Pattern

**Qt Signals/Slots** for reactive updates:
- Decoupled communication
- Type-safe connections
- Thread-safe across boundaries

### Strategy Pattern

**Backup modes** as strategies:
- Mirror strategy: Readable backups
- Archive strategy: Compressed backups
- Dual strategy: Both simultaneously

### Template Method

**Worker threads** follow template:
1. Setup in `__init__`
2. Execute in `run()`
3. Emit signals for updates
4. Clean up on completion

## Summary

DFBU's architecture demonstrates:

1. **Clean Separation**: MVVM with clear boundaries
2. **SOLID Principles**: Well-designed components
3. **Type Safety**: 100% type hint coverage
4. **Testability**: 82% coverage, 553 tests
5. **Performance**: Non-blocking UI via threading
6. **Maintainability**: Small, focused components
7. **Extensibility**: Open for extension, closed for modification

For detailed architecture documentation, see [ARCHITECTURE.md](https://github.com/L3DigitalNet/DFBU-Dotfiles-Backup-Utility/blob/main/DFBU/docs/ARCHITECTURE.md) in the repository.

---

**Navigation**: [Home](Home) | [Features](Features) | [Configuration](Configuration) | [Contributing](Contributing)
