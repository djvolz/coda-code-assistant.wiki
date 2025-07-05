# Session Management

Coda's session management feature allows you to save, load, and manage your AI conversations. This powerful functionality enables you to:

- **Persist conversations** across CLI sessions
- **Resume conversations** exactly where you left off
- **Branch conversations** to explore different paths
- **Search through** past conversations
- **Export conversations** in multiple formats
- **Auto-save** important discussions

## Quick Start

```bash
# Save current conversation
/session save "My Python Project"

# Load a previous session
/session load "My Python Project"

# Load the most recent session
/session last

# List all saved sessions
/session list
```

## Core Concepts

### What is a Session?

A session in Coda represents a complete conversation between you and the AI assistant. Each session includes:

- **Messages**: The full conversation history (user prompts and AI responses)
- **Metadata**: Provider, model, timestamps, token usage, and costs
- **Configuration**: The settings used during the conversation
- **Relationships**: Parent sessions for branched conversations

### Session Lifecycle

1. **Creation**: Sessions can be created manually or automatically
2. **Active**: The current working session
3. **Saved**: Persisted to the database for future use
4. **Archived**: Older sessions moved to archive (coming soon)
5. **Deleted**: Removed from the system

## Commands Reference

### Save Session

Save the current conversation with a descriptive name:

```bash
/session save "Project Debugging Session"
# or use the short form
/s save "Quick Fix"
```

You'll be prompted for an optional description to help you remember the context later.

### Load Session

Load a previously saved session by name or ID:

```bash
# Load by name
/session load "Project Debugging Session"

# Load by partial ID
/session load abc123

# Short form
/s l "Quick Fix"
```

When you load a session:
- The entire conversation history is restored
- The AI retains context from the loaded conversation
- You can continue the conversation seamlessly

### Load Last Session

Quickly load your most recent session:

```bash
/session last
```

This is perfect for resuming work after a break or terminal restart.

### List Sessions

View all your saved sessions:

```bash
/session list
# or
/s ls
```

The list shows:
- Session ID (truncated for readability)
- Name
- Provider and model used
- Number of messages
- Last active timestamp

### Branch Session

Create a new branch from the current conversation:

```bash
/session branch "Alternative Approach"
# or
/s b "Try Different Method"
```

Branching is useful when you want to:
- Explore different solutions to a problem
- Test alternative approaches
- Keep the original conversation intact

### Delete Session

Remove a session you no longer need:

```bash
/session delete "Old Session"
# or
/s rm abc123
```

You'll be asked to confirm before deletion.

### Session Info

View detailed information about a session:

```bash
# Current session info
/session info

# Specific session info
/session info "My Session"
/s i abc123
```

Shows:
- Full session ID
- Name and description
- Provider and model details
- Creation and update timestamps
- Token usage and costs
- Parent session (if branched)

### Search Sessions

Search through all your sessions by content:

```bash
/session search "python decorators"
```

The search looks through all messages and returns:
- Matching sessions
- Relevant message excerpts
- Number of matches per session

### Rename Session

Rename an existing session:

```bash
# Rename current session
/session rename "Better Name"

# Rename specific session
/session rename abc123 "New Name"
```

## Export Functionality

Export your conversations in various formats:

```bash
# Export current session
/export markdown
/export json
/export txt
/export html

# Export specific session
/export markdown "My Session"
/e json abc123
```

Files are saved to `~/Documents/coda_exports/` with timestamped filenames.

### Export Formats

- **Markdown**: Human-readable with formatting and metadata
- **JSON**: Complete data including all metadata, tokens, and costs
- **Text**: Plain text transcript
- **HTML**: Styled webpage with syntax highlighting

## Auto-Save Feature

Coda automatically saves your conversations to prevent data loss. Auto-save triggers when:

1. You send your first message (user)
2. The AI responds (assistant)
3. The conversation has meaningful content

Auto-saved sessions are named with timestamps (e.g., `auto-20241217_143052`) and can be renamed later.

### Managing Auto-Save

Auto-save is enabled by default. When it triggers, you'll see a subtle notification:

```
💾 Auto-saved session: auto-20241217_143052
```

You can then rename the session:

```bash
/session rename "Meaningful Name"
```

## Session Context Management

When loading sessions with many messages, Coda intelligently manages context to stay within model token limits:

### Context Windowing

- **Automatic**: Fits messages within model constraints
- **Intelligent**: Preserves most recent and relevant messages
- **Summary**: Creates summaries of truncated content
- **Configurable**: Adjust windowing behavior (coming soon)

### Memory Persistence

When you load a session:
1. All messages are loaded into memory
2. The conversation history is provided to the AI
3. The AI can reference any part of the loaded conversation
4. Context continuity is maintained

## Database Storage

Sessions are stored in a local SQLite database at:
- **Default location**: `~/.cache/coda/sessions.db`
- **Portable**: Can be backed up or synced
- **Efficient**: Fast full-text search capabilities
- **Secure**: Your conversations stay local

## Best Practices

### Naming Conventions

Use descriptive names that help you find sessions later:
- ✅ "Python Decorator Tutorial"
- ✅ "Debug: Auth Token Issue 2024-03"
- ✅ "Project X: API Design Discussion"
- ❌ "Session 1"
- ❌ "Test"

### When to Save

Save sessions when:
- You've had a valuable technical discussion
- You've solved a complex problem
- You want to reference the conversation later
- Before trying experimental approaches (then branch)

### Session Organization

- Use consistent naming patterns
- Add descriptions for complex sessions
- Delete old sessions you no longer need
- Export important sessions for backup

## Advanced Usage

### Branching Strategies

Use branches to explore different paths:

```bash
# Save main approach
/session save "Main Implementation"

# Try alternative
/session branch "Async Approach"
# ... experiment with async code ...

# Try another alternative
/session load "Main Implementation"
/session branch "Threading Approach"
# ... experiment with threads ...
```

### Session Templates

Create reusable session "templates":

1. Start a session with common setup
2. Save it with a template name
3. Branch from it for new projects

```bash
# Create template
/session save "Python Project Template"

# Use template
/session load "Python Project Template"
/session branch "New Flask App"
```

### Collaborative Workflows

Share sessions with team members:

1. Export session as JSON or Markdown
2. Share the exported file
3. Team member imports (coming soon)

## Troubleshooting

### Session Not Loading

If a session doesn't load properly:
1. Check the session exists: `/session list`
2. Verify the name/ID: `/session info <name>`
3. Look for error messages
4. Check database permissions

### AI Doesn't Remember Context

After loading a session:
1. Look for "Restored X messages to conversation history"
2. Verify session has messages: `/session info`
3. Check you're using a supported provider
4. Ensure the model supports conversation context

### Auto-Save Issues

If auto-save fails:
- Check disk space
- Verify database permissions
- Look for error messages
- Disable temporarily if needed (feature coming)

### Large Sessions

For sessions with many messages:
- Export and archive old conversations
- Use branches instead of extending indefinitely
- Consider token limits of your model
- Delete unnecessary sessions

## Future Enhancements

Planned improvements to session management:

- **Session Tags**: Organize with tags and categories
- **Session Sharing**: Import/export with team members
- **Cloud Backup**: Optional encrypted cloud storage
- **Session Analytics**: Token usage and cost tracking
- **Auto-Archive**: Automatic archival of old sessions
- **Session Merge**: Combine related conversations
- **Global Search**: Search across all sessions instantly

## Related Documentation

- [[Getting Started]] - Basic Coda usage
- [[Command Reference]] - All available commands
- [[AI Modes]] - Using different AI personalities
- [[Configuration]] - Customizing Coda settings