# CLAUDE.md - AI Context Document
## ArtInt - AI Writing Assistant Project

**Purpose**: This document preserves all context needed to resume development of ArtInt if the conversation is interrupted.
**IMPORTANT**:
- Always use conda env 'artint'
- Always use uv for pip insall
- Always update project_status.md with details related to errors / mistakes so that you do not make those slip ups again. Refer to this section along with your knowledge base, mcp tools and web search whenever you are not able to solve any problme
- Never take shortcuts and bypass issues by creating workarounds. Goal is to write bug free coherent code not tape broken code pieces together
---

## Project Overview

ArtInt is an enterprise-grade AI writing assistant designed specifically for professional content creators, journalists, and newsletter writers. The project was initiated by Rafat Siddiqui, who identified a critical gap in the market: existing AI writing tools either generate generic content or provide basic autocomplete, but none offer context-aware, style-preserving completions that maintain the author's unique voice.

### Origin Story
- **User**: Rafat Siddiqui, newsletter writer who publishes on Substack
- **Problem**: Current AI tools don't preserve writing style or understand document context
- **Article**: Recently wrote "David vs Goliath: Are Small Language Models Truly the Future of Agentic AI?"
- **Need**: Granular control (word/sentence/paragraph completion) while maintaining voice

### Key Requirements from User
1. **Must Have Glass Interface** - Modern, elegant UI
2. **SaaS-Ready** - Deployable on Vercel, scalable for enterprise
3. **Multi-Provider AI** - Anthropic, OpenAI, Gemini, OpenRouter, local models (MLX, Ollama, vLLM)
4. **Publishing Integration** - Direct publish to Substack, Medium, etc.
5. **Enterprise-Grade** - Target customers include NY Times, Wall Street Journal
6. **Version Control** - Save progress to GitHub after each feature
7. **Live Roadmap** - Public webpage showing implementation progress
8. **Documentation Chat** - In-app assistant for exploring ideas
9. **MCP & Tools** - Web search, file access, advanced capabilities
10. **Modular Code** - No file exceeds 500 lines

---

## Current Project Status

### Completed Tasks ✅
1. **PRD.md** - Comprehensive product requirements document
   - Defined user personas, features, business model
   - MVP → Beta → V1.0 roadmap
   - Enterprise security requirements
   
2. **TDD.md** - Technical design document
   - System architecture with Next.js 14
   - Database schema (PostgreSQL via Supabase)
   - API design and security architecture
   - Performance optimization strategies

3. **Project Structure Planning**
   - Next.js with TypeScript
   - Modular architecture
   - Glass morphism UI design
   - Multi-tenant SaaS architecture

### Pending Tasks 📋
1. Set up Next.js project with initial structure
2. Implement authentication and user management
3. Build glass UI editor interface
4. Implement context management system
5. Create AI completion engine with multiple providers
6. Add style learning capabilities
7. Build publishing integrations
8. Implement security and compliance features

---

## Key Technical Decisions

### Architecture Choices
- **Foundation**: Weaviate Verba (7.3k stars, actively maintained) for:
  - Production-ready RAG infrastructure
  - Modern TypeScript/React frontend
  - Weaviate vector database integration
  - Extensible plugin architecture
  
- **Editor**: Custom editor built on Verba's foundation for:
  - Writing assistant specific features
  - Glass morphism UI design
  - Real-time AI completions
  
- **Database**: Weaviate (via Verba) for:
  - Vector embeddings and similarity search
  - Document storage and retrieval
  - RAG pipeline optimization

- **AI Strategy**: Multi-provider with fallbacks
  - Primary: Anthropic Claude 3.5
  - Fallback: OpenAI GPT-4
  - Cost optimization: OpenRouter
  - Privacy: Local models (Ollama, MLX)

### Design Principles
1. **Context-First**: Always prioritize document-wide understanding
2. **Style Preservation**: Learn and maintain author's voice
3. **Granular Control**: User decides completion level
4. **Enterprise Security**: SOC2 compliance from day one
5. **Performance**: <100ms latency for completions

---

## Implementation Guidelines

### Code Structure
```
verba/                     # Verba foundation
├── frontend/              # React TypeScript frontend
├── goldenverba/           # Python backend
├── custom/                # ArtInt-specific customizations
│   ├── editor/            # Writing assistant editor
│   ├── glass-ui/          # Glass morphism components
│   └── writing-features/  # Style learning, publishing
└── docs/                  # Documentation
```

### Component Guidelines
- Maximum 500 lines per file
- Separate logic from presentation
- Use composition over inheritance
- Implement proper error boundaries

### Git Workflow
- Feature branches: `feature/description`
- Commit after each working feature
- Push to GitHub before major changes
- Use conventional commits

### Testing Requirements
- Unit tests for all services
- Integration tests for API endpoints
- E2E tests for critical user flows
- Security testing before deployment

---

## Context Management Design

The core innovation of ArtInt is its context management system:

### Context Layers
1. **Immediate** (100 tokens) - Current sentence
2. **Local** (1000 tokens) - Current paragraph
3. **Section** (2000 tokens) - Current section
4. **Document** (4000 tokens) - Document outline
5. **Historical** (1000 tokens) - Previous articles
6. **External** (1000 tokens) - Research sources

### Style Learning
- Extract patterns from user's previous writing
- Learn vocabulary preferences
- Identify metaphor and analogy patterns
- Maintain consistent tone

---

## Critical Implementation Notes

### Security Considerations
- All documents encrypted at rest
- API keys stored in encrypted vault
- Rate limiting on all endpoints
- CORS properly configured
- Input sanitization for all user content

### Performance Optimizations
- Debounce AI calls (300ms)
- Cache completions in Redis
- Stream responses for better UX
- Lazy load heavy components
- Use CDN for static assets

### AI Provider Integration
```typescript
// Unified interface for all providers
interface AIProvider {
  complete(prompt: string, context: Context): AsyncGenerator<string>
  embed(text: string): Promise<number[]>
}
```

---

## Next Steps for Development

### Immediate Priority
1. **Fork and Customize Verba Foundation**
   ```bash
   git clone https://github.com/weaviate/Verba.git
   cd Verba
   # Customize for ArtInt requirements
   ```

2. **Set Up Development Environment**
   - Install Verba dependencies
   - Configure environment variables
   - Set up local Weaviate instance

3. **Customize for ArtInt**
   - Modify frontend for writing assistant use case
   - Add editor-specific features
   - Implement glass morphism UI design

### Glass UI Implementation
- Use Tailwind CSS with custom glass morphism utilities
- Backdrop blur effects
- Smooth animations with Framer Motion
- Dark mode by default

---

## Important Context from User

### Writing Style Preferences
- Technical but accessible
- Uses metaphors effectively (e.g., "Swiss knife problem")
- Data-driven arguments
- Integrates expert quotes naturally
- Maintains narrative flow

### Target Market
- Professional newsletter writers
- Enterprise journalists
- Content marketing teams
- Publications like NY Times, WSJ

### Business Goals
- 10,000+ active users in 12 months
- $2M ARR by end of Year 1
- 5+ major publication partnerships

---

## Development Environment

### Required Tools
- Node.js 20 LTS
- PostgreSQL 15+
- Redis for caching
- Git for version control

### Environment Variables
```env
# Database
DATABASE_URL=
REDIS_URL=

# AI Providers
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
GEMINI_API_KEY=
OPENROUTER_API_KEY=

# Auth
JWT_SECRET=
NEXTAUTH_URL=
NEXTAUTH_SECRET=

# Storage
S3_BUCKET=
S3_ACCESS_KEY=
S3_SECRET_KEY=

# Monitoring
SENTRY_DSN=
AXIOM_TOKEN=
```

---

## Communication Style

When resuming this project:
1. Be concise and direct
2. Focus on implementation
3. Show code examples
4. Test thoroughly
5. Commit working features
6. Update roadmap page

Remember: This is an enterprise product for professional writers, not a hobby project. Quality, security, and performance are non-negotiable.

---

**Last Updated**: August 21, 2025
**Current Phase**: Project initialization
**Next Action**: Set up Next.js project structure