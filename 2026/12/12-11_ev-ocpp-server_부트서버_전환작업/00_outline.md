# 개요: ev-ocpp-server_부트서버_전환작업
- 개발상태: 🟡진행중
- 시작일: 2026-12-11
- 종료일:
- 배포환경: EC2:ev-ocpp-server (python OCPP1.6 서버), 상용 DB

- [개발목표](#개발목표)
- [수정되는 프로젝트](#수정되는-프로젝트)
- [수정되는 AWS 인프라](#수정되는-aws-인프라)

## 개발목표
### 현재 이슈
구형 차지프로(STARKOFF/Charge_Pro) 충전기가 아직 python OCPP1.6 서버(ev-server-ocpp)에 붙어 있다.
이 서버는 구형 차지프로의 펌웨어를 2단계(→1.5.7 →최신)로 올린 뒤 자바서버(ev-csms)로 넘기는 일만 하게 된다.
부팅보고 때 명령을 등록하는 로직은 이미 있다(ev-server-ocpp:python-boot-server-for-legacy-chargers). 하지만 지금 접속 중이라 부팅보고를 다시 하지 않는 충전기는 이 로직을 타지 않는다.

### 수정 방향 
지금 접속 중이고 충전 중이 아닌 차지프로에 펌웨어 버전별 첫 단계 명령을 일괄 등록하는 devops SQL을 작성한다.
그다음 단계 명령은 python 서버가 부팅보고 때 자동으로 등록한다.

## 수정되는 프로젝트
### [수정] sql/public/devops, ev-platform-ng:devops/ev-ocpp-server-charge-pro-migration
- 신규 `sql/public/devops/20261211_ev-ocpp-server_charge_pro_migration.sql`
  - §0 파라미터(connected_device_ids: 접속 충전기 목록), §1 대상 확인, §2 명령 등록(트랜잭션), §3 진행 확인
- 신규 `sql/public/devops/20261211_ev-ocpp-server_connected_charge_points.sh`
  - python 서버 EC2 의 /opt/ev/log/wsserver.log* 에서 ON_Heartbeat 로그를 grep 해서 접속 충전기 ID 를 distinct 로 출력 (-s: SQL ARRAY 형식)

### [참조] ev-server-ocpp, ev-server-ocpp:python-boot-server-for-legacy-chargers
- control/boot.py (버전 상수, 명령 data_request 형식), control/migration_policy.py (이관 제외 EB002754), control/report.py (Heartbeat → status_time 갱신), control/notification.py (RebootRequired → Hard Reset)

## 수정되는 AWS 인프라
### kube-infra
없음

### 기타 AWS 리소스
없음
