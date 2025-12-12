# Data Models Specification

## Core Data Models

### PRDiff Models

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional

@dataclass
class DiffChunk:
    old_start: int
    old_lines: int
    new_start: int
    new_lines: int
    content: str
    context_lines: List[str]

@dataclass
class FileChange:
    file_path: str
    change_type: str  # 'added', 'modified', 'deleted'
    additions: int
    deletions: int
    chunks: List[DiffChunk]

@dataclass
class PRDiff:
    repository: str
    pr_number: int
    files_changed: List[FileChange]
    total_additions: int
    total_deletions: int
    created_at: datetime
```

### Convention Models

```python
@dataclass
class ConventionRule:
    id: str
    title: str
    description: str
    rule_type: str  # 'mandatory', 'recommended', 'prohibited'
    examples: List[str]
    counter_examples: List[str]
    category: str  # 'naming', 'structure', 'documentation', etc.
    source_wiki_page: str
    created_at: datetime
    updated_at: datetime
    version: int

@dataclass
class EmbeddedConvention:
    rule_id: str
    embedding: List[float]
    embedding_model: str
    created_at: datetime

@dataclass
class ConventionMatch:
    rule: ConventionRule
    similarity_score: float
    relevance_context: str
```

### Review Models

```python
@dataclass
class ReviewComment:
    file_path: str
    line_start: int
    line_end: int
    comment_type: str  # 'violation', 'suggestion', 'question'
    severity: str  # 'high', 'medium', 'low'
    title: str
    description: str
    code_snippet: str
    suggestion: Optional[str]
    convention_reference: ConventionRule
    created_at: datetime

@dataclass
class GitHubComment:
    path: str
    line: int
    body: str
    side: str  # 'RIGHT' for new code, 'LEFT' for old code

@dataclass
class ReviewResult:
    review_id: str
    repository: str
    pr_number: int
    total_comments: int
    comments_by_file: dict  # Dict[str, List[ReviewComment]]
    processing_time: float
    conventions_used: List[str]
    created_at: datetime
    status: str
```

### System Models

```python
@dataclass
class SystemHealth:
    status: str  # 'healthy', 'degraded', 'unhealthy'
    components: dict  # Dict[str, ComponentHealth]
    uptime: int
    version: str
    last_check: datetime

@dataclass
class ComponentHealth:
    status: str
    response_time: Optional[float]
    last_check: datetime
    details: Optional[str]

@dataclass
class SystemMetrics:
    reviews_processed: int
    average_processing_time: float
    conventions_stored: int
    api_requests_per_hour: int
    error_rate: float
    uptime_percentage: float
    timestamp: datetime
```

## TypeScript Interfaces (Frontend)

### Core Interfaces

```typescript
// PR Diff Interfaces
interface DiffChunk {
  oldStart: number
  oldLines: number
  newStart: number
  newLines: number
  content: string
  contextLines: string[]
}

interface FileChange {
  filePath: string
  changeType: 'added' | 'modified' | 'deleted'
  additions: number
  deletions: number
  chunks: DiffChunk[]
}

interface PRDiff {
  repository: string
  prNumber: number
  filesChanged: FileChange[]
  totalAdditions: number
  totalDeletions: number
  createdAt: string
}

// Convention Interfaces
interface ConventionRule {
  id: string
  title: string
  description: string
  ruleType: 'mandatory' | 'recommended' | 'prohibited'
  examples: string[]
  counterExamples: string[]
  category: string
  sourceWikiPage: string
  createdAt: string
  updatedAt: string
  version: number
}

interface ConventionMatch {
  rule: ConventionRule
  similarityScore: number
  relevanceContext: string
}

// Review Interfaces
interface ReviewComment {
  filePath: string
  lineStart: number
  lineEnd: number
  commentType: 'violation' | 'suggestion' | 'question'
  severity: 'high' | 'medium' | 'low'
  title: string
  description: string
  codeSnippet: string
  suggestion?: string
  conventionReference: ConventionRule
  createdAt: string
}

interface ReviewResult {
  reviewId: string
  repository: string
  prNumber: number
  totalComments: number
  commentsByFile: Record<string, ReviewComment[]>
  processingTime: number
  conventionsUsed: string[]
  createdAt: string
  status: string
}

// System Interfaces
interface ComponentHealth {
  status: 'healthy' | 'degraded' | 'unhealthy'
  responseTime?: number
  lastCheck: string
  details?: string
}

interface SystemHealth {
  status: 'healthy' | 'degraded' | 'unhealthy'
  components: Record<string, ComponentHealth>
  uptime: number
  version: string
  lastCheck: string
}

interface SystemMetrics {
  reviewsProcessed: number
  averageProcessingTime: number
  conventionsStored: number
  apiRequestsPerHour: number
  errorRate: number
  uptimePercentage: number
  timestamp: string
}
```

## Validation Schemas

### Pydantic Models (Backend)

```python
from pydantic import BaseModel, validator
from typing import List, Optional
from datetime import datetime

class PRDiffRequest(BaseModel):
    repository: str
    pr_number: int
    github_token: str
    
    @validator('repository')
    def validate_repository(cls, v):
        if '/' not in v:
            raise ValueError('Repository must be in format "owner/repo"')
        return v

class ReviewRequest(BaseModel):
    repository: str
    pr_number: int
    github_token: str
    options: Optional[dict] = None
    
    @validator('pr_number')
    def validate_pr_number(cls, v):
        if v <= 0:
            raise ValueError('PR number must be positive')
        return v

class ConventionRuleCreate(BaseModel):
    title: str
    description: str
    rule_type: str
    examples: List[str]
    counter_examples: List[str] = []
    category: str
    source_wiki_page: str
    
    @validator('rule_type')
    def validate_rule_type(cls, v):
        if v not in ['mandatory', 'recommended', 'prohibited']:
            raise ValueError('Invalid rule type')
        return v
```

### Zod Schemas (Frontend)

```typescript
import { z } from 'zod'

// PR Diff Schemas
const DiffChunkSchema = z.object({
  oldStart: z.number(),
  oldLines: z.number(),
  newStart: z.number(),
  newLines: z.number(),
  content: z.string(),
  contextLines: z.array(z.string())
})

const FileChangeSchema = z.object({
  filePath: z.string(),
  changeType: z.enum(['added', 'modified', 'deleted']),
  additions: z.number().min(0),
  deletions: z.number().min(0),
  chunks: z.array(DiffChunkSchema)
})

const PRDiffSchema = z.object({
  repository: z.string().regex(/^[\w\-\.]+\/[\w\-\.]+$/),
  prNumber: z.number().positive(),
  filesChanged: z.array(FileChangeSchema),
  totalAdditions: z.number().min(0),
  totalDeletions: z.number().min(0),
  createdAt: z.string().datetime()
})

// Convention Schemas
const ConventionRuleSchema = z.object({
  id: z.string(),
  title: z.string().min(1),
  description: z.string().min(1),
  ruleType: z.enum(['mandatory', 'recommended', 'prohibited']),
  examples: z.array(z.string()),
  counterExamples: z.array(z.string()),
  category: z.string(),
  sourceWikiPage: z.string(),
  createdAt: z.string().datetime(),
  updatedAt: z.string().datetime(),
  version: z.number().positive()
})

// Review Schemas
const ReviewCommentSchema = z.object({
  filePath: z.string(),
  lineStart: z.number().positive(),
  lineEnd: z.number().positive(),
  commentType: z.enum(['violation', 'suggestion', 'question']),
  severity: z.enum(['high', 'medium', 'low']),
  title: z.string().min(1),
  description: z.string().min(1),
  codeSnippet: z.string(),
  suggestion: z.string().optional(),
  conventionReference: ConventionRuleSchema,
  createdAt: z.string().datetime()
})

const ReviewResultSchema = z.object({
  reviewId: z.string(),
  repository: z.string(),
  prNumber: z.number().positive(),
  totalComments: z.number().min(0),
  commentsByFile: z.record(z.array(ReviewCommentSchema)),
  processingTime: z.number().min(0),
  conventionsUsed: z.array(z.string()),
  createdAt: z.string().datetime(),
  status: z.string()
})
```

## Database Schemas

### SQLAlchemy Models (Backend)

```python
from sqlalchemy import Column, Integer, String, Text, DateTime, Float, ForeignKey, JSON
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship

Base = declarative_base()

class ConventionRule(Base):
    __tablename__ = 'convention_rules'
    
    id = Column(String, primary_key=True)
    title = Column(String, nullable=False)
    description = Column(Text, nullable=False)
    rule_type = Column(String, nullable=False)
    examples = Column(JSON)
    counter_examples = Column(JSON)
    category = Column(String, nullable=False)
    source_wiki_page = Column(String, nullable=False)
    created_at = Column(DateTime, nullable=False)
    updated_at = Column(DateTime, nullable=False)
    version = Column(Integer, nullable=False)

class ReviewResult(Base):
    __tablename__ = 'review_results'
    
    review_id = Column(String, primary_key=True)
    repository = Column(String, nullable=False)
    pr_number = Column(Integer, nullable=False)
    total_comments = Column(Integer, nullable=False)
    processing_time = Column(Float, nullable=False)
    conventions_used = Column(JSON)
    created_at = Column(DateTime, nullable=False)
    status = Column(String, nullable=False)
    
    comments = relationship("ReviewComment", back_populates="review")

class ReviewComment(Base):
    __tablename__ = 'review_comments'
    
    id = Column(String, primary_key=True)
    review_id = Column(String, ForeignKey('review_results.review_id'))
    file_path = Column(String, nullable=False)
    line_start = Column(Integer, nullable=False)
    line_end = Column(Integer, nullable=False)
    comment_type = Column(String, nullable=False)
    severity = Column(String, nullable=False)
    title = Column(String, nullable=False)
    description = Column(Text, nullable=False)
    code_snippet = Column(Text, nullable=False)
    suggestion = Column(Text)
    convention_rule_id = Column(String, ForeignKey('convention_rules.id'))
    created_at = Column(DateTime, nullable=False)
    
    review = relationship("ReviewResult", back_populates="comments")
    convention_rule = relationship("ConventionRule")
```