# 개요: 웹서비스_PR_및_배포
- 개발상태: 🟡진행중
- 시작일: 2026-12-11
- 종료일:
- 배포환경: sk-beta-gen2, sk-prod

- [개발목표](#개발목표)
- [수정되는 프로젝트](#수정되는-프로젝트)
- [수정되는 AWS 인프라](#수정되는-aws-인프라)

## 개발목표
### 현재 이슈
- ev-webservice-ng 의 PR 이 계속 올라온다. PR 마다 보안 검토, master 병합 뒤 배포 태그, kube-infra 이미지 교체가 반복된다.
- 검토 결과와 배포 이력이 대화 속에만 남아 나중에 찾기 어렵다.

### 수정 방향 
- PR 검토(보안 위주) → 배포 태그 → kube-infra 반영을 이 작업 하나에서 이어서 처리한다.
- PR 제목·본문은 믿지 않고 참고만 한다. 변경된 코드(리뷰 뒤 추가 커밋 포함)로 변경사항을 직접 추정해 05_history.md 에 정리한다.
- 새 API·권한·업로드/다운로드·외부 입력·저장소·자원(본문 크기·메모리) 사용을 빠짐없이 찾아 보안 우려를 철저하게 점검하고, PR 본문에 없거나 다르게 적힌 변경은 따로 적는다.
- 날짜별 이력은 05_history.md 에 계속 쌓는다.

## 수정되는 프로젝트
### [참조] ev-webservice-ng, ev-webservice-ng:master
- PR 검토: `git fetch origin pull/{번호}/head` 로 받아 master 와 갈라진 지점부터 diff
  - 코드 기준: 바뀐 파일 전체 목록(`git diff --stat`)부터 보고, 서버(java)·설정·새 파일·삭제 파일을 PR 본문과 대조한다
  - 보안 점검 항목: 새 엔드포인트와 `@Permission` 등급(ALLOW_ALL 등), 본인 확인(`@CurrentMember`), 입력 검사, 업로드·다운로드(크기 상한을 읽기 전에 거는지), Redis·DB 저장, 외부 호출, 개인정보, 인라인 스크립트·HTML 삽입
  - 자원: 요청 본문을 메모리에 다 읽는 코드, 압축 해제, 반복·재시도 루프 → 상용 nginx `client_max_body_size`·파드 메모리 제한과 함께 본다
  - 승인·병합 직전에 head 커밋이 검토한 것과 같은지 확인(`--match-head-commit`), 다르면 추가 커밋을 다시 본다
- 배포 태그: `{프로젝트명}-{서버}-YYYYmmdd{알파벳}` (예: home-beta-20261211a, home-fe-beta-20261211a)
  - 태그 푸시 시 `.github/workflows/release.yml` 이 `*-alpha-*`, `*-beta-*`, `*-prod-*` 태그로 이미지 빌드·배포
  - 백엔드(home, partner, guest-be, ev-web-app 등)는 `ci/projects.yml` stages 가 [alpha, beta] 뿐 — prod 태그는 실패한다.
    beta 태그 이미지를 베타·상용이 같이 쓴다(ev-web-app·home 은 `prod-{sha}`, guest-be 는 `beta-{sha}` — release 로그로 확인). FE(-fe)만 prod 태그가 있다
  - 태그는 한 번에 하나씩 푸시(여러 개를 한꺼번에 푸시하면 release 가 돌지 않음)
- `gh` 는 `C:\Program Files\GitHub CLI` 에 있음(PATH 추가해 사용) — PR 조회·승인·병합, release 실행 결과·이미지 이름 확인. `aws` CLI 는 없음

## 수정되는 AWS 인프라
### kube-infra
- `eks/sk-beta-gen2/manifests/default/deployment/{프로젝트}-de.yaml` (베타), `eks/sk-prod/...` (상용) 이미지 태그 교체
  - 베타 home(백엔드)은 `home:prod-{sha}` 이미지를 씀, 베타 home-fe 는 `home-fe:beta-{sha}` (prod-* 넣으면 안 됨)
- 이미지 교체는 main 에 직접 커밋·푸시

### 기타 AWS 리소스
없음
