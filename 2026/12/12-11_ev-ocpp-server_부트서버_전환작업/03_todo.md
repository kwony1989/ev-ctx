# 진행내역: ev-ocpp-server_부트서버_전환작업
## 할 일 목록
- [x] ctx 작업폴더 생성 [세션#1, 2026-12-11]
- [x] devops SQL 작성 (20261211_ev-ocpp-server_charge_pro_migration.sql) [세션#1, 2026-12-11]
- [x] 접속 충전기 목록 파라미터(connected_device_ids) 추가 [세션#1, 2026-12-11]
- [x] wsserver.log Heartbeat 기반 접속 충전기 추출 스크립트 작성 [세션#1, 2026-12-11]
- [ ] 운영 EC2 에서 추출 스크립트 실행 확인
- [x] RebootRequired 응답 충전기 Reset Hard 재등록(reboot) 추가 [세션#1, 2026-12-11]
- [x] v3.0.21 도 업데이트 없이 이관하도록 SQL 변경 [세션#1, 2026-12-11]
- [ ] python boot.py 도 v3.0.21 을 이관대상으로 맞출지 결정 (지금은 LATEST 와 같을 때만 ServerURL 명령 등록 → v3.0.21 부팅 시 건너뜀)
- [x] reboot / v3.0.21 변경분 커밋 (접속 충전기 목록 포함, e53eff1c) [세션#1, 2026-12-11]
- [ ] python 서버의 RebootRequired → Reset 자동등록이 왜 동작하지 않았는지 확인 (EE000531, command_idx 925061)
- [x] ev-platform-ng 작업 브랜치 생성 (master 기준, devops/ev-ocpp-server-charge-pro-migration) 및 커밋 [세션#1, 2026-12-11]
- [ ] ev-platform-ng 브랜치 push
- [ ] beta 에서 §1/§2 검증 (ROLLBACK)
- [ ] 상용 소량 실행 후 §3 으로 진행 확인
- [ ] 134 특수펌웨어 조치 방안 결정
