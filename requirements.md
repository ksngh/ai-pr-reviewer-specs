# Requirements Document

## Introduction

GitHub Pull Request Diff와 Git Wiki에 정의된 코드 컨벤션을 기반으로 AI가 자동으로 PR 코드 리뷰를 수행하는 애플리케이션입니다. 이 시스템은 GitHub API를 통해 PR diff를 수집하고, Wiki의 코드 컨벤션을 규칙 단위로 분해하여 Vector DB에 저장한 후, LLM을 활용해 컨벤션 기반의 구조화된 코드 리뷰를 생성합니다.

## Glossary

- **AI_PR_Reviewer**: GitHub PR 자동 코드 리뷰를 수행하는 전체 시스템
- **GitHub_Integration_Layer**: GitHub API를 통해 PR diff와 Wiki 문서를 수집하는 컴포넌트
- **Convention_Processing_Layer**: Wiki 문서를 규칙 단위로 분해하고 임베딩을 생성하는 컴포넌트
- **Review_Context_Builder**: PR diff를 리뷰 가능한 단위로 분해하고 관련 컨벤션을 선정하는 컴포넌트
- **LLM_Review_Engine**: 컨벤션을 기반으로 코드 리뷰를 생성하는 LLM 컴포넌트
- **Review_Formatter**: 화해 스타일의 코드 리뷰 포맷으로 결과를 구조화하는 컴포넌트
- **Qdrant**: Vector 데이터베이스로 컨벤션 임베딩을 저장하는 시스템
- **PRDiff**: Pull Request의 파일별, 라인별 변경 내용을 구조화한 데이터 모델
- **ConventionRule**: Wiki에서 추출한 개별 코드 컨벤션 규칙
- **ReviewComment**: 생성된 코드 리뷰 코멘트 데이터 모델

## Requirements

### System-Wide Requirements (All Components)

### Requirement 0

**User Story:** As a system architect, I want clear separation between backend processing, frontend interface, and shared specifications, so that each component can be developed and deployed independently while maintaining system coherence.

#### Acceptance Criteria

1. WHEN backend processes are updated, THE AI_PR_Reviewer SHALL maintain API contract compatibility with frontend components
2. WHEN frontend interfaces change, THE AI_PR_Reviewer SHALL preserve backend service integration without modification
3. WHEN shared specifications are updated, THE AI_PR_Reviewer SHALL propagate changes to all relevant repositories
4. WHEN cross-repository integration occurs, THE AI_PR_Reviewer SHALL validate component compatibility through automated testing
5. WHEN deploying components independently, THE AI_PR_Reviewer SHALL maintain system functionality across all deployment scenarios

## Backend Requirements

### Requirement 1

**User Story:** As a developer, I want to input a GitHub repository and PR number, so that the system can automatically collect PR diff data for review analysis.

#### Acceptance Criteria

1. WHEN a user provides a GitHub repository URL and PR number, THE AI_PR_Reviewer SHALL retrieve the complete PR diff through GitHub API
2. WHEN retrieving PR diff data, THE AI_PR_Reviewer SHALL structure the diff into file-level and line-level changes
3. WHEN GitHub API authentication is required, THE AI_PR_Reviewer SHALL use GitHub token-based authentication
4. WHEN API rate limits are encountered, THE AI_PR_Reviewer SHALL handle rate limiting gracefully with appropriate retry mechanisms
5. WHEN PR diff contains binary files, THE AI_PR_Reviewer SHALL exclude binary files from review processing

### Requirement 2

**User Story:** As a team lead, I want the system to track code conventions from GitHub Wiki, so that reviews are based on our team's documented standards.

#### Acceptance Criteria

1. WHEN accessing GitHub Wiki pages, THE AI_PR_Reviewer SHALL collect all convention-related documentation
2. WHEN Wiki content is updated, THE AI_PR_Reviewer SHALL detect changes and update the convention database
3. WHEN processing Wiki documents, THE AI_PR_Reviewer SHALL decompose text into individual convention rules
4. WHEN storing convention rules, THE AI_PR_Reviewer SHALL generate embeddings using sentence-transformers/all-MiniLM-L6-v2 model
5. WHEN convention rules are stored, THE AI_PR_Reviewer SHALL maintain version history for rule changes
6. WHEN parsing Wiki content, THE AI_PR_Reviewer SHALL create a pretty printer for convention rules to enable round-trip validation

### Requirement 3

**User Story:** As a developer, I want the system to generate structured code reviews based on documented conventions, so that feedback is consistent and actionable.

#### Acceptance Criteria

1. WHEN analyzing PR diff, THE AI_PR_Reviewer SHALL match code changes against relevant convention rules using vector similarity
2. WHEN generating reviews, THE AI_PR_Reviewer SHALL provide specific violation details, rationale, and improvement suggestions
3. WHEN creating review comments, THE AI_PR_Reviewer SHALL reference the specific convention rule that was violated
4. WHEN no convention violations are found, THE AI_PR_Reviewer SHALL not generate unnecessary comments
5. WHEN multiple violations exist in the same code section, THE AI_PR_Reviewer SHALL consolidate them into a single coherent comment

### Requirement 4

**User Story:** As a developer, I want review results formatted for GitHub PR comments, so that I can easily integrate the feedback into my workflow.

#### Acceptance Criteria

1. WHEN generating review output, THE AI_PR_Reviewer SHALL format comments in GitHub-compatible Markdown
2. WHEN structuring review comments, THE AI_PR_Reviewer SHALL organize feedback by file and line range
3. WHEN creating review tone, THE AI_PR_Reviewer SHALL match Hwahae's collaborative code review culture
4. WHEN outputting results, THE AI_PR_Reviewer SHALL include file path, line numbers, and specific code snippets
5. WHEN formatting suggestions, THE AI_PR_Reviewer SHALL provide before/after code examples where applicable

### Requirement 5

**User Story:** As a system administrator, I want the system to use open-source models and minimize external dependencies, so that we maintain control over our review process.

#### Acceptance Criteria

1. WHEN selecting embedding models, THE AI_PR_Reviewer SHALL use sentence-transformers/all-MiniLM-L6-v2 as the production-stable open-source model
2. WHEN selecting LLM models, THE AI_PR_Reviewer SHALL use microsoft/DialoGPT-medium without fine-tuning requirements
3. WHEN processing data, THE AI_PR_Reviewer SHALL store all embeddings locally in Qdrant vector database
4. WHEN making external API calls, THE AI_PR_Reviewer SHALL limit dependencies to GitHub API only
5. WHEN running inference, THE AI_PR_Reviewer SHALL use frozen models without requiring model updates

### Requirement 6

**User Story:** As a developer, I want the system to focus only on convention-based feedback, so that reviews remain objective and grounded in documented standards.

#### Acceptance Criteria

1. WHEN generating review comments, THE AI_PR_Reviewer SHALL base all feedback on documented convention rules only
2. WHEN analyzing code, THE AI_PR_Reviewer SHALL not make subjective style judgments without convention backing
3. WHEN encountering security or build issues, THE AI_PR_Reviewer SHALL not provide decisive judgments on system-critical matters
4. WHEN convention rules are ambiguous, THE AI_PR_Reviewer SHALL request clarification rather than making assumptions
5. WHEN no relevant conventions exist for a code change, THE AI_PR_Reviewer SHALL not generate speculative feedback

### Requirement 7

**User Story:** As a developer, I want the system to handle large PR diffs efficiently, so that review generation remains performant regardless of PR size.

#### Acceptance Criteria

1. WHEN processing large PR diffs, THE AI_PR_Reviewer SHALL chunk changes into manageable review units
2. WHEN context size exceeds LLM limits, THE AI_PR_Reviewer SHALL prioritize the most relevant convention matches
3. WHEN multiple files are changed, THE AI_PR_Reviewer SHALL process files independently to maintain performance
4. WHEN generating embeddings, THE AI_PR_Reviewer SHALL batch process convention rules for efficiency
5. WHEN querying vector database, THE AI_PR_Reviewer SHALL limit similarity search results to top-k most relevant matches

### Requirement 8

**User Story:** As a team lead, I want to maintain convention rule versioning, so that review consistency is preserved as our standards evolve.

#### Acceptance Criteria

1. WHEN convention rules are updated, THE AI_PR_Reviewer SHALL maintain historical versions of each rule
2. WHEN Wiki content changes, THE AI_PR_Reviewer SHALL track which rules were added, modified, or removed
3. WHEN generating reviews, THE AI_PR_Reviewer SHALL use the most current version of convention rules
4. WHEN rule conflicts arise, THE AI_PR_Reviewer SHALL prioritize more recently updated rules
5. WHEN storing rule metadata, THE AI_PR_Reviewer SHALL include creation date, last modified date, and change history

### Requirement 9

**User Story:** As a developer, I want the system to validate convention rule parsing accuracy, so that extracted rules maintain fidelity to the original Wiki content.

#### Acceptance Criteria

1. WHEN parsing convention rules from Wiki content, THE AI_PR_Reviewer SHALL validate parsing accuracy through round-trip testing
2. WHEN a convention rule is parsed and then formatted back to text, THE AI_PR_Reviewer SHALL preserve the semantic meaning of the original rule
3. WHEN convention rule serialization occurs, THE AI_PR_Reviewer SHALL ensure deserialization produces equivalent rule objects

## Frontend Requirements

### Requirement 10

**User Story:** As a team lead, I want a web interface to configure and monitor the AI PR review system, so that I can manage conventions and review system performance without technical expertise.

#### Acceptance Criteria

1. WHEN accessing the web interface, THE AI_PR_Reviewer SHALL display current convention rules organized by category and repository
2. WHEN viewing system status, THE AI_PR_Reviewer SHALL show recent review activity, processing statistics, and system health metrics
3. WHEN managing GitHub integration, THE AI_PR_Reviewer SHALL provide secure token configuration and repository selection interfaces
4. WHEN reviewing generated feedback, THE AI_PR_Reviewer SHALL display review comments with their source conventions and confidence scores
5. WHEN system errors occur, THE AI_PR_Reviewer SHALL present clear error messages and suggested resolution steps

### Requirement 11

**User Story:** As a developer, I want to visualize how my code changes match against team conventions, so that I can understand review feedback and improve my coding practices.

#### Acceptance Criteria

1. WHEN viewing PR analysis results, THE AI_PR_Reviewer SHALL highlight code sections with their matching convention rules
2. WHEN exploring convention matches, THE AI_PR_Reviewer SHALL show similarity scores and matching rationale
3. WHEN reviewing feedback history, THE AI_PR_Reviewer SHALL display trends in convention compliance over time
4. WHEN accessing convention documentation, THE AI_PR_Reviewer SHALL provide direct links to source Wiki pages
5. WHEN feedback is unclear, THE AI_PR_Reviewer SHALL offer detailed explanations and examples

### Requirement 12

**User Story:** As a system administrator, I want to monitor system performance and manage convention updates, so that the review system remains accurate and efficient.

#### Acceptance Criteria

1. WHEN convention rules are updated, THE AI_PR_Reviewer SHALL provide interfaces to review, approve, and deploy changes
2. WHEN system performance degrades, THE AI_PR_Reviewer SHALL display performance metrics and bottleneck identification
3. WHEN managing vector database, THE AI_PR_Reviewer SHALL provide tools for embedding quality assessment and reindexing
4. WHEN reviewing system logs, THE AI_PR_Reviewer SHALL offer filtering, search, and export capabilities
5. WHEN configuring system parameters, THE AI_PR_Reviewer SHALL validate settings and show impact predictions

## Integration Requirements

### Requirement 13

**User Story:** As a developer, I want seamless integration between frontend and backend components, so that the system operates as a unified platform despite distributed architecture.

#### Acceptance Criteria

1. WHEN frontend requests backend services, THE AI_PR_Reviewer SHALL maintain consistent API response formats and error handling
2. WHEN real-time updates occur, THE AI_PR_Reviewer SHALL synchronize frontend displays with backend processing status
3. WHEN authentication is required, THE AI_PR_Reviewer SHALL provide unified login across all system components
4. WHEN data flows between components, THE AI_PR_Reviewer SHALL maintain data integrity and validation consistency
5. WHEN system configuration changes, THE AI_PR_Reviewer SHALL propagate updates to all affected components automatically