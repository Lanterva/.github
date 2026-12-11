# 브랜치·커밋·머지 규칙

## 브랜치 전략

**`main` 하나 + 짧게 사는 작업 브랜치** (GitHub Flow)를 씁니다.

- `main`은 항상 빌드 가능한 상태입니다. 직접 푸시는 금지됩니다.
- 작업 브랜치는 `main`에서 만들고, 머지 후 자동 삭제됩니다.
- 릴리스는 `main`에 태그(`v1.2.0`)를 달아서 만듭니다. 별도 release 브랜치는 두지 않습니다.

## 브랜치 이름

```
<타입>/<이슈번호>-<짧은-설명>
```

| 타입 | 용도 | 예시 |
| --- | --- | --- |
| `feat` | 새 기능 | `feat/42-selection-tool` |
| `fix` | 버그 수정 | `fix/57-undo-crash` |
| `hotfix` | 배포 버전 긴급 수정 (p0) | `hotfix/61-plugin-load-fail` |
| `refactor` | 동작 변경 없는 구조 개선 | `refactor/63-split-ui-module` |
| `docs` | 문서 | `docs/70-readme-usage` |
| `chore` | 설정·도구·의존성 | `chore/update-rokit` (이슈 번호 생략 가능) |

- 영문 소문자, 숫자, `-`만 씁니다.
- PR 검사 워크플로가 이 형식을 확인합니다.

## PR 제목 (= 최종 커밋 메시지)

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) 형식을 따릅니다.

```
<타입>(<범위>): <설명>
<타입>(<범위>)!: <설명>     ← 하위 호환이 깨지는 변경
```

- 타입: `feat`, `fix`, `perf`, `refactor`, `docs`, `chore`, `test`, `build`, `ci`, `revert`
- 범위(선택): `plugin`, `ui`, `module`, `model`, `release` 등 `area:` 라벨과 맞춥니다.
- 설명: 한국어 또는 영어, 마침표 없이, 무엇을 했는지 한 줄로.

```
feat(plugin): 다중 선택 도구 추가
fix(ui): 다크 테마에서 버튼 글자가 안 보이는 문제 수정
feat(module)!: Config.load가 테이블 대신 Result를 반환하도록 변경
```

릴리스 노트는 이 제목들로 자동 생성되므로 **사용자가 읽는 문장**이라고 생각하고 씁니다.

## 머지

- **Squash merge만** 허용합니다. 작업 브랜치 안의 커밋 메시지는 자유롭게 써도 됩니다.
- 머지 조건: CI 통과 + 승인 1개 이상 + 리뷰 대화 모두 해결.
- 머지는 PR 작성자가 직접 합니다 (승인 후).

## 조직 설정 (관리자용)

각 레포 또는 조직 Ruleset에 아래를 적용합니다.

- [ ] Settings → General: **Allow squash merging만** 체크, 기본 메시지 "Pull request title"
- [ ] Settings → General: **Automatically delete head branches** 체크
- [ ] `main` 브랜치 보호: 직접 푸시 금지, PR 필수, 승인 1개, CI 필수 체크(`ci / lint`, `ci / build`, `pr-lint / check`), 대화 해결 필수
- [ ] 태그 보호: `v*` 태그는 관리자만 생성

> 1인 개발 기간에는 "승인 1개" 조건 때문에 머지가 막힙니다. 이 기간에는 승인 조건만 빼고, 셀프 리뷰 체크리스트를 대신 채웁니다.
