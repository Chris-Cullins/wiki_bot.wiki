I'll analyze the repository structure and examine key files to identify the architectural patterns and create a comprehensive Architecture.md document.Now let me examine some of the prompt files to better understand the AI-driven workflow:Perfect! Now I have a comprehensive understanding of the repository. Let me create the Architecture.md document:Let me check if the file exists first:The file exists, so I need to read it first:Now I can write the comprehensive Architecture.md file:I've created a comprehensive Architecture.md document for your repository. Here's what I've included:

## Summary

The document provides a complete architectural analysis of the Wiki Bot application:

### 1. **Overall Architectural Pattern**
- **Phased Pipeline Architecture** with sequential processing stages
- **Layered architecture** with separation between data gathering, AI orchestration, and persistence
- AI-driven workflow using Claude Agent SDK as the intelligence layer

### 2. **Key Directories**
Detailed descriptions of:
- `/src` - Core application logic
- `/src/prompts` - Template-based AI prompts
- `/src/wiki-storage` - Storage layer abstractions
- `/.wiki` - Local wiki checkouts
- `/backlog` - Planning documents

### 3. **Architectural Areas (7 distinct areas)**
1. **Application Orchestration** - Entry point and workflow coordination
2. **Configuration Management** - Environment-based config and validation
3. **Repository Analysis** - Filesystem crawling and structure building
4. **AI-Powered Generation** - Core documentation engine using Claude SDK
5. **Prompt System** - Template management for AI interactions
6. **Storage Layer** - Wiki persistence via git operations
7. **Development & Testing** - Mock implementations and test utilities

### 4. **Component Interactions**
- Visual ASCII diagram showing data flow between components
- Clear hierarchy from entry point through generation to storage

### 5. **Data Flow**
Detailed 4-phase pipeline:
- Phase 1: Repository Discovery
- Phase 2: High-Level Documentation  
- Phase 3: Detailed Documentation
- Phase 4: Persistence

### Additional Sections:
- **System Boundaries** - External dependencies and internal boundaries
- **Design Patterns** - Strategy, Template Method, Facade, Repository patterns
- **Future Considerations** - Planned CI/CD integration, scalability notes
- **Configuration Reference** - Complete environment variable documentation
- **Developer Guidelines** - How to extend the system

The document is technical yet accessible, providing both high-level understanding and practical implementation details for developers working with the codebase.
