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
