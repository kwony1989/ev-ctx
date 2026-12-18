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
- kube-infra `1c77000` (main, 2026-12-15 15:15 KST, 사용자 직접 커밋·푸시): sk-prod 6개 한 번에 반영
  - ev-web-app prod-218eaf9 → prod-217957aa, home prod-7d148507 → prod-217957aa, guest-be beta-218eaf9 → beta-217957aa
  - ev-web-app-fe prod-405ed68 → prod-9a7e56dd, guest-fe prod-31edf9b → prod-9a7e56dd, home-fe prod-a61f5104 → prod-9a7e56dd
  - 이전 상용 이미지 커밋 모두 9a7e56dd 에 포함 확인(되돌림 없음)

### PR: ev-webservice-ng #61 (검토만)
- 브랜치: `ev-web-app/qr-start-fix-20261215` (head `4ae90802`, 기준 master `9a7e56dd`), 17개 파일 +331/-18, 화면(ev-web-app-fe)만
- 배경: 하이브리드 앱에서 홈 진입 시 QR → 메인 → QR → 메인 반복(상용 이슈)
- 내용: ① 시작 화면 무한 반복(startScreen.ts: sessionStorage 표시·reload/back_forward·같은 사이트 referrer·localStorage 3분 표시) ② 안드로이드 앱 하단 빈칸(--sk-safe-bottom, 잰 값 중 최솟값 고정) ③ 홈 즐겨찾기 별표 해제 ④ 가상계좌 '(최대 3분 시간 소요)'

#### 검토결과 및 권고사항
- 보안 문제 없음(저장 값은 시각·표시뿐, 기존 `/favorite/toggle/{idx}` 그대로, 회원번호는 토큰)

| # | 위험도 | 내용 | 위치 |
|---|---|---|---|
| 1 | 중간(기능) | 원인(앱이 취소·홈 때 `/` 를 다시 연다)은 추정. 앱이 웹뷰를 새로 만드는 방식이면 홈에서 [QR 스캔]을 직접 누른 뒤 취소 시 표시가 없어 카메라가 한 번 더 뜸(QR→홈→QR→홈 1회). 스캐너에 3분 넘게 머문 뒤 취소해도 같음 | `startScreen.ts isFreshLaunch`, `QrChargePage` |
| 2 | 중간(기능) | 안드로이드 앱 아래 여백을 '지금까지 잰 값 중 최솟값'으로 localStorage 에 영구 기억. 시작 직후 0 으로 잘못 재면 영원히 0 → 하단 탭이 시스템 내비게이션 바에 가려질 수 있음 | `utils/safeAreaBottom.ts pickSafeBottom` |
| 3 | 낮음 | 별표는 토글 API 라 목록이 오래된 상태면 해제 대신 다시 추가될 수 있음, 확인 없이 바로 해제 | `FavoriteDeviceInfo.tsx` |

- 권고: 실제 앱(안드로이드·iOS)으로 PR 본문 '남은 확인' 3가지 + 1번 경우 확인 후 병합. 근본 해결은 앱이 처음 실행 때만 표시(예: `/?launch=1`)를 붙이고 웹은 그때만 카메라로 보내는 방식
- 승인·병합: 2026-12-15 (gh, merge commit), 병합 커밋 `c62e4d1d`
- 배포 태그: `ev-web-app-fe-beta-20261215c` → `c62e4d1d`, release 성공(run 49485317402), 이미지 `ev-web-app-fe:beta-c62e4d1d`
- kube-infra `2d4ec1e` (main 직접 푸시): sk-beta-gen2 ev-web-app-fe beta-9a7e56dd → beta-c62e4d1d
- 배포시기: 2026-12-15 베타 반영. 실제 앱 확인 4가지 후 상용 결정

### 점검: 회원웹 엑셀로 받기 (PR #58 로 상용 반영, 기준 master `c62e4d1d`)
- 대상: 충전 내역(기간·종류), 연간 충전 통계, 에코포인트 내역. `utils/xlsx.ts`(외부 라이브러리 없는 자체 작성기), `chargeExport.ts`, `annualExport.ts`, `ecoExport.ts`, `ExportPeriodSheet.tsx`
- 서버: 새 API 없음. `GET /charge/histories`, `/eco/histories`, `/charge/statistics/yearly` 모두 `@CurrentMember` 토큰 회원번호 + `QueryParams` 연·월 검사 → 본인 것만
- 결과: **보안 문제 없음**
  - 수식 주입: 모든 문자열 inlineStr(수식으로 해석 안 됨) + `= + - @ 탭 CR` 시작이면 quotePrefix. 수식은 코드가 만든 SUBTOTAL·조건부 서식뿐(셀 주소만, 사용자 값 없음)
  - XML 주입: `& < > "` 이스케이프·제어문자 제거, 바닥글 `&` 이중 처리. 외부 링크·하이퍼링크·매크로 없음, 로고는 앱 내장 SVG→PNG
  - 개인정보: 회원 이름·휴대폰·카드번호 없음(시각·충전기·충전량·요금·충전 번호), 파일명에 개인정보 없음
  - 내려받기: 브라우저 안 Blob, 서버 전송 없음, 앱 웹뷰는 버튼 숨김
- 낮음(참고): 12개월 제한은 화면만(서버는 한 달씩이라 부하 영향 작음). 짝 없는 서로게이트·U+FFFE/FFFF 는 거르지 않아 서버 값에 있으면 파일이 안 열릴 수 있음(보안 아님). 공용 PC 다운로드 폴더에 파일이 남음(사용자 행동)

### PR: ev-webservice-ng #62 (검토만)
- 브랜치: `ev-web-app/qr-direct-cancel-20261215` (head `036fa9d4`, 기준 master `c62e4d1d`), 3개 파일 +30/-6, 화면(ev-web-app-fe)만
- 내용: #61 리뷰 1번 보완 — QR 화면이 열릴 때마다(홈에서 직접 누른 경우 포함) '카메라 열림' 표시(localStorage 시각) 남김(`markCameraOpened`), 다른 화면으로 넘어가면 지움(그대로)
- 결과: 보안 문제 없음(저장 값은 시각뿐). #61 리뷰 1번(직접 누른 QR 취소 시 한 번 더) 해결 확인
- 참고(낮음): 표시가 QR 화면을 열 때마다 생겨, QR 화면에서 앱을 끄고(또는 브라우저 탭을 닫고) 3분 안에 다시 열면 그 한 번은 홈부터(기존 한계가 직접 연 경우까지 넓어짐). 3분 넘게 스캐너 켠 뒤 취소 시 한 번 더 열림은 그대로. #61 리뷰 2번(안드로이드 하단 여백 최솟값 영구 기억)은 이 PR 범위 밖으로 남음
- 승인·병합: 2026-12-15 (gh, merge commit), 병합 커밋 `e5db6c8e`
- 배포 태그: `ev-web-app-fe-beta-20261215d` → `e5db6c8e`, release success(run 49488340571)
- 이미지 `ev-web-app-fe:beta-e5db6c8e`(#61·#62 포함)
- kube-infra `a65d7de` (main 직접 푸시): sk-beta-gen2 ev-web-app-fe beta-c62e4d1d → beta-e5db6c8e
- 배포시기: 2026-12-15 베타 반영. 실제 앱 확인 후 상용 결정

### 상용 화면 태그: 회원웹 #61·#62 (2026-12-15)
- 베타 확인(사용자, 실제 앱) 후 상용 결정
- 배포 태그: `ev-web-app-fe-prod-20261215b` → `e5db6c8e`, release success(run 49489238299), 이미지 `ev-web-app-fe:prod-e5db6c8e`
- kube-infra `11a7f09` (사용자 직접 커밋·푸시, 16:37 KST): sk-prod ev-web-app-fe prod-9a7e56dd → prod-e5db6c8e

### PR: ev-webservice-ng #63 (검토만)
- 브랜치: `ev-web-app/app-launch-safe-area-20261215` (head `48e07968`, 기준 master `e5db6c8e`), 22개 파일 +607/-261, 서버(ev-web-app) + 화면(ev-web-app-fe), DB 변경 없음
- 내용: 시작 화면 '홈'이면 앱이 연 `/qr_charge` 를 홈으로 바꿈, 카메라 반복 판단을 sessionStorage 만으로(3분 표시 없앰), 앱에서 하단 안전 여백 0(#61 최솟값 기억 없앰), 앱 엑셀 받기(`POST /export/xlsx` → Redis 3분 일회용 표 → `GET /export/xlsx/{표}` 쿠키 없음), QR 화면 여백·플래시 위치, 로밍 안내 문구
- 결과: 새 받기 API 설계는 대체로 안전(128비트 SecureRandom 표, 형식 검사, 3분·한 번·회원당 하나, 올리기는 로그인 필요, 압축 해제 16MB 상한, 응답 no-store). 개인정보는 이전 점검대로 파일에 없음
  1. 중간: 올리기 본문을 Spring 이 `byte[]` 로 **다 읽은 뒤** 2MB 를 검사. 상용 nginx `app.starkoff.co.kr` 는 `client_max_body_size 100M`, 상용 ev-web-app 배포에 메모리 제한 설정 없음 → 로그인 회원이 100MB 요청을 동시에 여러 번 보내면 힙 부족 가능. Content-Length 먼저 검사 또는 InputStream 상한 읽기, nginx `location /api/app/v2/export/` 에 `client_max_body_size 3m` 권장
  2. 낮음: 받기가 GET 다음 delete 라 원자적이지 않음 → 동시 요청 둘 다 받을 수 있음. `getAndDelete`(GETDEL) 권장
  3. 낮음: 검사는 앞 4바이트 `PK\3\4` 뿐 → 아무 zip(APK 등)이나 회사 도메인 일회용 주소로 내려줄 수 있음(3분·한 번이라 피싱 가치 낮음). `X-Content-Type-Options: nosniff`, `Content-Disposition: attachment` 추가 권장
  4. 참고: 표가 nginx 접근 로그(`$request_uri`)에 남음 — 한 번 쓰면 지워져 영향 작음. 올리기 횟수 제한 없음(한 번에 최대 16MB 풀기 CPU)
  5. 동작 참고: 3분 표시를 없애 앱이 웹뷰를 새로 만들면(안드로이드 렌더러 종료 등) 예전 앱 `/` 시작에서 카메라로 한 번 더 갈 수 있음. 하단 여백 0 은 아이폰 앱(SafeAreaView 아래 가장자리 포함 여부) 실제 기기 확인 필요. #61 리뷰 2번(최솟값 영구 기억)은 이 PR 로 해결
- 반영 순서: 서버(ev-web-app) 먼저 → 화면

### PR: ev-webservice-ng #63 재검토 (엑셀 기능 제거 확인)
- head `e2114164` (커밋 13개, 추가분 `4fc62c4e`~`e2114164`), 35개 파일 +406/-2264, mergeable
- 엑셀 제거 확인: `4fc62c4e` 로 서버 받기 API 제거 → master 대비 `java/` 변경 **0건**(ExportController·ExportFileService·시험 없음). `e2114164` 로 화면 [엑셀로 받기] 버튼·작성기 전체 삭제(`utils/xlsx.ts`, `chargeExport.ts`, `annualExport.ts`, `ecoExport.ts`, `ExportPeriodSheet.tsx`, `ChargeExportSheet.tsx`, `EcoExportSheet.tsx`, `brandLogo.ts`). `xlsx`·`/export` 참조 코드 없음 → 서버 메모리 소진 우려 해소, 이번 반영은 **화면(ev-web-app-fe)만**
  - 상용에 이미 나간 브라우저 엑셀 받기(#58)도 이 PR 배포 시 사라짐(사용자 지시)
  - 남은 찌꺼기(낮음): `api/chargeHistory.ts fetchChargeMonth`, `api/ecoHistory.ts fetchEcoMonth` 호출부 없음, `utils/exportPeriod.ts` 이름만 남음(날짜 도우미로 계속 사용)
- 새로 들어온 것: 거르기 버튼 스크롤 유지(`keepsScroll`), index.html 첫 화면 돌림 표시·화면 코드 받기 실패 시 1회 자동 새로고침(20초 간격)·[다시 불러오기], 앱 복귀 시 다시 그리기·#app 비면 새로고침(30초에 1회, `resumeGuard.ts`)
- 결과: 보안 문제 없음(외부 입력 없음, 인라인 스크립트는 기존과 같은 방식, 저장 값은 시각뿐). 새로고침은 모두 간격 제한이 있어 반복 폭주 없음
  - 낮음: 실패 후 800ms 뒤 자동 새로고침이 그 사이 화면이 떴는지 다시 보지 않음(한 번 더 새로고침될 수 있음). gtag·채널톡은 화면이 뜬 뒤 붙어 차단돼도 영향 없음
  - 낮음: `resumeGuard` 는 #app 높이 0 도 '빈 화면'으로 봄 → 내용이 모두 fixed 인 화면이면 복귀 때 새로고침(30초 1회)
  - 앞 리뷰 참고 5(웹뷰 재생성 시 카메라 한 번 더, 아이폰 하단 여백 0 확인)는 그대로
- 병합 전 추가 커밋 `24f62638`(검토 뒤 올라옴): 에코포인트 달 바꾸기(같은 경로 PUSH)·쿠폰 탭에서도 스크롤 유지(`keepsScroll` 이 POP 아닌 같은 경로 이동 모두, 탭 내용 최소 높이 유지). 화면만, 보안 영향 없음
- 승인·병합: 2026-12-15 (gh, merge commit, head `24f62638`), 병합 커밋 `4d34270c`
- 배포 태그: `ev-web-app-fe-beta-20261215e` → `4d34270c`, release success(run 49511370915), 이미지 `ev-web-app-fe:beta-4d34270c`
- 서버(ev-web-app) 변경 없음 → 서버 이미지 그대로
- kube-infra `c543934` (main 직접 푸시): sk-beta-gen2 ev-web-app-fe beta-e5db6c8e → beta-4d34270c
- 배포시기: 2026-12-15 베타 반영. 실제 앱 확인 후 상용 결정

### PR: ev-webservice-ng #64 (검토만)
- 브랜치: `ev-web-app/eco-month-scroll-20261215` (head `3c2a7607`, 기준 master `4d34270c`), 3개 파일 +38/-7, 화면(ev-web-app-fe)만, mergeable
- 내용: #63 뒤 남은 건 — 에코포인트·충전 내역에서 달을 바꾸면 스크롤이 처음으로 돌아가던 것. 같은 화면 이동이면 `document.body.style.minHeight` 를 보던 자리+화면 높이로 지킴(다른 화면으로 가면 풂), 달 선택 줄 초점 되돌릴 때 `preventScroll`, 같은 이동에 효과가 다시 돌면 처음 정한 판단·자리 재사용(`kept`)
- 결과: 보안 문제 없음(외부 입력·저장·요청 없음, 스크롤·초점만). 서버 변경 없음
  - 낮음(동작): 내역 적은 달에서 목록 아래 빈 공간이 남고, 그 화면에 있는 동안 높이는 줄지 않음(다른 화면으로 가야 풀림 — PR 설명에 적힘)
  - 낮음(동작): `min-height` 는 body 에 직접 붙어 다른 화면 이동 때만 풂 → 같은 화면에서 맨 위로 스크롤 후 내역 적은 달로 가면 빈 공간 없음(y=0 이면 걸지 않음), 문제 없음
  - 알파 실제 계정 확인은 없음 → 베타 실제 내역으로 확인 필요
- 승인·병합: 2026-12-15 (gh, merge commit, head `3c2a7607` 검토본 그대로), 병합 커밋 `ac30edd3`
- 배포 태그: `ev-web-app-fe-beta-20261215f` → `ac30edd3`, release success(run 49543979081), 이미지 `ev-web-app-fe:beta-ac30edd3`
- 서버 변경 없음
- kube-infra `b34bac9` (main 직접 푸시): sk-beta-gen2 ev-web-app-fe beta-4d34270c → beta-ac30edd3 (#63·#64 포함)
- 배포시기: 2026-12-15 베타 반영. 실제 앱 확인 후 상용 결정

### 작업 방식 변경 (2026-12-15 사용자 지시)
- PR 제목·본문은 믿지 않고 참고만, 변경된 코드로 변경사항을 추정해 이 파일에 정리하고 보안 우려를 철저히 점검 — 00_outline.md 수정 방향·PR 검토 항목에 반영

### 상용 화면 태그: 회원웹 #63·#64 (2026-12-15)
- 베타 확인(사용자) 후 상용 결정. 서버(ev-web-app) 변경 없음 → 화면만
- 배포 태그: `ev-web-app-fe-prod-20261215c` → `ac30edd3`, release success(run 49544836460), 이미지 `ev-web-app-fe:prod-ac30edd3`
- 상용 반영 시 [엑셀로 받기](#58 브라우저 기능)도 사라짐(사용자 지시)
- kube-infra 상용(sk-prod) 파일 수정(사용자가 직접 커밋·푸시 예정, 커밋 해시 대기): ev-web-app-fe prod-e5db6c8e → prod-ac30edd3

## 2026-12-18

### PR: ev-webservice-ng #67 (검토만, 코드 기준)
- 브랜치: `opening/installer-final-20261217` (head `c69059a6`, 커밋 16개), 182개 파일 +15345/-1617, 설치자페이지 서버(opening) + 화면(opening-fe), mergeable
- 코드로 본 변경(서버):
  - 새 GET 2개 `/installs/export/scope`, `/installs/locations` — 둘 다 `authSupport.requireInstaller` → 설치업체 범위(`scope_installer_idx`), 차지마스터(0)는 전체. 새 POST·업로드 없음
  - `/installs`·`/installs/export` 검색 `q`(60자, 공백 제거·`% _ \` 이스케이프, `#{}` 바인딩), `*__in` 목록은 인덱스 바인딩(200/500 상한, 중복·null 제거), 설치 구분 화이트리스트. `${}` 없음
  - 엑셀: 5000건 넘으면 COUNT 로 먼저 거절(1080), 고른 발주건·충전소 중 범위 밖이 있으면 404(1001/1081), SXSSF(200행) + dispose, 전화번호 열 없음, `= + - @ 탭 CR` 시작 문자열 quotePrefix(조건 시트의 검색어 포함)
  - 로그인 실패 제한(아이디+IP 15분 10번, IP 15분 50번), 비밀번호 찾기 제한(아이디 1시간 5번, IP 20번) — 파드 메모리 맵, IP 는 XFF 뒤에서 첫 공인 주소(상용 nginx opening 은 `$proxy_add_x_forwarded_for` 로 ALB 값 유지 확인)
  - 비밀번호 규칙(앞뒤 공백 1114, 같은 영문·숫자 3연속 1115) — reset·변경에만, 로그인 영향 없음
  - refresh 회전: 옛 세션 DELETE 1건일 때만 새 세션 INSERT(동시 재사용 차단)
  - 충전기 PATCH 에 `device_designated_parkinglot` 추가(기존 범위 확인 경로)
  - 알파 시험 자료 러너: `@Profile("alpha")` + 설정으로 끄기 가능. SQL 은 번호 구간(29001~29062, 9940000~9949999)과 '알파 설치자 시험 자료' 표시 행만 INSERT/UPDATE, table_redirect(QR)·ocpp_device·S3 사진까지 만듦. 상용·베타 `SPRING_PROFILES_ACTIVE` 는 prod·beta 로 확인 → 실행 안 됨
  - 통합 시험(embedded-postgres)은 `-DopeningIt` 프로필·test scope 라 이미지에 안 들어감. 강화 블럭(table_history) 코드는 남아 있지 않음 확인
- 코드로 본 변경(화면): 검색·필터·엑셀 범위 창, 사진 삭제(기존 PATCH 로 목록에서 뺌, S3 파일은 남음), 입력 임시 저장(sessionStorage — 로그아웃 때 지움), 최근 본 발주(localStorage 번호·이름만, 로그아웃 때 지움), 요청 시간 제한(30초·사진 90초·내려받기 120초), 화면 확대 허용, 첫 화면 로딩 표시, 글꼴 CSS 인라인 `onload`. 새 의존성은 pretendard(글꼴)·vitest·jsdom(시험용)뿐. `dangerouslySetInnerHTML`·`eval` 없음
- PR 본문에 없던 것: 화면 임시 저장·최근 발주 저장소, 확대 허용, 인라인 `onload`, 알파 러너가 QR(table_redirect)·S3 사진까지 만든다는 점
- 결과: **막을 보안 문제 없음**
  1. 낮음: 로그인 제한의 계정 키가 아이디+IP 라, 여러 IP 로 한 계정을 나눠 시도하면 계정 단위 상한이 없음(다른 서비스와 같은 방식). 필요하면 IP 무관 계정 상한(예: 15분 30번) 추가
  2. 낮음: 비밀번호 찾기 아이디 1시간 5번 — 남이 그 아이디로 5번 요청하면 본인도 1시간 재설정 메일을 못 받음(메일 폭탄 방지와 맞바꿈)
  3. 낮음: 제한이 파드 메모리라 파드 수만큼 한도가 늘고 재시작 때 초기화. 항목 2만 개 넘으면 요청마다 전체 정리(O(n))
  4. 낮음(동작): 같은 refresh 로 두 탭이 동시에 갱신하면 늦은 쪽은 1102 → 그 탭이 로그아웃될 수 있음
  5. 참고(부하): 검색은 행마다 regexp_replace·EXISTS 라 인덱스를 못 탐. 차지마스터가 조건 없이 검색하면 table_install 전체 — q 60자·페이지 limit·엑셀 5000 상한 있음
  6. 참고: 비밀번호 재설정 토큰을 성공 전까지 탭의 sessionStorage 에 둠(주소창에서는 지움). 나중에 CSP 를 켜면 인라인 스크립트·`onload` 때문에 `unsafe-inline` 또는 해시 필요
- 반영 순서(본문): opening(서버) 먼저 → opening-fe
- 승인·병합: 2026-12-18 (gh, merge commit, head `c69059a6` 검토본 그대로), 병합 커밋 `33ab667b`
- 배포 태그(하나씩 푸시): `opening-beta-20261218a` → `33ab667b` release success(run 50196853779) 이미지 `opening:prod-33ab667b` / `opening-fe-beta-20261218a` → `33ab667b` release success(run 50196881730) 이미지 `opening-fe:beta-33ab667b`
- kube-infra `e567b70` (main 직접 푸시): sk-beta-gen2 opening prod-e8edb3a7 → prod-33ab667b, opening-fe beta-9b632a0 → beta-33ab667b
  - 옛 베타 opening(e8edb3a7)·상용 opening(ca9f2be3)은 레포 이관(2026-11-19, ev-platform-ng → ev-webservice-ng, 이력 제외) 전 ev-platform-ng 커밋이라 조상 확인 불가 — 이관 시점이 더 뒤라 내용 포함. opening-fe 9b632a0 는 조상 확인됨
- 배포시기: 2026-12-18 베타 반영. 확인 후 상용 결정(opening 서버는 beta 태그 이미지를 상용도 씀)

### PR: ev-webservice-ng #68 (검토만, 코드 기준)
- 브랜치: `partner/partner-final-20261217` (head `865c9ad9`, 커밋 11개), 266개 파일 +18851/-1935, 파트너페이지 서버(partner) + 화면(partner-fe)
- 코드로 본 변경(서버):
  - 직원(차지마스터, access_level 0) 로그인: 매니저가 아니면 같은 이메일·비밀번호로 직원 확인 → 메일 단계 없이 서명 토큰 쿠키 `partner_staff_token`(8시간, 키 = 파트너 비밀값+용도 문자열, 비밀번호 해시 지문 포함, 매 요청 table_member 재확인). `requirePartner` 에서 직원이면 GET·HEAD 외 403 1006. `GET /staff/partners`, `POST /staff/partner`(고른 파트너사를 토큰에 넣음)
  - 메일 링크 로그인: `POST /auth/magic/preview`(상태 안 바꿈) 추가, `POST /auth/magic` 이 링크 연 기기에 세션 발급 — 같은 브라우저면 사용됨(2), 다른 기기면 승인(1)이라 **처음 기기도 폴링으로 세션**을 받음
  - 새 GET 엑셀 9개(ExportController, 모두 `requirePartner`), `/charges/summary`, `/devices/summary`, `/statistics/charges/locations`(366일 상한), daily `location_idx`(남의 충전소 400)
  - 통계 원천 BigQuery → **운영 DB 직접**(`provider: db`, prod·beta yaml) — 읽기 전용 REQUIRES_NEW + `SET LOCAL statement_timeout` 30초 + 파드 메모리 캐시 10분(500개)
  - 고장·통신 필드 제거(응답·엑셀), 충전 상태 숫자 → `charge_state` 문자열
  - IP 판정 XFF 뒤에서 첫 공인 주소, 로그인 횟수 제한은 직원 로그인도 지남(`rateLimiter.hit` 이 먼저)
  - `log-mail-link`(응답 `dev_link`)는 alpha 만 true, beta·prod false 확인. 알파 시험 자료 `@Profile("alpha")`
- 확인된 것: 쿠키 HttpOnly·Secure·SameSite·host-only, SQL `#{}` 바인딩(정렬은 허용목록, 숫자 상수만 문자열), 엑셀 수식 주입 방지, 로그인 `redirect` 는 `/` 시작·`//` 아님만 허용 + pushState 라 외부 이동 불가, 화면 `dangerouslySetInnerHTML`·`eval` 없음
- PR 본문과 다른 점: XlsxReport 주석·본문은 "SXSSF 라 힙 일정"이라 하지만 실제로는 행을 `ArrayList<Object[]>` 에 최대 10만 개 모두 담은 뒤 씀(충전 엑셀은 매퍼 결과 목록 + 보고서 행 두 벌)
- 결과:
  1. 중간(자원): 엑셀 최대 10만 행을 힙에 모두 올림 + 상용 `partner-de.yaml` 에 resources(메모리 제한) 없음 → 여러 파트너가 동시에 큰 엑셀을 받으면 파드 힙·노드 메모리 압박, 같은 노드 다른 서비스 영향 가능. 목록 엑셀은 100행씩 OFFSET 반복(최대 1000번 + 매번 count). master 는 충전 엑셀 상한이 아예 없었으므로 그보다는 나아짐. 권장: 행을 받는 대로 SXSSF 에 쓰기(목록 보관 없앰), 엑셀 동시 실행 수 제한, 파드 메모리 제한·요청 설정
  2. 중간(운영 DB 부하): 대시보드 통계가 BigQuery 에서 상용 RDS 주 DB 직접 집계로 바뀜 — 문장 30초 제한·10분 캐시는 있으나 캐시는 파드별·동시 미스 시 중복 계산, 안심충전은 기간 생략 시 전체 기간. `/charges/summary`·`/charges/export` 는 제한 없음(기간 비우면 전체). 충전·CSMS 와 같은 DB 라 부하 시 다른 서비스 영향. 권장: 읽기 복제본 사용 또는 기간 상한·summary 에도 statement_timeout, 배포 뒤 RDS 느린 쿼리 로그 확인
  3. 중간(인증 설계): 다른 기기에서 링크를 열어 [이 기기에서 로그인]하면 처음 기기도 세션을 받음 → 비밀번호를 아는 공격자가 로그인을 시작하고 피해자가 메일 링크를 누르면 공격자도 로그인됨(예전 '승인'과 같은 위험이지만, 버튼이 '내 로그인'처럼 보여 누르기 쉬워짐). 권장: 다른 기기면 링크 기기만 로그인하고 처음 기기 허용은 요청 IP·기기를 보여 주는 별도 단추로
  4. 판단 필요: 직원은 비밀번호만으로 인터넷에 열린 파트너 사이트에서 모든 파트너사 자료·엑셀(매니저 이름·연락처 포함)을 봄. CM15 도 공개 nginx(IP 제한 없음)·비밀번호만이라 PR 논리와 같은 수준. 직원 토큰은 로그아웃해도 서버에서 끊을 수 없음(쿠키만 지움, 비밀번호 바꾸면 무효)
  5. 낮음: 직원 GET 마다 INFO 로그 1줄
- 반영 순서(본문): partner(서버) → partner-fe. 비호환 필드(`charge_status`→`charge_state` 등)라 화면만 먼저 나가면 안 됨
- 2026-12-18 사용자 결정: 지적 사항을 코멘트로 달고 거절 — `gh pr review 68 --request-changes`(head `865c9ad9`), PR 상태 CHANGES_REQUESTED. 수정 요청 1~3(엑셀 힙·동시 실행, 운영 DB 통계 부하, 다른 기기 링크 로그인 시 처음 기기 세션), 4 직원 로그인 범위 결정 요청, 5 로그. 다시 올라오면 추가 커밋 포함 재검토

### PR: ev-webservice-ng #68 재검토 (head `3eca6ca1`, 865c9ad9 이후 커밋 10개)
- 코드 기준 변경: 메일 링크는 연 브라우저만 로그인(poll 은 상태만), 직원 비밀번호 로그인 제거 → 사내 Google OIDC(Spring Security oauth2-client, PKCE·nonce, 서명 쿠키 인가요청, hd·email_verified·table_manager 1건·access_level 0 회원 1건), 직원 토큰 키 `staff-v2`(예전 세션 무효)·요청마다 manager 생존 확인, 엑셀 전부 DB 커서(fetchSize 500)→SXSSF→스트림, 파드당 동시 3건(1060/429), 스트리밍 중 오류는 JSON 안 붙임
- 이전 지적: 1 엑셀 힙 해결, 3 다른 기기 링크 해결, 4 대부분 해결(토큰은 여전히 8시간 무상태·로그아웃 철회 불가, 전 파트너 조회는 정책), **2 운영 DB 통계·`/charges/summary`·충전 엑셀 statement_timeout 없음 미해결**, **5 `AuthSupport.java:85` 직원 조회 INFO 로그 그대로**
- 새 낮음: 느린 다운로드 3건이 파드 엑셀 자리 점유, SecurityConfig 의 StrictHttpFirewall 이 전체 요청에 적용(`;`·`%2F` URL 400), 알파 Google client secret 이 `application-alpha.yaml` 기본값(master `ci/cm15/alpha/compose.yml` 과 같은 값)
- 배포 전 필요: kube-infra partner-de 에 `google_client_id/secret` 환경변수, 구글 콘솔 리디렉션 URI
- 2026-12-18 사용자 결정: 지적 2·5 는 다음 partner 패치에 반영하라는 코멘트와 함께 승인 → `gh pr review 68 --approve`, `gh pr merge 68 --merge --match-head-commit 3eca6ca1`, 머지 커밋 `b73d9b39`. 2·5 와 알파 Google secret 교체(사용자 수기)는 `03_todo.md` 에 기록
- 베타 태그(하나씩): `partner-beta-20261218a`(run 50233661548, 이미지 `partner:prod-b73d9b39`) → `partner-fe-beta-20261218a`(run 50233706782, 이미지 `partner-fe:beta-b73d9b39`) 모두 success
- 이전 베타 이미지: partner `prod-b6ac1d62` 는 이관 전 ev-platform-ng 커밋(2026-11-12)이라 조상 확인 불가, partner-fe `ce8be1a` 조상 OK
- kube-infra 베타 반영 `1c79f23`(아래 Google SSM 연결과 같은 커밋)

### PR: ev-webservice-ng #69 (검토만, head `5f52c009`)
- 코드 기준 변경: ev-web-app 아이디·소셜·NICE 로그인, PermissionChecker, ev-web-app-ws MemberAccessChecker 의 ACCESS_MEMBER 0~4 → 0~7. 테스트 문구 맞춤(가상계좌 문자)
- 보안: 막을 문제 없음. 로그인 실패 제한(아이디+IP 10/15분, IP 50) 기존 적용, 등급에 따른 추가 권한 없음
- 판단: 설치요원(6) 업무 계정 비밀번호가 회원앱에도 통함(공유 계정이면 결제수단·이력 공유), 요청은 6인데 5·7 도 열림, CM '회원으로 로그인'(Referer 만 확인)도 5~7 허용
- 확인(사용자 질문): 설치자페이지 로그인은 `table_member`(member_id·member_password, level 6 + member_installer_idx)를 봄. `table_installer` 는 업체 정보뿐(비밀번호 없음) → #69 후 같은 계정으로 회원앱 로그인됨
- 2026-12-18 사용자 결정: 승인·머지(`--match-head-commit 5f52c009`), 머지 커밋 `8ade491f`. 설치자 계정 테이블 분리는 `03_todo.md` 요구사항으로
- 베타 태그(하나씩): `ev-web-app-beta-20261218a`(run 50234572177, 이미지 `ev-web-app:prod-8ade491f`) → `ev-web-app-ws-beta-20261218a`(run 50234622072, 이미지 `ev-web-app-ws:prod-8ade491f`) 모두 success
- kube-infra 베타 `ba33d36`(커밋만, 사용자가 확인 후 푸시): ev-web-app `prod-217957aa`(조상 OK) → `prod-8ade491f`, ev-web-app-ws `prod-a3451a98`(이관 전 ev-platform-ng 2026-11-10 커밋, 조상 확인 불가) → `prod-8ade491f`. ws 는 이번이 첫 ev-webservice-ng 이미지라 이관 후 ws 변경이 함께 나감

### PR: ev-webservice-ng #70 (검토만, head `a9e02a53`)
- 코드 기준 변경: opening 직원(access_level 0) 비밀번호 로그인 1116·비밀번호 변경 1117·재설정은 설치요원만, 구글 OIDC 직접 구현(`GoogleOidcClient`: state·nonce·PKCE S256, JWKS RS256·iss·aud·exp·azp), 토큰에 social_type·mgr 클레임(요청·회전마다 google 세션+manager 생존 확인), 직원 이메일 변경 시 세션 종료, 엑셀 커서→SXSSF→스트림, 신청사진 zip 스트리밍, DownloadLimiter 파드당 3(1082/429), 알파 client id·secret 기본값
- 지적:
  1. 중간(배포 순서): kube-infra opening-de(beta·prod)에 google 환경변수 없음 → 배포 즉시 직원 전원 로그인 불가·기존 직원 세션 끊김. ExternalSecret·리디렉션 URI 먼저
  2. 낮음: `AuthSupport.cookies()` 는 같은 이름 쿠키 첫 값(putIfAbsent), libwebauth `AuthenticationFilter:76` 은 마지막 값(put) 검증 → 쿠키 두 개로 미검증 토큰의 mgr 를 읽혀 퇴사자 차단을 access 유효시간(30분)동안 우회
  3. 낮음: 알파 client secret 레포 기본값(CM15 알파와 같은 값)
  4. 낮음: 느린 다운로드 자리 점유, zip 엔트리 이름 `../` 미정제(기존)
- 2026-12-18 사용자 결정: 수정 요청(`gh pr review 70 --request-changes`, head `a9e02a53`, CHANGES_REQUESTED)
  1. 차지마스터는 `table_manager` 기준으로: 지금은 table_manager 확인 뒤 같은 이메일 `table_member` 등급 0 회원으로 세션을 만들고 권한도 member_access_level 0 으로 판정 → manager_idx 직원 세션·권한으로 바꾸고 file_member_idx 등 member_idx 사용처 정리
  2. 쿠키 중복 시 미검증 토큰의 mgr 를 읽는 문제
  - 참고: zip 엔트리 이름은 opening(`FileUploadService.refineFileName`)·home(`ApplicationService.refineFileName`) 업로드가 `/`·`\` 를 `_` 로 바꿔 지금 경로로는 `../` 가 들어오지 않음. 예전 자료·다른 경로 대비로만 권고(낮음)
- 참고: #68 partner 직원 로그인도 같은 구조(table_manager + table_member 등급 0 회원)임 — 머지됨, 필요하면 같은 기준으로 후속 수정

### kube-infra: opening·partner 직원 Google 로그인 SSM 값 연결 (2026-12-18 사용자 요청)
- SSM `/{sk-beta|sk-prod}/app/{opening|partner}/google-client-id`·`google-secret-key` → ExternalSecret `platform-external-secrets` 키 `{app}-google-client-id`·`{app}-google-client-secret` → deployment 환경변수 `google_client_id`·`google_client_secret`
- 리디렉션 URI 는 앱이 `{app}_web_url` 로 만듦(opening(.beta)/partner(.beta).starkoff.co.kr + `/api/{app}/v1/auth/oauth2/callback/google`) — 사용자가 준 콜백 URL 과 일치
- 베타: partner·partner-fe 이미지 b73d9b39 와 함께 kube-infra `1c79f23` 커밋·푸시
- 상용(sk-prod opening-de·partner-de·platform-external-secrets): 수정만, 커밋·푸시 대기
