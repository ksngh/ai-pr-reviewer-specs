# API Contract Specification

## Overview

이 문서는 AI PR Reviewer 시스템의 Backend와 Frontend 간 API 계약을 정의합니다.

## Base Configuration

```yaml
api_version: "v1"
base_url: "http://localhost:8000/api/v1"
content_type: "application/json"
authentication: "Bearer Token"
```

## Data Models

### Core Models

```typescript
interface PRDiff {
  repository: string
  pr_number: number
  files_changed: FileChange[]
  total_additions: number
  total_deletions: number
  created_at: string
}

interface FileChange {
  file_path: string
  change_type: 'added' | 'modified' | 'deleted'
  additions: number
  deletions: number
  chunks: DiffChunk[]
}

interface DiffChunk {
  old_start: number
  old_lines: number
  new_start: number
  new_lines: number
  content: string
  context_lines: string[]
}

interface ConventionRule {
  id: string
  title: string
  description: string
  rule_type: 'mandatory' | 'recommended' | 'prohibited'
  examples: string[]
  counter_examples: string[]
  category: string
  source_wiki_page: string
  created_at: string
  updated_at: string
  version: number
}

interface ReviewComment {
  file_path: string
  line_start: number
  line_end: number
  comment_type: 'violation' | 'suggestion' | 'question'
  severity: 'high' | 'medium' | 'low'
  title: string
  description: string
  code_snippet: string
  suggestion?: string
  convention_reference: ConventionRule
  created_at: string
}
```

## API Endpoints

### Review Management

#### POST /api/v1/reviews/generate
PR 리뷰 생성 요청

**Request:**
```typescript
interface ReviewRequest {
  repository: string
  pr_number: number
  github_token: string
  options?: {
    include_suggestions?: boolean
    severity_filter?: 'low' | 'medium' | 'high'
    max_comments?: number
  }
}
```

**Response:**
```typescript
interface ReviewResponse {
  review_id: string
  status: 'pending' | 'processing' | 'completed' | 'failed'
  estimated_completion?: string
}
```

#### GET /api/v1/reviews/{review_id}
리뷰 결과 조회

**Response:**
```typescript
interface ReviewResult {
  review_id: string
  status: string
  repository: string
  pr_number: number
  total_comments: number
  processing_time: number
  comments: ReviewComment[]
  conventions_used: string[]
  created_at: string
}
```

#### GET /api/v1/reviews/{review_id}/status
리뷰 처리 상태 조회

**Response:**
```typescript
interface ReviewStatus {
  review_id: string
  status: 'pending' | 'processing' | 'completed' | 'failed'
  progress: number
  current_step: string
  estimated_completion?: string
  error?: string
}
```

### Convention Management

#### GET /api/v1/repositories/{owner}/{repo}/conventions
레포지토리 컨벤션 조회

**Query Parameters:**
- `category?: string` - 카테고리 필터
- `version?: number` - 특정 버전 (기본값: 최신)

**Response:**
```typescript
interface ConventionResponse {
  repository: string
  total_rules: number
  categories: string[]
  conventions: ConventionRule[]
  last_sync: string
}
```

#### POST /api/v1/repositories/{owner}/{repo}/conventions/sync
컨벤션 동기화

**Request:**
```typescript
interface SyncRequest {
  github_token: string
  force_update?: boolean
}
```

**Response:**
```typescript
interface SyncResponse {
  sync_id: string
  status: 'processing' | 'completed' | 'failed'
  rules_found: number
  estimated_completion?: string
}
```

### System Management

#### GET /api/v1/system/health
시스템 상태 확인

**Response:**
```typescript
interface SystemHealth {
  status: 'healthy' | 'degraded' | 'unhealthy'
  components: {
    github_api: ComponentHealth
    vector_db: ComponentHealth
    llm_engine: ComponentHealth
  }
  uptime: number
  version: string
}

interface ComponentHealth {
  status: 'healthy' | 'degraded' | 'unhealthy'
  response_time?: number
  last_check: string
  details?: string
}
```

#### GET /api/v1/system/metrics
시스템 메트릭 조회

**Response:**
```typescript
interface SystemMetrics {
  reviews_processed: number
  average_processing_time: number
  conventions_stored: number
  api_requests_per_hour: number
  error_rate: number
  uptime_percentage: number
}
```

## Error Handling

### Standard Error Response

```typescript
interface APIError {
  error: {
    code: string
    message: string
    details?: any
    timestamp: string
  }
}
```

### Error Codes

- `INVALID_REQUEST` - 잘못된 요청 형식
- `AUTHENTICATION_FAILED` - 인증 실패
- `GITHUB_API_ERROR` - GitHub API 오류
- `PROCESSING_ERROR` - 처리 중 오류
- `RESOURCE_NOT_FOUND` - 리소스를 찾을 수 없음
- `RATE_LIMIT_EXCEEDED` - 요청 한도 초과
- `INTERNAL_SERVER_ERROR` - 내부 서버 오류

## Authentication

### GitHub Token Authentication

```http
Authorization: Bearer ghp_xxxxxxxxxxxxxxxxxxxx
```

### API Key Authentication (Optional)

```http
X-API-Key: your-api-key-here
```

## Rate Limiting

- 기본 제한: 100 requests/hour per IP
- 인증된 요청: 1000 requests/hour per token
- 리뷰 생성: 10 requests/hour per repository

## WebSocket Events (Real-time Updates)

### Connection

```javascript
const ws = new WebSocket('ws://localhost:8000/ws')
```

### Event Types

```typescript
interface WebSocketEvent {
  type: 'review_status_update' | 'convention_sync_update' | 'system_alert'
  data: any
  timestamp: string
}

// Review Status Update
interface ReviewStatusUpdate {
  review_id: string
  status: string
  progress: number
  current_step: string
}

// Convention Sync Update
interface ConventionSyncUpdate {
  sync_id: string
  repository: string
  status: string
  rules_processed: number
  total_rules: number
}
```