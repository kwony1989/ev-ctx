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
ev-webservice-ng 의 PR 이 계속 올라온다. PR 마다 보안 검토, master 병합 뒤 배포 태그, kube-infra 이미지 교체가 반복된다.
검토 결과와 배포 이력이 대화 속에만 남아 나중에 찾기 어렵다.

### 수정 방향 
PR 검토(보안 위주) → 배포 태그 → kube-infra 반영을 이 작업 하나에서 이어서 처리한다.
날짜별 이력은 05_history.md 에 계속 쌓는다.

## 수정되는 프로젝트
### [참조] ev-webservice-ng, ev-webservice-ng:master
- PR 검토: `git fetch origin pull/{번호}/head` 로 받아 master 와 갈라진 지점부터 diff
- 배포 태그: `{프로젝트명}-{서버}-YYYYmmdd{알파벳}` (예: home-beta-20261211a, home-fe-beta-20261211a)
  - 태그 푸시 시 `.github/workflows/release.yml` 이 `*-alpha-*`, `*-beta-*`, `*-prod-*` 태그로 이미지 빌드·배포
  - 백엔드(home, partner, guest-be, ev-web-app 등)는 `ci/projects.yml` stages 가 [alpha, beta] 뿐 — prod 태그는 실패한다.
    beta 태그가 `{프로젝트}:prod-{sha}` 이미지를 만들고 베타·상용이 같이 쓴다. FE(-fe)만 prod 태그가 있다
- 이 PC 에는 `gh`, `aws` CLI 가 없음 → PR 제목·코멘트·CI 결과, ECR 이미지 존재는 직접 확인 못 함

## 수정되는 AWS 인프라
### kube-infra
- `eks/sk-beta-gen2/manifests/default/deployment/{프로젝트}-de.yaml` (베타), `eks/sk-prod/...` (상용) 이미지 태그 교체
  - 베타 home(백엔드)은 `home:prod-{sha}` 이미지를 씀, 베타 home-fe 는 `home-fe:beta-{sha}` (prod-* 넣으면 안 됨)
- 이미지 교체는 main 에 직접 커밋·푸시

### 기타 AWS 리소스
없음
