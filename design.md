# Design Document

## Overview

AI PR Reviewer는 GitHub Pull Request의 코드 변경사항을 Git Wiki에 정의된 컨벤션 규칙과 비교하여 자동으로 구조화된 코드 리뷰를 생성하는 시스템입니다. 시스템은 5개의 주요 레이어로 구성되며, 각 레이어는 명확한 책임 분리를 통해 확장성과 유지보수성을 보장합니다.

## Architecture

### Multi-Repository System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AI PR Reviewer System                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────┐    ┌─────────────────────────────────────┐ │
│  │      Frontend Repository     │    │        Backend Repository           │ │
│  │   (ai-pr-reviewer-frontend) │    │    (ai-pr-reviewer-backend)        │ │
│  │                             │    │                                     │ │
│  │  ┌─────────────────────────┐ │    │  ┌─────────────────────────────────┐ │ │
│  │  │   Web Interface Layer   │ │    │  │   GitHub Integration Layer     │ │ │
│  │  │  - Configuration UI     │ │    │  │  - API Authentication         │ │ │
│  │  │  - Review Visualization │ │    │  │  - PR Diff Collection         │ │ │
│  │  │  - System Monitoring    │ │    │  │  - Wiki Content Sync          │ │ │
│  │  └─────────────────────────┘ │    │  └─────────────────────────────────┘ │ │
│  │                             │    │                                     │ │
│  │  ┌─────────────────────────┐ │    │  ┌─────────────────────────────────┐ │ │
│  │  │   User Experience       │ │    │  │   Convention Processing Layer  │ │ │
│  │  │  - Review Dashboard     │ │    │  │  - Rule Extraction             │ │ │
│  │  │  - Convention Browser   │ │    │  │  - Embedding Generation        │ │ │
│  │  │  - Analytics Display    │ │    │  │  - Vector Storage Management   │ │ │
│  │  └─────────────────────────┘ │    │  └─────────────────────────────────┘ │ │
│  │                             │    │                                     │ │
│  │  ┌─────────────────────────┐ │    │  ┌─────────────────────────────────┐ │ │
│  │  │   API Integration       │ │◄──►│  │   Review Context Builder       │ │ │
│  │  │  - Backend API Client   │ │    │  │  - Diff Analysis               │ │ │
│  │  │  - Real-time Updates    │ │    │  │  - Convention Matching         │ │ │
│  │  │  - Error Handling       │ │    │  │  - Context Optimization        │ │ │
│  │  └─────────────────────────┘ │    │  └─────────────────────────────────┘ │ │
│  └─────────────────────────────┘    │                                     │ │
│                                     │  ┌─────────────────────────────────┐ │ │
│                                     │  │   LLM Review Engine             │ │ │
│                                     │  │  - Prompt Generation            │ │ │
│                                     │  │  - Review Generation            │ │ │
│                                     │  │  - Quality Control              │ │ │
│                                     │  └─────────────────────────────────┘ │ │
│                                     │                                     │ │
│                                     │  ┌─────────────────────────────────┐ │ │
│                                     │  │   Review Formatter              │ │ │
│                                     │  │  - Hwahae Style Formatting     │ │ │
│                                     │  │  - GitHub Comment Structure    │ │ │
│                                     │  │  - API Response Generation     │ │ │
│                                     │  └─────────────────────────────────┘ │ │
│                                     └─────────────────────────────────────┘ │
│                                                                             │
├─────────────────────────────────────────────────────────────────────────────┤
│                              Shared Components                              │
│  ┌─────────────────────────────────────────────────────────────────────────┐ │
│  │                    Specifications Repository                            │ │
│  │                  (ai-pr-reviewer-specs - Git Submodule)                │ │
│  │                                                                         │ │
│  │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────────┐  │ │
│  │  │ Master Context  │ │ Requirements    │ │ API Contract            │  │ │
│  │  │ - System Purpose│ │ - User Stories  │ │ - Interface Definitions │  │ │
│  │  │ - Core Principles│ │ - Acceptance   │ │ - Data Models           │  │ │
│  │  │ - Boundaries    │ │   Criteria      │ │ - Error Responses       │  │ │
│  │  └─────────────────┘ └─────────────────┘ └─────────────────────────┘  │ │
│  └─────────────────────────────────────────────────────────────────────────┘ │
├─────────────────────────────────────────────────────────────────────────────┤
│                            External Dependencies                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │ GitHub API  │  │ Qdrant      │  │ Hugging     │  │ Web Browser         │ │
│  │             │  │ Vector DB   │  │ Face Models │  │ (Frontend Runtime)  │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Repository Interaction Flow

```
┌─────────────────┐    HTTP/REST API    ┌─────────────────┐
│    Frontend     │◄──────────────────►│     Backend     │
│   Repository    │                    │   Repository    │
└─────────────────┘                    └─────────────────┘
         │                                       │
         │ Git Submodule                        │ Git Submodule
         ▼                                       ▼
┌─────────────────────────────────────────────────────────┐
│              Shared Specifications                      │
│            (ai-pr-reviewer-specs)                      │
│  - Master Context    - Requirements    - API Contract  │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

- **Language**: Python 3.9+
- **Vector Database**: Qdrant
- **Embedding Model**: `sentence-transformers/all-MiniLM-L6-v2`
- **LLM Model**: `microsoft/DialoGPT-medium`
- **HTTP Client**: `requests` for GitHub API
- **Vector Operations**: `qdrant-client`
- **ML Framework**: `transformers`, `sentence-transformers`
## Components and Interfaces

### Backend Components (ai-pr-reviewer-backend)

#### 1. GitHub Integration Layer

**Responsibilities:**
- GitHub API 인증 및 연결 관리
- PR diff 데이터 수집 및 구조화
- Wiki 문서 수집 및 변경 추적
- API 레이트 리밋 처리

**Key Classes:**
```python
class GitHubClient:
    def authenticate(self, token: str) -> bool
    def get_pr_diff(self, repo: str, pr_number: int) -> PRDiff
    def get_wiki_pages(self, repo: str) -> List[WikiPage]
    def check_wiki_updates(self, repo: str, last_check: datetime) -> List[WikiPage]

class PRDiffParser:
    def parse_diff(self, raw_diff: str) -> PRDiff
    def extract_file_changes(self, diff_content: str) -> List[FileChange]
```

### 2. Convention Processing Layer

**Responsibilities:**
- Wiki 문서를 개별 컨벤션 규칙으로 분해
- 컨벤션 규칙 임베딩 생성
- Qdrant에 벡터 저장 및 관리
- 컨벤션 버전 관리

**Key Classes:**
```python
class ConventionExtractor:
    def extract_rules(self, wiki_content: str) -> List[ConventionRule]
    def parse_rule_structure(self, text: str) -> ConventionRule

class EmbeddingGenerator:
    def __init__(self, model_name: str = "sentence-transformers/all-MiniLM-L6-v2")
    def generate_embedding(self, text: str) -> List[float]
    def batch_generate(self, texts: List[str]) -> List[List[float]]

class VectorStore:
    def store_convention(self, rule: ConventionRule, embedding: List[float]) -> str
    def update_convention(self, rule_id: str, rule: ConventionRule) -> bool
    def search_similar(self, query_embedding: List[float], top_k: int = 5) -> List[ConventionMatch]
```

### 3. Review Context Builder

**Responsibilities:**
- PR diff를 리뷰 가능한 단위로 분해
- 코드 변경사항과 관련된 컨벤션 규칙 검색
- LLM 컨텍스트 크기 제어
- 리뷰 우선순위 결정

**Key Classes:**
```python
class DiffAnalyzer:
    def chunk_diff(self, pr_diff: PRDiff, max_chunk_size: int = 1000) -> List[DiffChunk]
    def identify_change_types(self, chunk: DiffChunk) -> List[ChangeType]

class ConventionMatcher:
    def find_relevant_conventions(self, diff_chunk: DiffChunk) -> List[ConventionMatch]
    def rank_conventions(self, matches: List[ConventionMatch]) -> List[ConventionMatch]

class ContextBuilder:
    def build_review_context(self, chunk: DiffChunk, conventions: List[ConventionMatch]) -> ReviewContext
    def optimize_context_size(self, context: ReviewContext, max_tokens: int) -> ReviewContext
```

### 4. LLM Review Engine

**Responsibilities:**
- 컨벤션 기반 프롬프트 생성
- LLM을 통한 코드 리뷰 생성
- Hallucination 방지 및 품질 제어
- 리뷰 일관성 보장

**Key Classes:**
```python
class PromptBuilder:
    def build_review_prompt(self, context: ReviewContext) -> str
    def format_conventions(self, conventions: List[ConventionMatch]) -> str
    def create_hwahae_style_template(self) -> str

class ReviewGenerator:
    def __init__(self, model_name: str = "microsoft/DialoGPT-medium")
    def generate_review(self, prompt: str) -> str
    def validate_review_quality(self, review: str, conventions: List[ConventionMatch]) -> bool

class QualityController:
    def check_convention_grounding(self, review: str, conventions: List[ConventionMatch]) -> bool
    def filter_hallucinations(self, review: str) -> str
```

### 5. Review Formatter

**Responsibilities:**
- 화해 스타일 코드 리뷰 포맷 적용
- GitHub PR 코멘트 형식으로 구조화
- Markdown 포맷팅
- 파일별, 라인별 코멘트 조직화

**Key Classes:**
```python
class HwahaeStyleFormatter:
    def format_review_comment(self, review: str, context: ReviewContext) -> ReviewComment
    def apply_hwahae_tone(self, content: str) -> str
    def structure_feedback(self, violations: List[str], suggestions: List[str]) -> str

class GitHubCommentFormatter:
    def format_for_github(self, comments: List[ReviewComment]) -> List[GitHubComment]
    def group_by_file(self, comments: List[ReviewComment]) -> Dict[str, List[ReviewComment]]
    def generate_markdown(self, comment: ReviewComment) -> str
```