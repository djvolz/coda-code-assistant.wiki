# System Context Diagram

<!-- Last reviewed: 2025-01-09 -->

## Overview

This document presents the C4 Level 1 System Context diagram for Coda Code Assistant, showing how the system interacts with external entities and services.

<!-- Code References
Primary implementation: coda/cli/main.py
Provider integrations: coda/providers/
Tool integrations: coda/tools/
Session management: coda/session/
-->

## System Context Diagram

```plantuml
@startuml
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Context.puml

title System Context Diagram for Coda Code Assistant

Person(user, "Developer", "Software developer using Coda for AI-assisted development")

System_Boundary(coda, "Coda Code Assistant") {
    System(coda_cli, "Coda CLI", "Command-line interface for AI-powered coding assistance")
}

System_Ext(openai, "OpenAI API", "GPT models for code generation and assistance")
System_Ext(anthropic, "Anthropic API", "Claude models for advanced reasoning")
System_Ext(litellm, "LiteLLM", "Unified interface for multiple LLM providers")
System_Ext(oci, "OCI GenAI", "Oracle Cloud Infrastructure AI services")
System_Ext(ollama, "Ollama", "Local LLM deployment")
System_Ext(filesystem, "Local Filesystem", "Project files and code repositories")
System_Ext(mcp, "MCP Servers", "Model Context Protocol servers for extended capabilities")
System_Ext(git, "Git Repository", "Version control system")

Rel(user, coda_cli, "Uses", "Terminal/Shell")
Rel(coda_cli, openai, "Queries", "HTTPS/REST")
Rel(coda_cli, anthropic, "Queries", "HTTPS/REST")
Rel(coda_cli, litellm, "Queries", "HTTPS/REST")
Rel(coda_cli, oci, "Queries", "HTTPS/REST")
Rel(coda_cli, ollama, "Queries", "HTTP/REST")
Rel(coda_cli, filesystem, "Reads/Writes", "OS File API")
Rel(coda_cli, mcp, "Communicates", "JSON-RPC")
Rel(coda_cli, git, "Manages", "Git CLI")

@enduml
```

## Context Elements

### Primary User
- **Developer**: Software engineers using Coda for AI-assisted development tasks
<!-- User interaction implemented in: coda/cli/interactive.py -->

### Core System
- **Coda CLI**: The main command-line application that orchestrates all functionality
<!-- Main entry point: coda/cli/main.py -->

### External Systems

#### AI Model Providers
1. **OpenAI API**
   - Provides GPT-3.5, GPT-4, and other OpenAI models
   - Used for code generation, explanation, and general assistance
   <!-- Implementation: coda/providers/openai_provider.py -->

2. **Anthropic API**
   - Provides Claude models for advanced reasoning
   - Supports function calling and structured outputs
   <!-- Implementation: coda/providers/anthropic_provider.py -->

3. **LiteLLM**
   - Unified interface for 100+ LLM providers
   - Simplifies integration with various AI services
   <!-- Implementation: coda/providers/litellm_provider.py -->

4. **OCI GenAI**
   - Oracle Cloud Infrastructure generative AI services
   - Enterprise-grade AI capabilities
   <!-- Implementation: coda/providers/oci_genai_provider.py -->

5. **Ollama**
   - Local LLM deployment and management
   - Enables offline AI capabilities
   <!-- Implementation: coda/providers/ollama_provider.py -->

#### Local Resources
1. **Local Filesystem**
   - Read and write project files
   - Navigate directory structures
   - Manage code artifacts
   <!-- File operations: coda/tools/file_tools.py -->

2. **Git Repository**
   - Version control integration
   - Commit management
   - Branch operations
   <!-- Git operations: coda/tools/git_tools.py -->

#### Extended Capabilities
1. **MCP Servers**
   - Model Context Protocol servers
   - Extend Coda with custom tools and capabilities
   - Plugin-based architecture
   <!-- MCP integration: coda/tools/mcp_manager.py -->

## Data Flow Summary

### Inbound Data
- User commands and queries via CLI
- File content from local filesystem
- Git repository state and history
- MCP server capabilities and responses

### Outbound Data
- AI model queries with context
- File modifications and creations
- Git operations (commits, branches)
- MCP server requests

### Security Boundaries
- All external API calls use HTTPS (except local Ollama)
- API keys stored securely in environment or config files
- File system access restricted to user permissions
- MCP servers run in isolated processes

## Key Architectural Decisions

1. **Multi-Provider Support**: Abstract provider interface allows seamless switching between AI services
<!-- Provider abstraction: coda/providers/base.py -->

2. **Local-First Design**: Core functionality works offline with Ollama, online features are additive
<!-- Offline support: coda/providers/ollama_provider.py -->

3. **Extensibility via MCP**: Plugin architecture enables custom tool development without core modifications
<!-- MCP framework: coda/tools/mcp_manager.py -->

4. **Session Persistence**: All interactions are automatically saved for continuity
<!-- Session management: coda/session/manager.py -->

## Next Steps

- [Component Diagram](Component-Diagram.md) - Internal system architecture
- [Deployment Architecture](../Deployment-Architecture.md) - Infrastructure and deployment options
- [Integration Patterns](Integration-Patterns.md) - How to integrate with external systems