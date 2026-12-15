# 이력: 웹서비스_PR_및_배포

날짜별로 아래 항목을 이어서 적습니다. 새 날짜는 맨 아래에 추가합니다.
- PR: 레퍼지토리 #번호, 브랜치, 병합 커밋
- 검토대상: 바뀐 범위·보안상 살핀 곳
- 검토결과 및 권고사항: 위험도(높음/중간/낮음)·내용·위치, 조치 여부
- 배포 태그: 태그명 → 커밋
- kube-infra 변경이력: 커밋, 파일, 이미지 변경 전 → 후
- 배포시기: 태그 푸시·kube-infra 반영 시각, 환경(alpha/beta/prod)

---

## 2026-12-11

### PR: ev-webservice-ng #48
- 브랜치: `home/release-20261211` → master, 병합 커밋 `07a9ec5b` (Merge pull request #48)
- 내용: 홈페이지 개선 묶음 (용어 통일·FAQ 개편·충전소 찾기 개편·접근성·약관/개인정보 개정·마이페이지 회원정보)

#### 검토대상
- 83개 파일, +9354 / -1946
- 보안 중점: 신규 마이페이지 API `GET /api/home/v1/me/profile`, `PATCH /me/profile`, `/me/address`, `/me/marketing`
  (MeController, MemberProfileService, MemberProfileRules, MemberProfileMapper), ControllerAdvice 415 처리,
  AlphaMapSeedRunner·alpha/map-seed.sql, home-fe api/client.ts·me.ts·AuthProvider, MapPage 마커 HTML 생성, 외부 링크

#### 검토결과 및 권고사항
- 문제없음 확인
  - IDOR: 회원번호는 토큰(`authSupport.requireMember`)에서만 꺼냄
  - SQL 인젝션: MyBatis `#{}` 바인딩만 사용
  - CSRF: SameSite=Lax 쿠키 + PATCH `consumes=application/json` (폼 요청 415) + CORS `*` 자격증명 불허
  - 개인정보: 비밀번호·CI·DI 미조회, 휴대폰 가림, GET `Cache-Control: private, no-store`
  - XSS: 지도 마커·정보창 HTML 은 `escapeHtml` 적용, 신규 `dangerouslySetInnerHTML` 없음, `_blank` 링크는 rel 있음
- 권고 (미조치)

| # | 위험도 | 내용 | 위치 |
|---|---|---|---|
| 1 | 중간 | 주소(main/detail/extra/postal_code) 길이·형식 검사 없음. member_address 를 회원웹·cm15·레거시도 읽어 저장형 XSS·DB 부풀리기 우려. 신청서 저장 경로도 같음 | `MemberProfileService.updateAddress`, `ApplicationService.patchApplication` |
| 2 | 낮음~중간 | 요청 횟수 제한 없음. 이름·이메일 변경마다 회원관리방 텔레그램 알림 행 생성 → 반복 호출로 알림 폭주 가능 (인그레스 제한 여부 미확인) | `MemberProfileService.updateNameAndEmail` |
| 3 | 낮음 | 이름에 ISO 제어문자만 차단, U+202E·U+200B 등 서식문자 허용 → 관리자 화면 위장. 회원웹과 같은 규칙 | `MemberProfileRules.name` |

- 참고: 이메일 소유 확인 없음(회원웹과 같음), `updateMemberAddress` 에 `member_deleted = FALSE` 조건 없음(앞서 find 로 확인),
  PATCH 응답 no-store 없음, AlphaMapSeedRunner 는 `@Profile("alpha")` 로 알파에서만 실행

#### 배포 태그 (ev-webservice-ng)
- `home-beta-20261211a` → `07a9ec5b`
- `home-fe-beta-20261211a` → `07a9ec5b`

#### kube-infra 변경이력
- 커밋 `aeb0bb8` (main 직접 푸시): main beta 홈페이지 이미지를 07a9ec5b 로(home prod-07a9ec5b, home-fe beta-07a9ec5b)

| 환경 | 파일 | 변경 전 | 변경 후 |
|---|---|---|---|
| sk-beta-gen2 | `eks/sk-beta-gen2/manifests/default/deployment/home-de.yaml` | `home:prod-769e79f1` | `home:prod-07a9ec5b` |
| sk-beta-gen2 | `eks/sk-beta-gen2/manifests/default/deployment/home-fe-de.yaml` | `home-fe:beta-5f085472` | `home-fe:beta-07a9ec5b` |

#### 배포시기
- 2026-12-11 베타: 태그 푸시 후 kube-infra 반영. release 워크플로 결과·ECR 이미지·파드 기동은 직접 확인 못 함
- 2026-12-11 베타 동작 확인(사용자)
- 상용(sk-prod): PR #49 와 함께 `home-prod-20261211a`, `home-fe-prod-20261211a` 로 배포 (아래 #49 참고)

### PR: ev-webservice-ng #49
- 브랜치: `home/guide-toc-align` (head `82e3d9ec`, 기준 master `07a9ec5b`), 알파 태그 `home-fe-alpha-20261211a`
- 승인·병합: 2026-12-11 15:35 KST (gh, merge commit), 병합 커밋 `c80e6b66`
- 내용: 이용방법(/guide) 바로가기 줄이 PC 에서 화면 왼쪽 끝에 붙던 것 — `.guide-toc` 의 `margin: 0` → `margin: 0 auto`

#### 검토대상
- 2개 파일, +9 / -1: `web/home-fe/src/pages/GuidePage/GuidePage.tsx` (CSS 한 줄), `doc/plans/home-guide-toc-align.md` (계획서)

#### 검토결과 및 권고사항
- 보안 문제 없음 (CSS 한 줄과 문서뿐, 백엔드·API·입력 처리 변경 없음)

#### 배포 태그 (ev-webservice-ng)
- `home-prod-20261211a` → `c80e6b66`
- `home-fe-prod-20261211a` → `c80e6b66`
- 상용 배포에 PR #48 변경(마이페이지 API·지도 개편 등)도 함께 포함. 베타 동작 확인 후 상용 배포 결정(사용자)

#### kube-infra 변경이력
- 커밋 `fb603dc` (main, 2026-12-11 15:41 KST, 사용자 직접 커밋·푸시): main 홈페이지 배포

| 환경 | 파일 | 변경 전 | 변경 후 |
|---|---|---|---|
| sk-prod | `eks/sk-prod/manifests/default/deployment/home-de.yaml` | `home:prod-e2cfbd7d` | `home:prod-07a9ec5b` |
| sk-prod | `eks/sk-prod/manifests/default/deployment/home-fe-de.yaml` | `home-fe:prod-5f085472` | `home-fe:prod-c80e6b66` |

#### 배포시기
- 2026-12-11 15:36 KST 상용 태그 푸시, release 워크플로 실행 (run 48729583327 home, 48729584218 home-fe)
  - home-fe-prod-20261211a: 성공 → `home-fe:prod-c80e6b66`
  - home-prod-20261211a: 실패 — `ci/projects.yml` 에 home 의 stages 는 [alpha, beta] 뿐(prod 없음).
    백엔드는 beta 태그가 `home:prod-{sha}` 이미지를 만들어 베타·상용이 같이 씀. 07a9ec5b→c80e6b66 사이 백엔드 변경 없음 → 상용 home 은 `home:prod-07a9ec5b` 사용
  - 이후 백엔드 상용 배포는 `home-beta-*` 태그로 이미지를 만들고 그 `home:prod-{sha}` 를 sk-prod 에 넣는다
- 2026-12-11 15:41 KST 상용(sk-prod) kube-infra 반영 (`fb603dc`)

---

## 2026-12-15

보안 검토만 (승인·병합·배포 없음). #54(cm15/feat/oauth)는 사용자 요청으로 제외.

### PR: ev-webservice-ng #55
- 브랜치: `ev-web-app/release-20261211` (head `44dc6bf3`, 기준 master `f518daa8`)
- 내용: 회원웹(ev-web-app·ev-web-app-fe) 1~5라운드 이식·상용 전 회귀 점검·UI/UX 개선

#### 검토대상
- 418개 파일, +28290 / -6218. 백엔드 java/ev-web-app 44개 파일(+2144), 프론트 web/ev-web-app-fe 362개 파일
- 백엔드: 신규 `PATCH /member/profile`, alerts, app_settings, 연간 충전통계, 커넥터 조회, LoginFailureThrottle, AlphaPgStub·시드
- 프론트: api·stores·utils(safeRedirect, sanitizeHtml, xlsx, qrPayload), 로그인·SSO·Message·Redirect·KakaoPay·QR 충전, 의존성

#### 검토결과 및 권고사항

| # | 위험도 | 내용 | 위치 |
|---|---|---|---|
| 1 | 중간 | 본인인증(NICE)으로 확정된 member_name 을 재인증 없이 아무 이름으로 덮어씀. member_confirm·CI/DI 는 남아 사칭 가능. **상용에 나간 홈 `PATCH /api/home/v1/me/profile`(PR #48)도 같은 문제** | `MemberAccountService.updateProfile`, `MemberAccountMapper.updateMemberProfile` |
| 2 | 낮음 | 프로필 변경마다 회원관리방 알림, 횟수 제한 없음 → 알림 도배 | `MemberAccountService.java:248` |
| 3 | 낮음 | 로그인 실패 IP당 15분 50회 → 통신사 공유 IP 사용자 동반 잠김, 2만 건 초과 시 실패마다 전체 맵 정리 | `security/LoginFailureThrottle.java:54,84` |
| 4 | 낮음 | `/message?message=` 로 임의 문구를 공식 화면에 표시(피싱 문구), 기존 동작 | `MessagePage.tsx` |
| 5 | 낮음 | 오류 응답 전체를 console.log | `api/dashboard.ts`, `chargeHistory.ts`, `ecoHistory.ts`, `method.ts` |

- 서버 검사 확인(2026-12-15, ev-platform-ng pg-proxy): 화면 검사와 별개로 서버에도 있음
  - 포인트 전환(`POST /bluemembers|redmembers/change` → pg-proxy `POST /api/v1/PG-KR/coupons`):
    ev-web-app `MembersService.change` 가 저장된 잔여 포인트 초과 시 400, pg-proxy `AvoCouponReq` 가 0·음수 거절,
    `CouponDao.checkCouponPurchasable` 가 1회·월 한도(module_monthly_max_coupon_purchase_amount) 검사, 실제 차감은 KSNET 응답 코드 검사
  - 미납 결제(`POST /bill/rebill` → pg-proxy `POST /bills/pending-bills`): 금액을 요청으로 받지 않고 DB 미납 건 합계로 계산,
    `PayPendingBillService.payPendingBills` 가 합계 0 이하이면 결제 없이 종료
- 문제없음: 새 API 모두 로그인 필수·회원번호는 토큰에서, `${}` 없음, JSON 전용(CSRF), app_settings 화이트리스트, XFF 위조 불가,
  열린 리디렉트 차단(safeInternalPath), DOMPurify·escapeHtml, 토큰 쿠키 방식, 엑셀 수식 주입 차단, 카카오페이 pg_token 재사용 방지

### PR: ev-webservice-ng #56
- 브랜치: `guest/release-20261211` (head `1f9aa652`, 기준 master `f518daa8`)
- 내용: 비회원 QR 충전(guest-be·guest-fe) 1~5라운드 이식·결제 안내 이중 결제 위험 수정·UI/UX 개선

#### 검토대상
- 95개 파일, +4796 / -663. PermitService·PermitIdempotency·PermitRateLimiter, guest-fe 결제 화면·api·lib

#### 검토결과 및 권고사항

| # | 위험도 | 내용 | 위치 |
|---|---|---|---|
| 1 | 중간 | "결과 모름(10)"을 본문 없는 5xx 로만 판단. pg-proxy 는 예외 시 500 + 본문(error_code 11) → 1006 "결제되지 않았습니다"로 안내 → 재결제 시 이중 승인 | `PermitService.isPgResultUnknown`, pg-proxy `ControllerAdvice.java:84-93` |
| 2 | 중간 | 결과 모름(10)이면 서버에 기록이 없어 같은 Idempotency-Key 재시도도 새 결제로 나감. 방어는 안내 문구뿐 | `PermitIdempotency.finish`, `PaymentDialog.tsx` |
| 3 | 낮음 | 다른 카드 두 장의 같은 커넥터 동시 결제는 막지 않음(보상 취소 의존), 기존 문제 | `PermitIdempotency.paymentKey` |
| 4 | 낮음 | 횟수 제한기 오래된 기록이 잘 안 지워지고 5만 건 초과 시 요청마다 전체 순회 | `PermitRateLimiter.hit` |
| 5 | 낮음 | 충전기 확인(`/v1/charge/check`)이 횟수 제한보다 앞이라 무제한 호출 가능 | `PermitService.pay` |

- 이중 결제 수정 평가: 안 보낸 요청만 1007, 읽기 시간 초과·본문 없는 5xx 는 10 으로 바꾼 방향은 맞음. 같은 카드 동시 중복 1023 차단, 성공 결과 재생은 동작. 위 1·2 경로가 남음
- 문제없음: 금액은 서버 상수, 결과 재생은 카드해시+UUID 키에 묶임, `${}` 없음, XSS 패턴 없음, 카드번호 미기록, GA 에서 permit_uuid 제거

### PR: ev-webservice-ng #57
- 브랜치: `home-fe/responsive-spacing` (head `61417bf9`, 기준 master `f518daa8`)
- 승인·병합: 2026-12-15 (gh, merge commit), 병합 커밋 `a61f5104`
- 내용: 홈페이지 폭별 그림·글 겹침과 간격 정리

#### 검토대상
- 7개 파일, +157 / -5: `index.css` 반응형 규칙, 페이지 5곳 className·style, 계획서

#### 검토결과 및 권고사항
- 보안 문제 없음 (CSS·className 만, API·입력·링크 변경 없음)

#### 배포 태그 (ev-webservice-ng)
- `home-fe-beta-20261215a` → `a61f5104`
- `home-fe-prod-20261215a` → `a61f5104`
- 백엔드(home) 변경 없음 → home 태그 없음

#### kube-infra 변경이력
- (없음)

#### 배포시기
- 2026-12-15 베타·상용 태그 푸시, release 워크플로 성공 (run 49435857038 beta, 49435857801 prod)
  - 이미지: `home-fe:beta-a61f5104`, `home-fe:prod-a61f5104`. kube-infra 반영 대기

### 재검토: #58(#55 대체)·#56·#59 — 이름 수정 막기·콘솔 로그 정리 (2026-12-15)

#### PR: ev-webservice-ng #58
- 브랜치: `ev-web-app/release-20261211` (head `8fe41cec`). #55 는 닫고 같은 브랜치로 #58 재생성
- 추가 커밋(44dc6bf3 이후): `d0504600`·`42e6a397` 이름 수정 막기, `95d355f5` 콘솔 로그 정리

| #55 항목 | 결과 |
|---|---|
| 1 이름 덮어쓰기(중간) | **해결**. `PATCH /member/profile` 은 member_email 만 읽고(member_name 무시) `updateMemberEmail` 은 member_email 만 UPDATE. 이름을 쓰는 곳은 `NiceMapper.java:68`(본인인증) 하나뿐. 화면 [수정]·입력칸 제거, 테스트 갱신 |
| 2 알림 도배(낮음) | 남음. 같은 이메일로 다시 보내도 저장·알림(화면만 막음) |
| 3 로그인 실패 제한(낮음) | 남음(기존 평가 그대로) |
| 4 `/message?message=`(낮음) | 남음(기존 동작) |
| 5 console.log(낮음) | **해결**. 호출 제거 + `vite.config.ts` 빌드 시 `esbuild.drop: ['console','debugger']`(Vite 7) |

#### PR: ev-webservice-ng #56
- 브랜치: `guest/release-20261211` (head `3a961371`)
- 추가 커밋(1f9aa652 이후): `135bf72a` guest-fe `vite.config.ts` 빌드 시 `rolldownOptions.output.minify.compress.dropConsole/dropDebugger`(Vite 8) — 계획서 외 다른 변경 없음
- 기존 중간 1·2(결과 모름 판단, 결과 모름 미기록) **해결 안 됨** — `PermitService.isPgResultUnknown`·`PermitIdempotency.finish` 그대로

#### PR: ev-webservice-ng #59
- 브랜치: `home/profile-name-lock` (head `88159c2d`, 기준 master `a61f5104`), 13개 파일 +106/-154
- 이름 덮어쓰기(PR #48, 상용) **해결**: `PATCH /api/home/v1/me/profile` 은 `AvoMeProfilePatchReq` 에서 member_name 제거, `updateEmail` 은 member_email 만 UPDATE,
  home 서버에 member_name 을 쓰는 다른 문장 없음. 테스트가 member_name 이 담긴 본문도 이메일만 넘기는지 확인. 오류코드 1201~1203 은 사용 중지(재사용 금지 표기)
- 콘솔: home-fe `vite.config.ts` 빌드 시 `esbuild.drop`
- 남음: 이메일 변경 알림 횟수 제한 없음(#58 의 2번과 같음)
- 주의: 이름 수정 막기는 서버(home) 변경이라 home 이미지 새로 빌드 필요(home 베타 태그 → `home:prod-{sha}` → 베타·상용 반영)

### 승인·병합·베타 배포: #58·#59·#56 (2026-12-15)
- 승인·병합(gh, merge commit): #58 → `e656bb21`, #59 → `181f3565`, #56 → `217957aa`
  - #56 은 #58 병합 뒤 `doc/plans/member-guest-release-20261211.md` 추가/추가 충돌 → master 를 브랜치에 병합해 해결(`51358335`, master 본문 + 비회원 '화면 모드 선택' 절), 코드 변경 없음
  - #56 은 중간 1·2(결과 모름 판단·미기록) 남은 채 사용자 결정으로 병합
- 배포 태그 (모두 `217957aa`): `ev-web-app-beta-20261215a`, `ev-web-app-fe-beta-20261215a`, `guest-be-beta-20261215a`, `guest-fe-beta-20261215a`, `home-beta-20261215a`, `home-fe-beta-20261215b`
  - 6개를 한 번에 푸시했더니 release 가 돌지 않음(GitHub 은 태그 3개 넘게 한 번에 푸시하면 push 이벤트 없음) → 원격 태그 지우고 하나씩 다시 푸시
- release 워크플로 모두 성공: run 49448941983(ev-web-app), 49448953928(ev-web-app-fe), 49448965950(guest-be), 49448977878(guest-fe), 49448988656(home), 49449000112(home-fe)
- 이미지(release 로그 확인): `ev-web-app:prod-217957aa`, `home:prod-217957aa`, `guest-be:beta-217957aa`(guest-be 는 베타 태그로 beta- 이미지), `ev-web-app-fe:beta-217957aa`, `guest-fe:beta-217957aa`, `home-fe:beta-217957aa`
- kube-infra `64f398a` (main 직접 푸시): sk-beta-gen2
  - ev-web-app prod-35f49b46 → prod-217957aa, ev-web-app-fe beta-35f49b46 → beta-217957aa
  - guest-be beta-218eaf9 → beta-217957aa, guest-fe beta-ce8be1a → beta-217957aa
  - home prod-7d148507 → prod-217957aa, home-fe beta-a61f5104 → beta-217957aa
  - 이전 이미지 커밋 모두 217957aa 에 포함 확인(되돌림 없음)
- 배포시기: 2026-12-15 베타 반영

### PR: ev-webservice-ng #60 (검토만)
- 브랜치: `ev-web-app/camera-eco-20261215` (head `49dfabf6`, 기준 master `217957aa`)
- 내용: 회원웹 화면(ev-web-app-fe)만 — 휴대폰 브라우저도 처음 열면 QR 카메라, QR [카메라 전환] 삭제, 에코포인트 포인트 종류 카드(현대·기아 공식 SVG 로고), 더보기 '앱을 열면' PC 에서도 표시

#### 검토대상
- 12개 파일 +270/-58: `startScreen.ts`, `QrScanner.tsx`, `sk/ui.tsx`(Segmented cards), `CouponMainPage.tsx`, `MorePage.tsx`, partners SVG 2개·README, 시험, 계획서. 서버·API·의존성·빌드 설정 변경 없음

#### 검토결과 및 권고사항
- 새 보안 문제 없음
  - SVG 2개: script·이벤트 속성·외부 참조(href·image·foreignObject) 없음, `<img src>` 로만 씀(스크립트 실행 불가)
  - 카드 렌더링은 React 텍스트·정적 노드만(dangerouslySetInnerHTML 없음), 사용자 입력 없음
  - 카메라: 뒤쪽 고정(facingMode environment)으로 코드가 줄었고, 화면을 떠나면 끄는 동작 그대로. 권한은 브라우저가 묻고 영상은 기기 안에서만 처리
  - 시작 화면 설정 저장은 기존 `/member/app_settings`(화이트리스트) 그대로
- 참고(보안 아님): 휴대폰 브라우저로 `/` 첫 접속 시 카메라 권한 창이 먼저 뜸 — 12-14 에 회귀로 보고 막았던 동작을 사용자 결정으로 되돌린 것. 현대·기아 로고는 상표 사용 범위 확인 권장
- 승인·병합: 2026-12-15 (gh, merge commit), 병합 커밋 `9a7e56dd`
- 배포 태그: `ev-web-app-fe-beta-20261215b` → `9a7e56dd`, release 성공(run 49471504343), 이미지 `ev-web-app-fe:beta-9a7e56dd`
- kube-infra `d3db5bf` (main 직접 푸시): sk-beta-gen2 ev-web-app-fe beta-217957aa → beta-9a7e56dd
- 배포시기: 2026-12-15 베타 반영

### 상용 화면 태그: 회원웹·비회원·홈페이지 (2026-12-15)
- 배포 태그 (모두 `9a7e56dd`, master 최신 = PR #58·#56·#59·#60 포함): `ev-web-app-fe-prod-20261215a`, `guest-fe-prod-20261215a`, `home-fe-prod-20261215b`
- release 모두 성공: run 49476955546(ev-web-app-fe), 49476967626(guest-fe), 49476980774(home-fe)
- 이미지(로그 확인): `ev-web-app-fe:prod-9a7e56dd`, `guest-fe:prod-9a7e56dd`, `home-fe:prod-9a7e56dd`
- 서버는 prod 단계 없음 → 상용도 베타 이미지 사용: `ev-web-app:prod-217957aa`, `home:prod-217957aa`, `guest-be:beta-217957aa`(9a7e56dd 와 서버 코드 같음)
- kube-infra 상용(sk-prod) 반영 대기. 순서: 서버(새 API) 먼저 → 화면
