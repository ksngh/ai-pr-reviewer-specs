# AI PR Reviewer - Shared Specifications

이 레포지토리는 AI PR Reviewer 시스템의 공유 명세서를 관리합니다.

## 구조

```
ai-pr-reviewer-specs/
├── README.md                    # 이 파일
├── master-context.md           # 시스템 헌법적 원칙
├── requirements.md             # 요구사항 명세
├── design.md                   # 시스템 설계 문서
├── tasks.md                    # 구현 계획
├── api-contract.md             # API 계약 명세
├── data-models.md              # 데이터 모델 정의
├── ui-generation-spec.md       # UI 생성 명세
├── multi-repo-guide.md         # 멀티 레포지토리 가이드
└── CHANGELOG.md                # 변경 이력
```

## 사용법

이 레포지토리는 다음 레포지토리들에서 Git submodule로 사용됩니다:

- `ai-pr-reviewer-backend` - Python 백엔드 구현
- `ai-pr-reviewer-frontend` - React/TypeScript 프론트엔드 구현

## 버전 관리

- 모든 변경사항은 semantic versioning을 따릅니다
- 각 릴리스는 Git tag로 관리됩니다
- 변경사항은 CHANGELOG.md에 기록됩니다

## 기여 방법

1. 명세서 변경 시 해당 파일을 수정
2. 변경사항을 CHANGELOG.md에 기록
3. 버전 태그 생성 및 푸시
4. 관련 레포지토리들에서 submodule 업데이트