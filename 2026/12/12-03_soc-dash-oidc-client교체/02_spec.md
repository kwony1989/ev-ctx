# 기능요구사항: soc-dash ALB OIDC client ID 교체

- [규칙 대상 확인 오판 수정](#규칙-대상-확인-오판-수정)
- [client ID 교체](#client-id-교체)
- [범위 밖 요구사항](#범위-밖-요구사항)

## 규칙 대상 확인 오판 수정
### 구현내역
1. describe-rules 쿼리를 `Actions[?Type=='forward'].TargetGroupArn | [0]` 로 변경(위치 Actions[-1] 가정 제거).
2. Priority·TG·ClientId·Types 를 read 로 나눠 TG 를 정확히 비교.

### 검증
1. jmespath 로 작업 순서가 forward,authenticate-oidc 인 샘플에서 TG·ClientId 가 바르게 나옴을 확인.
2. `bash -n infra/aws/stage0.sh`.

## client ID 교체
### 구현내역
1. 기존 authenticate-oidc 의 ClientId 가 인자와 다르면 secret 을 입력받아 modify-rule 로 [authenticate-oidc, forward] 를 다시 씀.
2. OIDC_RENEW=1 이면 같은 client 라도 다시 씀(secret 교체용).

### 검증
1. CloudShell 에서 `bash infra/aws/stage0.sh route soc-dash <새 client ID>` → "규칙 변경: ... client 구 → 신" 출력, describe-rules 로 ClientId 확인.
2. 같은 인자로 재실행 시 "규칙 있음" 만 출력.

## 범위 밖 요구사항
1. logsearch-route.sh 의 client 교체.
2. master 의 같은 버그(static-hub·wiki) 별도 반영.
