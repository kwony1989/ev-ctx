# 진행내역: 웹서비스 PR 및 배포
## 할 일 목록
- [ ] 다음 파트너사(partner) 패치 때 확인: PR #68 지적 2 — 통계를 운영 주 DB 에서 조회(30초 timeout·파드별 캐시·몰림 가능), `/charges/summary`·충전 엑셀(커서 조회·summarize)에 statement_timeout 없음 → timeout 적용 또는 읽기 전용 복제본·집계 테이블 검토
- [ ] 다음 파트너사(partner) 패치 때 확인: PR #68 지적 5 — 직원 GET 마다 INFO 로그 1줄(`AuthSupport.java` `log.info("[직원] 조회 …")`) → debug 로 낮추거나 감사 로그로 분리
- [ ] 설치자 계정 테이블 분리(요구사항): 지금은 설치요원(member_access_level 6)이 `table_member` 의 `member_id`·`member_password` 로 설치자페이지에 로그인하고, PR #69(회원앱 접근그룹 0~7) 이후 같은 계정으로 회원앱에도 로그인됨. 설치자(업무) 계정을 회원 테이블과 분리해 설치자페이지 계정으로는 회원앱 로그인이 안 되게 하고, 현장 충전 시험은 별도 회원 계정으로 함. 함께 검토: 5(영업)·7(고객센터) 회원앱 허용 여부, CM '회원으로 로그인'(Referer 만 확인) 대상 등급
- [ ] (사용자 수기) 알파 Google client secret 교체: 레포 `application-alpha.yaml`(partner·opening 기본값)·`ci/cm15/alpha/compose.yml` 에 들어 있는 CM15 알파 dev 클라이언트 secret 을 구글 콘솔에서 새로 발급하고, 알파 서버 `.env` 에 수기 등록 → 레포의 기본값 제거해 GitHub 에 노출되지 않게 수정
