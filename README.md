# common-ai-guides

모든 프로젝트에서 공통으로 사용하는 AI 개발 가이드 원본 저장소입니다.

이 저장소는 `Kstories` 전용 문서가 아니라, 기존 프로젝트와 앞으로 추가될 모든 솔루션에서 재사용할 수 있는 최소 구조의 공통 가이드 모음입니다.

## 원칙

- Markdown 파일 수는 최소화합니다.
- 한 프로젝트에 문서가 과도하게 늘어나지 않도록 기본 구조를 고정합니다.
- 공통 규칙은 공통 저장소에 두고, 프로젝트 저장소에는 필요한 진입점만 둡니다.
- 프로젝트별 문서에는 그 프로젝트 운영에 꼭 필요한 규칙만 둡니다.
- 외부 가이드는 출처를 명시하고 실무에 맞게 재서술합니다.
- 외부 원문을 장문으로 그대로 복제하지 않고, 구조와 의도를 유지한 운영용 가이드로 정리합니다.

## 저장소 구조

```text
common-ai-guides/
├─ README.md
├─ common-development-guide.md
├─ project-step-guide.md
└─ templates/
   ├─ AGENTS.md
   ├─ pull_request_template.md
   └─ .gitignore
```

## 파일 역할

### `common-development-guide.md`

모든 프로젝트에서 AI가 코딩할 때 기본으로 적용할 공통 개발 규칙입니다.

### `project-step-guide.md`

프로젝트 진행 단계별로 어떤 검토와 점검을 해야 하는지 정리한 실행 가이드입니다.

### `templates/AGENTS.md`

각 프로젝트 루트에 복사해 두는 기본 Codex 작업 지침 템플릿입니다.

### `templates/pull_request_template.md`

PR 작성 시 목적, 영향, 검증, 위험, 롤백까지 빠지지 않도록 하는 공통 템플릿입니다.

### `templates/.gitignore`

프로젝트 공통 제외 규칙입니다. 환경변수, 로그, 백업, 업로드, 키 파일, 인증서, 덤프 등을 기본 차단합니다.

## 새 프로젝트에 적용하는 방법

1. 새 GitHub 저장소를 만듭니다.
2. 아래 파일만 프로젝트 저장소로 복사합니다.

```text
project-name/
├─ AGENTS.md
├─ .gitignore
├─ .github/
│  └─ pull_request_template.md
└─ project-guide/
   └─ project-essential-guide.md
```

3. `AGENTS.md`에서 이 저장소의 공통 가이드를 참조하도록 유지합니다.
4. `project-guide/project-essential-guide.md`에는 운영상 반드시 필요한 규칙만 추가합니다.
5. 프로젝트별로 문서를 늘리기 전에, 기존 공통 가이드나 필수 운영 가이드로 해결 가능한지 먼저 검토합니다.

## 기존 프로젝트에 적용하는 방법

1. 루트에 `AGENTS.md`를 추가합니다.
2. 루트에 `.gitignore`를 병합합니다.
3. `.github/pull_request_template.md`를 추가합니다.
4. `project-guide/project-essential-guide.md`를 만들고, 실제 운영 규칙만 옮깁니다.
5. 기존 문서가 많다면:
   - 공통 규칙은 이 저장소 기준으로 정리
   - 프로젝트 고유 규칙만 `project-essential-guide.md`에 남김
   - 중복 문서는 점진적으로 축소

## 문서 추가 기준

새 Markdown 파일은 아래 조건을 만족할 때만 추가합니다.

- 기존 파일에 넣으면 탐색성이 크게 떨어지는 경우
- 프로젝트 운영 중 반복 오류를 막기 위해 독립 문서가 필요한 경우
- 여러 프로젝트에서 공통 재사용 가치가 분명한 경우
- 문서 하나가 실제 의사결정 단위를 명확히 나누는 경우

다음 경우에는 새 파일을 만들지 않습니다.

- 같은 내용을 제목만 바꿔 다시 적는 경우
- 한두 개 규칙만 추가하면 되는 경우
- 프로젝트 고유 메모를 공통 저장소에 올리려는 경우

## 출처 관리 원칙

- `Karpathy-style` 규칙은 공개 가이드의 취지를 반영한 운영용 규칙으로 정리합니다.
- `gstack` 단계 가이드는 전체를 가져오지 않고, 일반 프로젝트에 필요한 단계만 선별합니다.
- 출처는 문서 안에 명시하고, 적용 방식은 각 파일에서 설명합니다.

