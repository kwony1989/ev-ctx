# 개요: AI고객센터 전화연결방안검토
- 개발상태: 🟡진행중
- 시작일: 2026-12-09
- 종료일:
- 배포환경: EC2:ev-voice-agent (VPC-EV-VOICE, live·test)

- [개발목표](#개발목표)
- [수정되는 프로젝트](#수정되는-프로젝트)
- [수정되는 AWS 인프라](#수정되는-aws-인프라)

## 개발목표
### 현재 이슈
ev-voice-agent 전화 경로는 Chime Voice Connector(Oregon) + 미국 번호 +1 408-389-7778 이다(PoC: 통화연결·음성인식·AI 응답 확인).
고객센터 번호 1833-4903(LGU+ 전국대표번호 → 센트릭스 070 5~6회선)은 안내판에 나가 있어 바꿀 수 없다.
LGU+ 가 클라우드 서버로 SIP 를 줄지는 불확실하다.

### 수정 방향 
1833-4903 은 LGU+ 에 두고 센트릭스 착신 대상만 "클라우드에서 받는 국내 번호" 로 바꾼다.
그 번호를 줄 곳으로 Amazon Connect, 한국AI통신, KAT Cloud, 컴네트워크 SBC 중계 4가지를 비교한다(05_decision_background.md).
선정 후 PoC: 국내 번호 → SIP → livekit-sip → agent, 착신전환 시 원 발신번호 전달 확인.

## 수정되는 프로젝트
### [검토] ev-voice-agent, ev-voice-agent:(미정, 예: voice-agent/kr-sip)
검토 단계라 코드 변경 없음. 선정 후 예상 변경: SG·`ci/stack/server/live.env` SIP 허용 대역, 착신 번호, `python/voice-dash/sip_admin.py` 발신번호 정책, 상담원 연결 Tool.

## 수정되는 AWS 인프라
### kube-infra
없음

### 기타 AWS 리소스
없음(검토 단계). 선정 후 SG `ev-voice-agent` 의 SIP·RTP 출발지 대역 변경 예정.
