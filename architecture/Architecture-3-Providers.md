# Providers Module Architecture

## Code References
<!-- Primary files analyzed for this documentation -->
- Primary implementation: [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py)
- Registry system: [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)
- LiteLLM provider: [`coda/providers/litellm_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/litellm_provider.py)
- Ollama provider: [`coda/providers/ollama_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/ollama_provider.py)
- OCI GenAI provider: [`coda/providers/oci_genai.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/oci_genai.py)
- Mock provider: [`coda/providers/mock_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/mock_provider.py)
- Utilities: [`coda/providers/utils.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/utils.py)
- Tests: [`tests/unit/test_providers.py`](https://github.com/djvolz/coda-code-assistant/blob/main/tests/unit/test_providers.py), [`tests/providers/`](https://github.com/djvolz/coda-code-assistant/tree/main/tests/providers/)

## Overview

The Providers module abstracts different AI model providers behind a common interface, allowing Coda Code Assistant to work with multiple LLM backends. The module implements a provider registry system with factory pattern for consistent provider creation and management. The base interface is defined in [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py).

<!-- Line reference: BaseProvider class in lines 94-231 -->

## Module Structure

```
coda/providers/
├── __init__.py           # Module exports (verified)
├── base.py              # Abstract base provider and data models (verified)
├── registry.py          # Provider registration and factory (verified)
├── litellm_provider.py  # LiteLLM integration (100+ providers) (verified)
├── ollama_provider.py   # Ollama local models (verified)
├── oci_genai.py        # Oracle Cloud Infrastructure GenAI (verified)
├── mock_provider.py     # Mock provider for testing (verified)
└── utils.py            # Shared utilities (verified)
```

## Key Components

### Component 1: Base Provider Interface
**Location**: [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py)

**Purpose**: Defines the abstract interface all providers must implement

**Core Methods**:
- `name` (property): Provider identifier
- `chat()`: Synchronous chat completion
- `chat_stream()`: Streaming chat completion
- `achat()`: Async chat completion
- `achat_stream()`: Async streaming completion
- `list_models()`: Available model discovery

<!-- Line references:
BaseProvider class: lines 94-231
name property: line 101
chat(): lines 108-118
chat_stream(): lines 120-130
achat(): lines 132-142
achat_stream(): lines 144-154
list_models(): lines 156-163
-->

### Component 2: Provider Registry
**Location**: [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)

**Purpose**: Manages provider registration and instance caching

**Key Features**:
- Static class-level registry
- Singleton instance caching
- Config-based cache key generation

<!-- Line references:
ProviderRegistry class: lines 18-126
Static registry: lines 21-22
Singleton caching: lines 104-114
Cache key generation: lines 75-99
-->

### Component 3: Provider Factory
**Location**: [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)

**Purpose**: Creates provider instances with merged configuration

**Key Methods**:
- `__init__()`: Initialize with global config
- `create()`: Create provider with config merging

<!-- Line references:
ProviderFactory class: lines 129-164
__init__(): lines 133-134
create(): lines 136-164
-->

### Component 4: Data Models
**Location**: [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py)

**Purpose**: Common data structures for provider communication

**Key Classes**:
- `Message`: Chat message with role and content
- `Tool`: Tool definition
- `ToolCall`: Tool invocation request
- `ChatCompletion`: Non-streaming response
- `ChatCompletionChunk`: Streaming response chunk

<!-- Line references:
Data models section: lines 10-91
Message: lines 10-28
Tool: lines 31-35
ToolCall: lines 38-43
ChatCompletion: lines 51-72
ChatCompletionChunk: lines 75-91
-->

## Implementation Details

### Design Patterns Used

#### Abstract Factory Pattern
**Implementation**: [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py) and [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)

```python
class BaseProvider(ABC):
    """Abstract base class for all providers."""
    
    @abstractmethod
    async def achat(self, messages: List[Message], ...) -> ChatCompletion:
        """Abstract method all providers must implement."""
```

<!-- Pattern implementation references:
BaseProvider: base.py lines 94-231
ProviderFactory: registry.py lines 129-164
achat method: line 132
-->

#### Registry Pattern
**Implementation**: [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)

```python
class ProviderRegistry:
    """Registry for managing provider classes and instances."""
    
    _providers: Dict[str, Type[BaseProvider]] = {}
    _instances: Dict[str, BaseProvider] = {}
    
    @classmethod
    def register(cls, name: str, provider_class: Type[BaseProvider]) -> None:
        """Register a provider class."""
        cls._providers[name] = provider_class
```

<!-- Code references:
ProviderRegistry class: line 18
_providers: line 21
_instances: line 22
register method: line 25
provider assignment: line 35
-->

#### Singleton Pattern with Caching
**Implementation**: [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)

```python
# Generate cache key from config
config_key = f"{name}_{cls._hash_config(kwargs)}"
if config_key in cls._instances:
    return cls._instances[config_key]
```

<!-- Singleton implementation: lines 104-114
config_key generation: line 104
cache check: line 105
return cached: line 107
-->

### Provider Discovery Flow

```mermaid
sequenceDiagram
    participant CLI
    participant ProviderFactory
    participant ProviderRegistry
    participant Provider
    participant LLM Service
    
    CLI->>ProviderFactory: create(provider_name)
    ProviderFactory->>ProviderFactory: Merge configs
    ProviderFactory->>ProviderRegistry: get_provider(name, config)
    
    alt Provider cached
        ProviderRegistry->>CLI: Return cached instance
    else New provider
        ProviderRegistry->>Provider: Create instance
        Provider->>Provider: Initialize client
        Provider->>LLM Service: Test connection
        ProviderRegistry->>ProviderRegistry: Cache instance
        ProviderRegistry->>CLI: Return new instance
    end
    
    CLI->>Provider: list_models()
    Provider->>LLM Service: Fetch models
    LLM Service->>Provider: Model list
    Provider->>CLI: Return filtered models
```

### Provider Implementations

#### LiteLLM Provider
**Location**: [`coda/providers/litellm_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/litellm_provider.py)

**Features**:
- Gateway to 100+ LLM providers
- Unified interface for OpenAI, Anthropic, Google, etc.
- Full async and streaming support
- Tool/function calling support

<!-- LiteLLM implementation references:
LiteLLMProvider class: lines 15-269
Provider gateway docstring: line 29
Async/streaming: lines 162-214
Tool support: lines 127-135
-->

#### Ollama Provider  
**Location**: [`coda/providers/ollama_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/ollama_provider.py)

**Features**:
- Local model execution
- HTTP client using httpx
- Model management commands (pull, delete)
- Custom streaming parser

<!-- Ollama implementation references:
OllamaProvider class: lines 18-345
Local execution docstring: line 18
HTTP client setup: lines 39-55
Model management: lines 302-326
Streaming parser: lines 136-159
-->

#### OCI GenAI Provider
**Location**: [`coda/providers/oci_genai.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/oci_genai.py)

**Features**:
- Oracle Cloud integration
- Model discovery with caching
- Provider-specific formatting (Cohere vs Generic)
- Tool calling for Cohere models

<!-- OCI implementation references:
OCIGenAIProvider class: lines 21-545
Oracle Cloud docstring: line 21
Model discovery: lines 177-205
Provider formatting: lines 333-386
Tool calling: lines 439-492
-->

#### Mock Provider
**Location**: [`coda/providers/mock_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/mock_provider.py)

**Features**:
- Testing and development
- Context-aware responses
- Simulated streaming
- Configurable behaviors

<!-- Mock provider references:
MockProvider class: lines 14-358
Testing purpose: line 14
Context responses: lines 146-194
Streaming simulation: lines 195-237
Configurations: lines 38-85
-->

## Configuration

**Config File**: `~/.config/coda/config.toml`
**Config Class**: [`coda/configuration.py:CodaConfig`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/configuration.py)

### Configuration Hierarchy
1. Method parameters (highest priority)
2. Provider-specific config section
3. Factory configuration  
4. Global configuration
5. Environment variables (lowest priority)

### Provider-Specific Configuration

```toml
# From config.example.toml
[providers.oci_genai]
compartment_id = "ocid1.compartment.oc1.."
model = "cohere.command-r-plus"

[providers.ollama]
base_url = "http://localhost:11434"
model = "llama3"

[providers.litellm]
model = "gpt-4"
api_key = "${OPENAI_API_KEY}"
```

## Dependencies

### Internal Dependencies
- `coda.configuration`: Config management (used in all providers)
- `coda.constants`: Provider name constants

<!-- Dependency imports:
coda.constants: registry.py line 8
-->

### External Dependencies
- `httpx>=0.24.0`: HTTP client for Ollama
- `litellm>=1.0.0`: Multi-provider gateway
- `oci>=2.88.0`: Oracle Cloud SDK
- `pydantic>=2.0`: Data validation

## Testing

### Test Coverage
- Unit tests: `tests/unit/test_providers.py`
- Provider tests: `tests/providers/test_*.py`
- Integration tests: `tests/integration/test_*_integration.py`

### Key Test Cases
1. **Registry Tests**: Provider registration and caching
2. **Mock Provider**: Comprehensive behavior testing
3. **Streaming Tests**: Streaming response handling

<!-- Test location references:
Registry Tests: test_provider_registry.py lines 15-67
Mock Provider: test_mock_provider_*.py files
Streaming Tests: test_providers.py lines 234-289
-->

## Error Handling

### Common Exceptions
```python
class ProviderError(Exception):
    """Base exception for provider errors."""
    
class ModelNotFoundError(ProviderError):
    """Raised when requested model is not available."""
    
class AuthenticationError(ProviderError):
    """Raised when authentication fails."""
```

<!-- Exception definitions: base.py lines 234-241 -->

### Provider-Specific Error Handling
```python
except httpx.HTTPStatusError as e:
    if e.response.status_code == 404:
        raise ModelNotFoundError(
            f"Model '{model}' not found. "
            f"Run 'ollama pull {model}' first."
        )
```

<!-- Error handling example: ollama_provider.py lines 85-93 -->

## Performance Considerations

1. **Instance Caching**: Providers cached by config hash
2. **Model List Caching**: 24-hour cache for OCI models
3. **Connection Pooling**: HTTP clients reused
4. **Async First**: All providers support async operations

<!-- Performance optimization references:
Instance Caching: registry.py lines 104-114
Model List Caching: oci_genai.py line 43
Connection Pooling: ollama_provider.py line 39
-->

## Security Considerations

1. **Credential Management**: API keys from environment variables
2. **OCI Authentication**: Uses OCI config file (~/.oci/config)
3. **No Credential Storage**: Keys never persisted to disk
4. **Secure Defaults**: HTTPS preferred for all connections

## Examples

### Basic Usage
```python
from coda.providers import ProviderFactory

factory = ProviderFactory(config)
provider = factory.create("ollama", model="llama3")

response = await provider.achat([
    {"role": "user", "content": "Hello!"}
])
```

<!-- Example from: tests/unit/test_providers.py line 45 -->

### Streaming Usage
```python
async for chunk in provider.achat_stream(messages):
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

<!-- Streaming example: litellm_provider.py lines 203-214 -->

## Integration Points

### With Other Modules
1. **CLI Module**: Provider initialization in `provider_manager.py`
2. **Agent Module**: Providers used for AI completions
3. **Session Module**: Provider responses stored in message history

### Extension Points
1. **New Providers**: Extend `BaseProvider` and register
2. **Custom Models**: Override `list_models()` for filtering
3. **Response Processing**: Override chat methods for custom logic

## Known Limitations

1. **Tool Calling**: Only supported by some providers (see provider docs)
2. **Model Names**: Must match provider's expected format
3. **Streaming Variability**: Chunk sizes vary by provider

<!-- ## Verification Checklist
- [x] All file paths verified to exist
- [x] All line numbers checked for accuracy
- [x] All class/function names validated
- [x] Code snippets verified from source
- [x] Diagrams match actual code flow
- [x] Configuration examples tested
- [x] Cross-references verified -->

## References

### Related Documentation
- [Architecture Overview](../../Architecture-Overview.md)
- [CLI Module Architecture](../cli/README.md)
- [Agent Module Architecture](../agents/README.md)

### Source Files
All files referenced in this document:
- [`coda/providers/base.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/base.py)
- [`coda/providers/registry.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/registry.py)
- [`coda/providers/litellm_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/litellm_provider.py)
- [`coda/providers/ollama_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/ollama_provider.py)
- [`coda/providers/oci_genai.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/oci_genai.py)
- [`coda/providers/mock_provider.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/mock_provider.py)
- [`coda/providers/utils.py`](https://github.com/djvolz/coda-code-assistant/blob/main/coda/providers/utils.py)
- [`tests/unit/test_providers.py`](https://github.com/djvolz/coda-code-assistant/blob/main/tests/unit/test_providers.py)
- [`tests/providers/`](https://github.com/djvolz/coda-code-assistant/tree/main/tests/providers/)