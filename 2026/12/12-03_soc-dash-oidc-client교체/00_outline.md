# 개요: soc-dash ALB OIDC client ID 교체
- 개발상태: 🟡진행중
- 시작일: 2026-12-03
- 종료일:
- 배포환경: EC2:ev-alpha-ng (ALB-ALPHA 443 규칙 130)

- [개발목표](#개발목표)
- [수정되는 프로젝트](#수정되는-프로젝트)
- [수정되는 AWS 인프라](#수정되는-aws-인프라)

## 개발목표
### 현재 이슈
`stage0.sh route soc-dash <새 client ID>` 실행 시 "규칙 있음: ... 다른 대상으로 갑니다: 130 None forward,authenticate-oidc" 로 종료.
원인1: Actions[-1] 을 forward 로 가정했으나 AWS 가 작업을 Order 순서로 주지 않음(forward 는 정상 TG).
원인2: authenticate-oidc 가 이미 있으면 client ID 가 달라도 교체하지 않음.

### 수정 방향 
작업을 Type 으로 찾고, 기존 ClientId 가 인자와 다르면(또는 OIDC_RENEW=1) secret 을 입력받아 modify-rule.

## 수정되는 프로젝트
### [수정] infra/aws, ev-platform-ng:soc/pr/battery-kafka
infra/aws/stage0.sh route_oidc_app: 규칙 조회 쿼리를 Type 기반으로, client ID 교체·OIDC_RENEW 지원, 헤더 사용법 주석.

## 수정되는 AWS 인프라
### kube-infra
없음

### 기타 AWS 리소스
ALB-ALPHA 443 규칙 130(soc-dash) authenticate-oidc ClientId 를 ...t6cno7c69m7qammu2uchi1o2dq9p6pf4 → ...md9sbghjea9k57fpgqnh80cdl2hhm9ke 로 교체(사용자가 CloudShell 에서 실행).
