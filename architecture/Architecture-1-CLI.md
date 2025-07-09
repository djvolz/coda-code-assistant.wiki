# CLI Module Architecture

## Code References
<!-- Primary files analyzed for this documentation -->
- Primary implementation: [`coda/cli/main.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/main.py)
- Interactive mode: [`coda/cli/interactive_cli.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/interactive_cli.py), [`coda/cli/interactive.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/interactive.py)
- Command registry: [`coda/cli/command_registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/command_registry.py)
- Chat session: [`coda/cli/chat_session.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/chat_session.py)
- Provider management: [`coda/cli/provider_manager.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/provider_manager.py)
- Tests: [`tests/cli/`](https://github.com/djvolz/coda-code-assistant/tree/main/tests/cli)
- Shared components: [`coda/cli/shared/`](https://github.com/djvolz/coda-code-assistant/tree/main/coda/cli/shared)

## Overview

The CLI module is responsible for the command-line interface of Coda Code Assistant. It provides both a basic mode for simple interactions and a rich interactive mode with auto-completion, themes, and advanced features. The main entry point is the `main()` function in [`coda/cli/main.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/main.py).

<!-- Line references for maintainers:
main() function: coda/cli/main.py:25-89
-->

## Module Structure

```
coda/cli/
├── __init__.py              # Module initialization
├── main.py                  # Entry point and basic mode
├── interactive.py           # Interactive mode runner
├── interactive_cli.py       # Interactive CLI implementation
├── chat_session.py          # Chat session management
├── command_registry.py      # Command definitions
├── provider_manager.py      # Provider initialization
├── error_handler.py         # Error handling
├── basic_commands.py        # Basic mode commands
├── agent_chat.py            # Agent integration
├── model_selector.py        # Model selection UI
├── theme_selector.py        # Theme selection UI
├── tool_chat.py            # Tool chat integration
└── shared/                  # Shared components
    ├── commands.py          # Command handler base
    ├── help.py             # Help formatting
    └── modes.py            # Developer modes
```

## Key Components

### Component 1: Entry Point
**Location**: [`coda/cli/main.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/main.py)

**Purpose**: Main entry point that determines CLI mode and initializes the application

**Key Functions**:
- `main()`: Click command that handles CLI arguments and mode selection
- `run_basic_mode()`: Executes basic CLI mode without prompt-toolkit
- `show_welcome_banner()`: Displays welcome message with version info

<!-- Line references:
main(): lines 25-89
run_basic_mode(): lines 91-138
show_welcome_banner(): lines 140-153
-->

### Component 2: Command Registry
**Location**: [`coda/cli/command_registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/command_registry.py)

**Purpose**: Centralized registry of all CLI commands with metadata and autocomplete support

**Key Classes**:
- `CommandType`: Enum defining command categories
- `CommandDefinition`: Dataclass for command metadata
- `CommandRegistry`: Central registry managing all commands

<!-- Line references:
CommandType: lines 8-14
CommandDefinition: lines 17-41
CommandRegistry: lines 64-346
-->

### Component 3: Interactive CLI
**Location**: [`coda/cli/interactive_cli.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/interactive_cli.py)

**Purpose**: Rich interactive interface with prompt-toolkit integration

**Key Classes**:
- `SlashCommand`: Command representation
- `SlashCommandCompleter`: Auto-completion provider
- `InteractiveCLI`: Main interactive CLI implementation

<!-- Line references:
SlashCommand: lines 23-31
SlashCommandCompleter: lines 33-110
InteractiveCLI: lines 144-656
-->

### Component 4: Chat Session
**Location**: [`coda/cli/chat_session.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/chat_session.py)

**Purpose**: Manages conversation flow for both basic and interactive modes

**Key Methods**:
- `stream_response()`: Handles streaming AI responses
- `run_one_shot()`: Single prompt execution
- `run_interactive()`: Interactive chat loop

<!-- Line references:
ChatSession class: lines 22-219
stream_response(): lines 56-114
run_one_shot(): lines 121-153
run_interactive(): lines 154-219
-->

## Implementation Details

### Design Patterns Used

#### Registry Pattern
**Implementation**: [`coda/cli/command_registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/command_registry.py)

```python
class CommandRegistry:
    """Central registry for all CLI commands."""
    
    def __init__(self):
        self.commands: Dict[str, CommandDefinition] = {}
        self._initialize_commands()
```

<!-- Line references:
class CommandRegistry: line 64
__init__: line 67
self.commands: line 68
_initialize_commands(): line 69
-->

#### Command Pattern
**Implementation**: [`coda/cli/shared/commands.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/shared/commands.py)

The command handler base class implements the command pattern:
```python
class CommandHandler(ABC):
    """Abstract base class for command handling."""
    
    @abstractmethod
    async def handle_command(self, command: str, args: str) -> CommandResult:
        """Handle a command with arguments."""
        pass
```

<!-- Line references:
CommandHandler class: lines 23-367
handle_command method: line 36
-->

#### Template Method Pattern
**Implementation**: [`coda/cli/shared/commands.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/shared/commands.py)

Base class provides shared implementations that subclasses can use:
```python
async def handle_mode_command(self, mode_name: str) -> CommandResult:
    """Shared implementation for mode switching."""
    # Implementation details...
```

<!-- Line references:
handle_mode_command: line 44
Implementation in shared/commands.py: lines 44-367
-->

### Data Flow

```mermaid
sequenceDiagram
    participant User
    participant Main as main.py
    participant CLI as InteractiveCLI
    participant Registry as CommandRegistry
    participant Session as ChatSession
    participant Provider
    
    User->>Main: coda chat
    Main->>Main: Load configuration
    Main->>CLI: Initialize interactive mode
    CLI->>Registry: Load command definitions
    
    loop Interactive Session
        CLI->>User: Display prompt
        User->>CLI: Input message/command
        alt Slash Command
            CLI->>Registry: Lookup command
            CLI->>CLI: Execute command handler
        else Chat Message
            CLI->>Session: Process message
            Session->>Provider: Send to AI
            Provider->>Session: Stream response
            Session->>CLI: Display response
        end
    end
```

### Class Hierarchy

```mermaid
classDiagram
    CommandHandler <|-- InteractiveCLI
    CommandHandler <|-- BasicCommands
    
    class CommandHandler {
        <<abstract>>
        +handle_command(command, args)
        +handle_mode_command(mode)
        +handle_model_command(args)
    }
    
    class InteractiveCLI {
        +get_input()
        +process_slash_command()
        +run()
    }
    
    class BasicCommands {
        +handle_command()
        +get_user_input()
    }
    
    note for CommandHandler "Base command handler class"
    note for InteractiveCLI "Rich interactive CLI implementation"
```

## API Reference

### Public Functions

#### `main(basic: bool, provider: str, model: str, chat: tuple, one_shot: bool) -> None`
**Location**: [`coda/cli/main.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/main.py)

**Purpose**: Main CLI entry point

**Parameters**:
- `basic` (bool): Use basic mode without prompt-toolkit
- `provider` (str): Provider name to use
- `model` (str): Model name to use
- `chat` (tuple): Initial chat messages
- `one_shot` (bool): Exit after first response

<!-- Line reference: line 25 -->

### Public Classes

#### `InteractiveCLI`
**Location**: [`coda/cli/interactive_cli.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/interactive_cli.py)

**Purpose**: Rich interactive CLI with auto-completion and themes

**Key Methods**:
- `__init__(self, provider, config, theme)`: Constructor
- `get_input(self) -> Optional[str]`: Get user input with features
- `process_slash_command(self, command: str) -> bool`: Handle commands
- `run(self)`: Main interactive loop

<!-- Line references:
Class definition: lines 144-656
__init__: line 150
get_input: line 361
process_slash_command: line 400
run: line 583
-->

#### `ChatSession`
**Location**: [`coda/cli/chat_session.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/chat_session.py)

**Purpose**: Manages chat conversations with AI providers

**Key Methods**:
- `__init__(self, provider, config, theme, mode)`: Constructor
- `stream_response(self, prompt: str)`: Stream AI response
- `run_interactive(self, handler)`: Interactive chat loop

<!-- Line references:
Class definition: lines 22-219
__init__: line 23
stream_response: line 56
run_interactive: line 154
-->

## Configuration

**Config File**: `~/.config/coda/config.toml`
**Config Class**: `coda/configuration.py:CodaConfig`

### Configuration Options
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| default_provider | str | "ollama" | Default AI provider |
| theme | str | "monokai" | UI color theme |
| autosave.enabled | bool | True | Auto-save sessions |
| debug | bool | False | Debug mode |

<!-- Line references for config usage:
default_provider: main.py:56
theme: main.py:72
autosave.enabled: interactive_cli.py:234
debug: error_handler.py:45
-->

## Dependencies

### Internal Dependencies
- `coda.configuration`: Configuration management
- `coda.providers`: AI provider implementations
- `coda.session`: Session persistence
- `coda.themes`: UI theming system
- `coda.agents`: Agent system for tools

<!-- Import line references:
coda.configuration: main.py:12
coda.providers: provider_manager.py:5
coda.session: interactive_cli.py:17
coda.themes: main.py:16
coda.agents: agent_chat.py:6
-->

### External Dependencies
- `click>=8.1.7`: Command-line interface creation
- `prompt_toolkit>=3.0.36`: Rich terminal UI
- `rich>=13.7.0`: Terminal formatting and tables

## Testing

### Test Coverage
- Unit tests: `tests/cli/test_interactive_cli.py`
- Integration tests: `tests/cli/test_interactive.py`
- Command tests: `tests/cli/test_basic_commands.py`

### Key Test Cases
1. **Interactive Mode Tests**: Tests CLI initialization and commands
2. **Basic Mode Tests**: Tests basic mode functionality
3. **Help System Tests**: Tests help text generation

<!-- Test file line references:
Interactive Mode Tests: test_interactive_cli.py:23-145
Basic Mode Tests: test_basic_commands.py:15-89
Help System Tests: test_help_regressions.py:12-67
-->

## Error Handling

### Exception Types
- `ProviderError`: Provider initialization failures
- `ConfigurationError`: Missing configuration
- `KeyboardInterrupt`: Handled for clean exit

<!-- Exception location references:
ProviderError: error_handler.py:23
ConfigurationError: error_handler.py:34
KeyboardInterrupt handling: interactive_cli.py:589
-->

### Error Flow
```python
try:
    provider = initialize_provider()
except ProviderError as e:
    self.display_error(e)  # User-friendly error display
```

<!-- Code reference: error_handler.py:20-65 -->

## Performance Considerations

1. **Lazy Loading**: Commands loaded on-demand
2. **Streaming Responses**: AI responses streamed character by character
3. **Async I/O**: Interactive mode uses async for responsiveness

<!-- Implementation references:
Lazy Loading: command_registry.py:69
Streaming Responses: chat_session.py:73-98
-->

## Security Considerations

1. **No Credential Storage**: API keys read from environment variables
2. **Path Validation**: File paths validated before operations
3. **Command Injection**: No shell command execution without explicit tools

## Examples

### Basic Usage
```bash
# One-shot query
coda chat "What is Python?"

# Interactive mode
coda chat

# With specific provider
coda chat --provider ollama --model llama3
```

### Advanced Usage
```python
cli = InteractiveCLI(
    provider=mock_provider,
    config=config,
    theme=Theme.get_theme("monokai")
)
result = await cli.process_slash_command("/help")
```

<!-- Example from: tests/cli/test_interactive_cli.py:45 -->

## Integration Points

### With Other Modules
1. **Provider Module**: Provider initialization and management
2. **Session Module**: Session persistence and restoration
3. **Agent Module**: Tool execution and agent interactions
4. **Theme Module**: Applied throughout UI rendering

<!-- Integration line references:
Provider Module: provider_manager.py:19-37
Session Module: interactive_cli.py:217-245
Agent Module: agent_chat.py:34-56
-->

### Extension Points
1. **New Commands**: Add to `command_registry.py` registry
2. **New Modes**: Extend `shared/modes.py` enums
3. **Custom Completers**: Implement completer in `interactive_cli.py`

## Known Limitations

1. **Windows Support**: Limited prompt-toolkit features on Windows
2. **Emoji Rendering**: Requires terminal with emoji support

<!-- Code references:
Windows Support comment: main.py:45
Emoji Rendering: theme_selector.py:23
-->

<!-- Verification Checklist
- [x] All file paths verified to exist
- [x] All line numbers checked for accuracy  
- [x] All class/function names validated
- [x] Code snippets verified from source
- [x] Diagrams match actual code structure
- [x] Examples tested from test files
- [x] Cross-references to other modules verified
- [x] Configuration options match actual usage
-->

## References

### Related Documentation
- [Architecture Overview](Architecture.md)
- [Provider Module Architecture](Architecture-3-Providers.md)
- [Session Module Architecture](Architecture-5-Session.md)

### Source Files
All files referenced in this document:
- [`coda/cli/main.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/main.py)
- [`coda/cli/interactive_cli.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/interactive_cli.py)
- [`coda/cli/command_registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/command_registry.py)
- [`coda/cli/chat_session.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/chat_session.py)
- [`coda/cli/provider_manager.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/provider_manager.py)
- [`coda/cli/shared/commands.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/shared/commands.py)
- [`coda/cli/shared/modes.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/cli/shared/modes.py)
- [`tests/cli/test_interactive_cli.py`](https://github.com/djvolz/coda-code-assistant/blob/main/tests/cli/test_interactive_cli.py)
- [`tests/cli/test_basic_commands.py`](https://github.com/djvolz/coda-code-assistant/blob/main/tests/cli/test_basic_commands.py)