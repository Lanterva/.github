# Lanterva/.github

Lanterva Assethub의 모든 로블록스 애셋·플러그인 레포가 따르는 **공통 규칙과 자동화**를 모아둔 레포입니다.

## 빠른 안내

| 알고 싶은 것 | 문서 |
| --- | --- |
| 이슈·PR을 어떻게 쓰나 | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 브랜치·커밋·머지 규칙 | [docs/branching.md](docs/branching.md) |
| 리뷰할 때 무엇을 보나 | [docs/review-guide.md](docs/review-guide.md) |
| 버전·배포 절차 | [docs/release.md](docs/release.md) |
| 새 레포 만드는 법 | [docs/new-repo.md](docs/new-repo.md) |

## 구성

```
.github/
├── ISSUE_TEMPLATE/          # 이슈 폼 (bug, feature)
├── PULL_REQUEST_TEMPLATE.md
└── workflows/
    ├── luau-ci.yml          # [재사용] 포맷·린트·빌드 검사
    ├── pr-lint.yml          # [재사용] PR 제목·브랜치명 검사
    ├── release.yml          # [재사용] 태그 → .rbxm 빌드 → GitHub Release
    └── sync-labels.yml      # labels.yml을 조직 전체 레포에 동기화
labels.yml                   # 라벨 단일 정의 파일
docs/                        # 세부 규칙 문서
templates/                   # 새 레포에 복사해서 쓰는 설정 파일
```

## 기본 원칙

- **소스코드는 비공개**, 배포는 자체 사이트에서 `.rbxm` 파일로만 합니다. 툴박스(Creator Store)에는 올리지 않습니다.
- 배포 빌드는 **난독화하지 않습니다.** 성능 저하(Luau 최적화 해제)와 `loadstring` 의존을 피하기 위해서입니다.
- 모든 변경은 **이슈 → 브랜치 → PR → Squash merge** 순서를 거칩니다.
