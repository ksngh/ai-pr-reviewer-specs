# Changelog

All notable changes to the AI PR Reviewer specifications will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial specification documents
- Multi-repository architecture design
- API contract definitions
- Data model specifications
- UI generation specifications

## [1.0.0] - 2024-01-01

### Added
- Master context document defining system principles and boundaries
- Comprehensive requirements document with 13 requirements and 65 acceptance criteria
- System design document with multi-repository architecture
- Implementation tasks with 24 main tasks across 6 phases
- API contract specification with REST endpoints and WebSocket events
- Data models for Python backend and TypeScript frontend
- Multi-repository management guide with Git submodule strategy
- UI generation specification for automated component creation

### Features
- **Multi-Repository Architecture**: Separate backend, frontend, and shared specs repositories
- **Convention-Based Reviews**: AI-powered code review based on documented team conventions
- **Vector Similarity Matching**: Semantic matching between code changes and convention rules
- **Real-time Updates**: WebSocket-based real-time status updates
- **Hwahae Style Reviews**: Korean language reviews with collaborative tone
- **Open Source Stack**: Built entirely on open-source models and tools

### Components
- **Backend (Python)**: GitHub integration, convention processing, LLM review engine
- **Frontend (React/TypeScript)**: Web interface, visualization, system administration
- **Shared Specs**: Common requirements, design, and API contracts

### API Endpoints
- Review Management: `/api/v1/reviews/*`
- Convention Management: `/api/v1/repositories/*/conventions/*`
- System Management: `/api/v1/system/*`

### Data Models
- PRDiff, FileChange, DiffChunk
- ConventionRule, EmbeddedConvention, ConventionMatch
- ReviewComment, ReviewResult, GitHubComment
- SystemHealth, SystemMetrics, ComponentHealth

### Testing Strategy
- Property-based testing with 17 consolidated properties
- Unit testing for all components
- Integration testing across repositories
- End-to-end testing with Playwright/Cypress

### Deployment
- Docker containerization for all components
- Independent repository deployment
- CI/CD pipelines with compatibility validation
- Multi-container orchestration with Docker Compose