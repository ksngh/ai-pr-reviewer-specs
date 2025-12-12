# Multi-Repository Management Guide

## Repository Structure

```
ai-pr-reviewer-system/
├── ai-pr-reviewer-backend/          # Backend Repository
│   ├── src/ai_pr_reviewer/         # Core AI processing
│   ├── tests/                      # Backend tests
│   ├── requirements.txt            # Python dependencies
│   └── .kiro/specs/               # Shared specs (git submodule)
│
├── ai-pr-reviewer-frontend/         # Frontend Repository  
│   ├── src/                        # React/Vue frontend
│   ├── public/                     # Static assets
│   ├── package.json               # Node dependencies
│   └── .kiro/specs/               # Shared specs (git submodule)
│
└── ai-pr-reviewer-specs/           # Shared Specifications Repository
    ├── requirements.md             # Unified requirements
    ├── design.md                   # System design
    ├── master-context.md           # Master context
    ├── api-contract.md             # API specifications
    └── integration-tests.md        # Cross-component tests
```

## Implementation Strategy

### 1. Shared Specifications Repository 생성

```bash
# 1. 별도 specs 레포지토리 생성
git init ai-pr-reviewer-specs
cd ai-pr-reviewer-specs

# 2. 현재 specs 파일들 이동
cp -r .kiro/specs/ai-pr-reviewer/* .
git add .
git commit -m "Initial specs repository"
git remote add origin <specs-repo-url>
git push -u origin main
```

### 2. Backend Repository 설정

```bash
# 1. Backend 레포지토리 생성
git init ai-pr-reviewer-backend
cd ai-pr-reviewer-backend

# 2. Specs를 git submodule로 추가
git submodule add <specs-repo-url> .kiro/specs
git submodule update --init --recursive

# 3. Backend 코드 구조 생성
mkdir -p src/ai_pr_reviewer/{github,conventions,review,llm,formatting,models}
mkdir -p tests/{unit,integration,property}
```

### 3. Frontend Repository 설정

```bash
# 1. Frontend 레포지토리 생성  
git init ai-pr-reviewer-frontend
cd ai-pr-reviewer-frontend

# 2. Specs를 git submodule로 추가
git submodule add <specs-repo-url> .kiro/specs
git submodule update --init --recursive

# 3. Frontend 코드 구조 생성
npx create-react-app . --template typescript
# 또는 Vue.js: vue create .
```

## Context 동기화 방법

### 1. Specs 업데이트 시

```bash
# Specs 레포지토리에서 변경
cd ai-pr-reviewer-specs
# 변경사항 커밋
git add .
git commit -m "Update requirements for new feature"
git push

# Backend에서 specs 업데이트
cd ai-pr-reviewer-backend
git submodule update --remote .kiro/specs
git add .kiro/specs
git commit -m "Update specs submodule"

# Frontend에서 specs 업데이트  
cd ai-pr-reviewer-frontend
git submodule update --remote .kiro/specs
git add .kiro/specs
git commit -m "Update specs submodule"
```