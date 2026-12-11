# 버전·배포 절차

## 배포 방식

- 소스 레포는 **비공개**입니다.
- 배포물은 Rojo로 빌드한 **`.rbxm` 파일**이고, 자체 사이트에서만 내려받을 수 있습니다.
- 툴박스(Creator Store)에는 올리지 않습니다.
- 배포 빌드는 **난독화하지 않습니다.**
  - `getfenv`/`setfenv`/`loadstring` 기반 난독화는 Luau 최적화를 끄거나 `LoadStringEnabled`를 요구합니다.
  - 코드 보호는 라이선스 문구와 비공개 소스 이력(커밋·태그)으로 대신합니다.

## 버전 규칙 (SemVer)

`MAJOR.MINOR.PATCH`

| 올리는 자리 | 언제 | 예 |
| --- | --- | --- |
| MAJOR | 공개 API·설정 형식이 깨지는 변경 (`!` 커밋) | 1.4.2 → 2.0.0 |
| MINOR | 하위 호환되는 기능 추가 (`feat`) | 1.4.2 → 1.5.0 |
| PATCH | 버그 수정 (`fix`, `perf`) | 1.4.2 → 1.4.3 |

- 1.0.0 이전에는 MINOR가 깨지는 변경을 포함할 수 있습니다.
- 버전은 레포 루트의 `VERSION` 파일 한 곳에서 관리합니다. 빌드 시 `.rbxm` 최상위 인스턴스의 `Version` 속성으로 들어갑니다.

## 배포 빌드에서 빼는 것

`release.project.json`은 `default.project.json`에서 아래를 뺀 프로젝트 파일입니다.

- 테스트 코드 (`tests/`, `*.spec.luau`)
- 개발용 스토리·디버그 도구 (`dev/`)

## 릴리스 순서

1. 릴리스할 변경이 모두 `main`에 머지되었는지 확인합니다.
2. `chore(release): v1.5.0` PR로 `VERSION` 파일을 올립니다.
3. 머지 후 `main`에 태그를 답니다.
   ```bash
   git tag v1.5.0 && git push origin v1.5.0
   ```
4. 릴리스 워크플로가 자동으로 처리합니다.
   - `release.project.json`으로 `.rbxm` 빌드
   - 태그와 `VERSION` 파일이 다르면 실패
   - SHA256 체크섬 생성
   - PR 제목으로 릴리스 노트 생성 → **비공개** GitHub Release에 첨부
5. Release에서 `.rbxm`을 받아 **빈 Baseplate에서 한 번 더 확인**합니다 (아래 체크리스트).
6. 사이트에 `.rbxm`, 버전, 릴리스 노트, 체크섬을 올립니다.

## 배포 전 확인 체크리스트

- [ ] 빈 Baseplate에 `.rbxm`을 넣었을 때 출력 창에 오류가 없음
- [ ] (플러그인) `Plugins` 폴더에 넣고 Studio 재시작 후 정상 로드
- [ ] `Version` 속성이 태그와 같음
- [ ] 테스트·디버그 코드가 들어있지 않음
- [ ] 사이트 설명에 사용하는 권한(HttpService 등)과 외부 통신 여부를 적음

## 핫픽스

`priority:p0` 버그는 `hotfix/` 브랜치 → PR → 머지 → PATCH 태그 순서로 바로 배포합니다. 다른 대기 중인 기능은 기다리지 않습니다.

## 라이선스

각 레포의 `LICENSE.txt`를 `release.project.json`에 포함해 `.rbxm` 안에 `License` StringValue로 들어가게 합니다 (Rojo는 `.txt`를 StringValue로 변환합니다). 기본 문구는 [templates/LICENSE.txt](../templates/LICENSE.txt)에 있습니다.
