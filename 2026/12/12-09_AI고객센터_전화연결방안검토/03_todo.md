# 진행내역: AI고객센터 전화연결방안검토
## 할 일 목록
- [x] ev-voice-agent 현재 구성 파악 (전화 경로, AWS, PoC 판단) [세션#1, 2026-12-08]
- [x] 연결 방식 후보 정리 (Connect, 국내 SIP 트렁크, LGU+ 직접) [세션#1, 2026-12-08]
- [x] 국내 SIP 트렁크 사업자 조사 [세션#1, 2026-12-09]
- [x] 05_decision_background.md 작성 [세션#1, 2026-12-09]
- [x] LGU+ 기업070 청구서(2026-10) 기준 통화료 추정표 (05 §3.7) [세션#1, 2026-12-09]
- [ ] 1833 수신 통화량 확보 → 추정표 갱신
- [ ] 사업자 선정 (견적·핵심 질문 회신 후)
  - [보류: 세션1, 각 사 답변 대기]
- [x] 한국AI통신 문서 확인, PoC 코드·절차서 작성 (poc/koreaaitel, doc/phone/koreaaitel.md) [세션#1, 2026-12-09]
- [ ] 한국AI통신 가입·본인확인·070 발급·SIP 엔드포인트 (담당자)
- [ ] SG 2건 추가, /sk-test/app/voice/phone-number 설정 (관리자)
- [ ] voice-dash test 태그 배포, install.sh profile test, deploy.sh up test
- [ ] 한국AI통신 070 → test livekit-sip 통화 확인
- [ ] 센트릭스 시험 착신전환으로 원 발신번호 전달 확인
- [ ] 센트릭스 외부 번호 착신전환 통화료 확인 (LGU+ 요금표)
- [ ] ev-voice-agent 브랜치에서 SG·live.env·sip_admin 정책·상담원 연결 Tool 구현
