# 남은과제: AI고객센터 전화연결방안검토

- [1. 현재 상태 (한 줄 요약)](#1-현재-상태-한-줄-요약)
- [2. 미해결 질문 / 사용자 확인이 필요한 사항](#2-미해결-질문--사용자-확인이-필요한-사항)
- [3. 다음에 할 일 (우선순위 순)](#3-다음에-할-일-우선순위-순)
- [4. 변경된 파일 목록 / 아직 커밋 안 된 변경](#4-변경된-파일-목록--아직-커밋-안-된-변경)
- [5. 실행·검증 방법 (명령어)](#5-실행검증-방법-명령어)
- [6. 주의사항: 건드리면 안 되는 것, 실패했던 시도](#6-주의사항-건드리면-안-되는-것-실패했던-시도)

## 1. 현재 상태 (한 줄 요약)
한국AI통신 070 PoC 준비 완료(ev-voice-agent poc/koreaaitel, 미커밋). 가입·AWS 설정·배포 전.

## 2. 미해결 질문 / 사용자 확인이 필요한 사항
1. 사람 상담원을 Connect 로 옮길지, 지금처럼 센트릭스 070 으로 받을지 (Connect 선택 여부를 가름)
2. 착신전환 시 원 발신번호 전달 여부 (4개 방안 모두 공개 자료에 없음)
3. 각 사 SIP 인증 방식·IP 대역·코덱, 상담원 연결(REFER) 지원, SLA
4. 한국AI통신·KAT Cloud 의 기간통신사업자 등록 실체 (서로 별개 회사라고 주장, 등록번호 표기가 다름)
5. LGU+ 센트릭스가 외부 번호로 착신전환할 때 통화료
6. 1833 수신 통화량(월 분·건수, 최대 동시통화): 기업070 청구서에는 발신만 나온다. 전국대표번호 청구서나 센트릭스 통화 이력이 필요하다(05 §3.7 추정표 갱신용)
7. 청구서 PDF(사업자번호·가입번호 포함)를 ctx 레포에 올릴지: 지금은 git add 하지 않았다

## 3. 다음에 할 일 (우선순위 순)
1. `doc/phone/koreaaitel.md` 절차 1~4 진행: 가입·070·SIP 엔드포인트(sip:15.165.105.237:5070, udp) → SG·SSM → 배포 → 직접 전화
2. 센트릭스에서 시험 번호 하나 착신전환 → 원 발신번호 확인
3. KAT Cloud, 컴네트워크 견적·질문 회신 받아 05 비교표 갱신
4. 선정 후 ev-voice-agent 에 master 에서 브랜치 생성해 구현

## 4. 변경된 파일 목록 / 아직 커밋 안 된 변경
- ctx/2026/12/12-09_AI고객센터_전화연결방안검토/00~05 (신규, git add 만 함)
- ev-voice-agent `poc/koreaaitel` (미커밋): python/voice-dash/sip_admin.py, live.py, ci/stack/server/test.env, doc/phone/index.md, doc/phone/koreaaitel.md(신규)

## 5. 실행·검증 방법 (명령어)
- 현재 Chime 상태 조회: `make -f infra/aws/scripts/chime.mk aws-vc-show` (ev-voice-agent)
- 서버 SIP 로그: SSM 접속 후 sip 컨테이너 로그에서 `processing invite`, `Does not match Trunks or Dispatch Rules` 확인 (doc/phone/index.md)

## 6. 주의사항: 건드리면 안 되는 것, 실패했던 시도
- 1833-4903 번호는 바꾸거나 이동하지 않는다(안내판).
- 기존 Chime 미국 번호 경로는 새 경로 확인 전까지 유지한다.
- livekit-sip 은 SIP REGISTER(계정 등록)를 지원하지 않는 것으로 알려져 있다. 등록 방식 사업자면 Asterisk/FreeSWITCH 중계가 필요하다.
- 컴네트워크 SBC 는 IP 인증만 지원(REGISTER 없음) — livekit-sip 직결에 맞음.
- 한국AI통신 INVITE 번호는 국내형(070…, 010…)이다. LiveKit 은 문자열 비교라 sip_admin 이 두 형식을 모두 넣는다.
- 한국AI통신 SRTP 는 TLS 에서만 된다. PoC 는 UDP·평문 RTP 다.
- 이 PC 에서 docker 가 응답하지 않아 로컬 sip-call 시험은 하지 못했다(문법·번호 확장만 확인).
