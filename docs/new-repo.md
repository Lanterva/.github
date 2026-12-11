# 새 레포 만들기

## 1. 레포 생성

- 이름: `kebab-case` (예: `selection-tools`, `door-system`)
- 공개 범위: **Private**
- README만 체크해서 생성

## 2. 템플릿 복사

이 레포의 [templates/](../templates) 폴더 내용을 새 레포 루트에 복사합니다.

```bash
cp -R templates/. ../새-레포/
```

| 파일 | 해야 할 일 |
| --- | --- |
| `default.project.json`, `release.project.json` | `"name": "MyAsset"`을 애셋 이름으로 변경 |
| `VERSION` | 그대로 `0.1.0`에서 시작 |
| `CODEOWNERS` | `.github/CODEOWNERS`로 옮김 |
| `LICENSE.txt` | 그대로 사용 (문구를 바꾸려면 이 레포의 템플릿부터 수정) |

폴더 구조는 다음을 기본으로 합니다.

```
src/     배포되는 코드·인스턴스 (release 빌드에 포함)
tests/   테스트 (release 빌드에서 제외)
dev/     개발용 스토리·디버그 도구 (release 빌드에서 제외)
```

## 3. 도구 설치 (로컬)

```bash
rokit install
```

## 4. 레포 설정

[docs/branching.md](branching.md)의 "조직 설정" 체크리스트를 적용합니다.

## 5. 라벨

새 레포는 다음 주 월요일 자동 동기화 때 라벨이 들어갑니다. 바로 넣으려면 이 레포의 Actions → **Sync Labels** → Run workflow (dry-run 해제).

---

## 처음 한 번만: `.github` 레포 설정 (관리자)

- [ ] **Settings → Actions → General → Access**: "Accessible from repositories in the 'Lanterva' organization"
  - `.github` 레포가 private이면 이 설정이 있어야 다른 레포에서 재사용 워크플로를 호출할 수 있습니다.
- [ ] **Settings → Secrets → Actions**에 `LABEL_SYNC_TOKEN` 등록
  - Fine-grained PAT, Resource owner: Lanterva, Repository access: All repositories
  - Permissions: Issues (Read and write), Metadata (Read)
- [ ] 이슈 폼·PR 템플릿을 모든 레포에 자동 적용하려면 `.github` 레포를 **Public**으로 전환
  - 이 레포에는 규칙과 템플릿만 있고 애셋 소스코드는 없습니다.
  - Private으로 두면 `.github/ISSUE_TEMPLATE/`과 `PULL_REQUEST_TEMPLATE.md`를 각 레포에 직접 복사해야 합니다.
