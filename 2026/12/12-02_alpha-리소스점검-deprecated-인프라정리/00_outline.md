# 개요: Alpha 리소스 점검, deprecated 인프라 정리
- 개발상태: 🟡진행중
- 시작일: 2026-12-02
- 종료일:
- 배포환경: EC2:ev-alpha-ng, EC2:ev-alpha(i-0c560ac22a56dffb6), EC2:ev-loki-logsearch(i-02af6eb2b8dc99408)

- [개발목표](#개발목표)
  - [현재 이슈](#현재-이슈)
  - [수정 방향](#수정-방향)
- [수정되는 프로젝트](#수정되는-프로젝트)
- [수정되는 AWS 인프라](#수정되는-aws-인프라)
  - [kube-infra](#kube-infra)
  - [기타 AWS 리소스](#기타-aws-리소스)

## 개발목표
### 현재 이슈
- 알파서버 메모리 부족 의심: 8GB 중 쓸 수 있는 메모리 590MB, swap 2GB 중 1.75GB 사용 중.
- `pgadmin.intra.ng.starkoff.io`(psql 가능)가 어느 서버에서 도는지 불명확하고, 정리해도 되는 EC2인지 판단이 필요함.
- 알파가 ev-alpha-ng 로 옮겨진 뒤 옛 서버 ev-alpha, ev-loki-logsearch 의 역할이 정리되지 않음.

### 수정 방향 
- top 대상 서버를 확정하고 컨테이너별 메모리를 측정해 증설할지, 메모리 상한을 둘지 정한다.
- 옛 EC2 의 실제 컨테이너와 ALB 타깃을 확인해, 지울 것과 남길 것(beta·prod logsearch DB 등)을 나눈다.
- 남길 서비스는 옮길 곳을 정하고, 옮긴 뒤 EC2 를 중지 → 관찰 → 종료 순서로 정리한다.

## 수정되는 프로젝트
### [수정] cm15, ev-web-app, home, partner, opening (alpha compose), ev-webservice-ng:alpha/infra-release
- 각자 띄우던 MinIO 를 빼고 공용 MinIO 를 쓰도록 변경(endpoint `http://alpha-s3:9000`, 버킷 이름 유지).

### [신규] alpha-s3 (알파 공용 MinIO compose), ev-webservice-ng:alpha/infra-release
- `ci/alpha-s3/alpha/compose.yml`: MinIO 1개에 버킷 5개, 네트워크 `alpha-s3`.
- `infra/alpha/README.md` 알려진 제약에 공용 MinIO 설명 추가.

### [수정] ev-platform-ng (doc), ev-platform-ng:alpha/infra-release
- `doc/alpha/00_alpha_init.md`: 서버 구성 요소와 재구성 순서에 alpha-s3 추가.

### [수정] kube-infra (doc, intra-gateway, logsearch), kube-infra:{브랜치명 미정}
- 정리 결과를 문서(doc/)에 반영. 대상과 범위는 점검 후 확정.

## 수정되는 AWS 인프라
### kube-infra
- (미정) logsearch DB 나 pgadmin 을 EKS 로 옮기면 매니페스트를 추가.

### 기타 AWS 리소스
- 점검 대상: EC2 ev-alpha, ev-loki-logsearch, ALB EV-INTRA(타깃 그룹 INTRA-GATEWAY·EV-INTRA·EV-LOGSEARCH-WEB-GRE), EIP ev-alpha-loki, SG ev-alpha-loki·local-csms-alpha
