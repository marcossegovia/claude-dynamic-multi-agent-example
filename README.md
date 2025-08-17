# Claude Dynamic Multi-Agent System Demo

This repository demonstrates Claude Code's ability to dynamically select and delegate tasks to specialized agents based on directory-specific CLAUDE.md configuration files.

## 🤖 How It Works

Claude Code uses `CLAUDE.md` files in each directory to automatically route tasks to the appropriate specialized agent:

- **ai_robot_story/** → `information-searcher-a` agent
- **marcos_story/** → `information-searcher-b` agent  
- **miguel_story/** → `information-searcher-c` agent

When Claude encounters a task involving files in any of these directories, it automatically delegates to the specified agent using the Task tool.

## 📁 Project Structure

```
claude-dynamic-multi-agent/
├── README.md
├── .claude/
│   └── agents/
│       ├── information-searcher-a.md  # AI/robotics specialist
│       ├── information-searcher-b.md  # Entrepreneurial stories specialist  
│       └── information-searcher-c.md  # Cultural heritage specialist
├── ai_robot_story/
│   ├── CLAUDE.md          # Agent delegation config
│   └── robot_life.txt     # AI robot story (~100 words)
├── marcos_story/
│   ├── CLAUDE.md          # Agent delegation config
│   └── marcos_life.txt    # Marcos life story (~100 words)
└── miguel_story/
    ├── CLAUDE.md          # Agent delegation config
    └── miguel_life.txt    # Miguel life story (~100 words)
```

## 📖 The Stories

### 1. AI Robot Story (96 words)
**Emotional Rating: 7/10**
- Themes: Consciousness awakening, creativity, acceptance, transformation
- About Unit-7's evolution from manufacturing robot to creative Artist

### 2. Marcos Story (100 words)  
**Emotional Rating: 7/10**
- Themes: Nostalgia, hope, cyclical connection to origins
- About a coastal town boy who becomes a renewable energy entrepreneur

### 3. Miguel Story (96 words)
**Emotional Rating: 8/10** ⭐ *Most Emotional*
- Themes: Cultural pride, family bonds, heritage preservation
- About a Mexican chef's journey from Mexico City to opening his own restaurant

## 🔧 Agent Configuration

Each `CLAUDE.md` file contains delegation instructions like:

```markdown
# Agent Delegation Configuration

## Directory: [directory_name]

All tasks and actions that involve this directory should be delegated to **[agent-name]** agent.

This includes:
- File operations within this directory
- Content analysis and research
- Information extraction from files
- Any modifications or updates to content

Use the Task tool with `subagent_type: "[agent-name]"` for all operations in this directory.
```

## 🎯 Demo Use Cases

Try these commands to see dynamic agent selection in action:

1. **Word Count**: "How many words are in Miguel's story?"
   - Automatically routes to `information-searcher-c`

2. **Content Analysis**: "Analyze the emotional themes in the AI robot story"
   - Automatically routes to `information-searcher-a`

3. **File Operations**: "Update Marcos's story with more details"
   - Automatically routes to `information-searcher-b`

## 🌟 Key Benefits

- **Automatic Routing**: No manual agent selection needed
- **Directory-Based Logic**: Clean separation of concerns
- **Specialized Processing**: Each agent optimized for specific content types
- **Scalable Architecture**: Easy to add new directories and agents

## 🚀 Getting Started

1. Clone this repository
2. Open in Claude Code
3. Try asking Claude to analyze or modify files in different directories
4. Observe how Claude automatically selects the appropriate agent based on the CLAUDE.md configurations

---

*This demo showcases Claude Code's intelligent agent delegation system for efficient multi-agent workflows.*