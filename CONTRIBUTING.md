# 기여 규칙

Lanterva Assethub의 모든 레포에 적용됩니다. 레포별 규칙이 따로 있으면 그 레포의 README를 우선합니다.

## 1. 작업 흐름

```
이슈 작성 → 라벨·우선순위 지정 → 브랜치 생성 → 작업 → PR → 리뷰 → Squash merge → 릴리스
```

- **이슈 없는 PR은 받지 않습니다.** 오타·설정 같은 사소한 변경만 예외로 `chore:` PR을 바로 올릴 수 있습니다.
- 하나의 PR은 하나의 이슈만 다룹니다. 리뷰 부담을 줄이려고 변경량은 가능하면 **400줄 이하**로 유지합니다.

## 2. 이슈

이슈는 폼으로만 만들 수 있습니다 (빈 이슈 금지).

| 폼 | 용도 |
| --- | --- |
| 🐞 버그 리포트 | 배포된 `.rbxm` 또는 개발 중 코드에서 발견한 문제 |
| ✨ 기능 기획 | 새 기능이나 개선을 기획 단계에서 정리 |

### 이슈 상태 흐름

```
status:triage → status:ready → status:in-progress → status:needs-review → 닫힘
                       ↘ status:blocked (사유를 댓글로 남김)
```

- 새 이슈는 자동으로 `status:triage`가 붙습니다. 검토 후 `priority:`와 `area:` 라벨을 붙이고 `status:ready`로 바꿉니다.
- 작업을 시작하면 본인을 Assignee로 지정하고 `status:in-progress`로 바꿉니다.
- PR이 머지되면 `Closes #번호`로 이슈가 자동으로 닫힙니다.

## 3. 라벨

라벨은 [labels.yml](labels.yml) 한 곳에서만 정의하고 모든 레포에 자동 동기화합니다. **레포에서 직접 라벨을 만들거나 고치지 마세요** (동기화 때 덮어씌워집니다).

| 그룹 | 라벨 | 규칙 |
| --- | --- | --- |
| `type:` | bug, feature, enhancement, refactor, docs, chore | 이슈당 1개 |
| `priority:` | p0 ~ p3 | 이슈당 1개 |
| `status:` | triage, ready, in-progress, needs-review, blocked | 이슈당 1개 |
| `area:` | plugin, module, ui, model, tooling, release | 여러 개 가능 |
| 기타 | breaking-change, good-first-issue, wontfix, duplicate | 필요할 때 |

### 우선순위 기준

| 라벨 | 의미 | 목표 처리 시점 |
| --- | --- | --- |
| `priority:p0` | 배포 버전이 동작하지 않음 / 데이터 손상 | 즉시, 핫픽스 릴리스 |
| `priority:p1` | 주요 기능 오류, 우회 방법 없음 | 다음 릴리스 |
| `priority:p2` | 일반 버그·개선, 우회 방법 있음 | 계획된 릴리스 |
| `priority:p3` | 사소한 개선, 언젠가 | 백로그 |

## 4. 브랜치·커밋·PR

자세한 내용은 [docs/branching.md](docs/branching.md)에 있습니다. 요약하면:

- 브랜치: `타입/이슈번호-짧은-설명` (예: `feat/42-selection-tool`)
- PR 제목: Conventional Commits (예: `feat(plugin): 선택 도구 추가`)
- 머지: **Squash merge만** 사용. PR 제목이 그대로 `main`의 커밋 메시지가 됩니다.

## 5. PR

- PR 템플릿의 모든 항목을 채웁니다. 해당 없는 체크 항목은 지우지 말고 `N/A`라고 적습니다.
- UI·모델처럼 눈에 보이는 변경은 **스크린샷 또는 GIF가 필수**입니다.
- CI(포맷·린트·빌드)가 통과해야 리뷰를 요청할 수 있습니다.
- 아직 작업 중이면 Draft PR로 올립니다.
- 리뷰 기준은 [docs/review-guide.md](docs/review-guide.md)를 따릅니다.

## 6. 코드 스타일

| 도구 | 역할 | 설정 파일 |
| --- | --- | --- |
| [Rojo](https://rojo.space) | 파일 ↔ Studio 동기화, `.rbxm` 빌드 | `default.project.json`, `release.project.json` |
| [StyLua](https://github.com/JohnnyMorganz/StyLua) | 포맷 | `stylua.toml` |
| [selene](https://github.com/Kampfkarren/selene) | 린트 | `selene.toml` |
| [Rokit](https://github.com/rojo-rbx/rokit) | 위 도구들의 버전 고정 | `rokit.toml` |

- 모든 스크립트 첫 줄에 `--!strict`를 씁니다. 불가피하면 `--!nonstrict`와 이유를 주석으로 남깁니다.
- 공개 API(모듈의 반환 테이블)에는 타입을 명시합니다.
- 비밀값(API 키, 웹훅 URL, 토큰)은 **절대 커밋하지 않습니다.**
