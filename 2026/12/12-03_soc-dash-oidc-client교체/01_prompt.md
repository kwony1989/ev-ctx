# 대화이력: soc-dash ALB OIDC client ID 교체

---
### 세션 1 (2026-12-03)
- 사용자: ev-platform-ng soc/pr/battery-kafka 에서 `bash infra/aws/stage0.sh route soc-dash 740506184971-md9sbghjea9k57fpgqnh80cdl2hhm9ke.apps.googleusercontent.com` 실행 시 "규칙 있음: soc-dash.alpha.ng.starkoff.io 이지만 다른 대상으로 갑니다: 130 None forward,authenticate-oidc" 응답. 기존 OAuth 클라이언트ID 가 잘못돼 교체하려는데 어떻게 조치?
- 클로드 질문: 스크립트 수정을 master 새 브랜치에서 할지, soc/pr/battery-kafka 에 바로 할지?
- 사용자: describe-rules 결과 공유(Order 2 forward → tg-alpha-soc-dash, Order 1 authenticate-oidc ClientId ...t6cno7c...). forward 는 맞는데 클라이언트ID 수정 방법은?
- 사용자: 스크립트도 클라이언트ID 교체되게 수정해주세요
