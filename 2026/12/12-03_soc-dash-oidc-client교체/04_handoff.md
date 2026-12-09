# 남은과제: soc-dash ALB OIDC client ID 교체

- [1. 현재 상태](#1-현재-상태-한-줄-요약)
- [2. 미해결 질문](#2-미해결-질문--사용자-확인이-필요한-사항)
- [3. 다음에 할 일](#3-다음에-할-일-우선순위-순)
- [4. 변경된 파일](#4-변경된-파일-목록--아직-커밋-안-된-변경)
- [5. 실행·검증 방법](#5-실행검증-방법-명령어)
- [6. 주의사항](#6-주의사항-건드리면-안-되는-것-실패했던-시도)

## 1. 현재 상태 (한 줄 요약)
stage0.sh 수정 완료(미커밋), ALB 규칙 교체는 사용자가 CloudShell 에서 실행 필요.
## 2. 미해결 질문 / 사용자 확인이 필요한 사항
- 구 client(...t6cno7c...) 를 쓰는 static-hub·wiki·logsearch 규칙도 바꿀지.
## 3. 다음에 할 일 (우선순위 순)
1. CloudShell 에서 브랜치 받아 route soc-dash 실행.
2. 새 client 의 리디렉션 URI https://soc-dash.alpha.ng.starkoff.io/oauth2/idpresponse 확인.
3. 요청 시 커밋·푸시, master 반영 여부 결정.
## 4. 변경된 파일 목록 / 아직 커밋 안 된 변경
- D:\git\ev-platform-ng-battery-kafka (worktree, 브랜치 soc/pr/battery-kafka): infra/aws/stage0.sh
## 5. 실행·검증 방법 (명령어)
- `bash infra/aws/stage0.sh route soc-dash 740506184971-md9sbghjea9k57fpgqnh80cdl2hhm9ke.apps.googleusercontent.com`
- `OIDC_RENEW=1 bash infra/aws/stage0.sh route soc-dash <client ID>` (secret 만 교체)
## 6. 주의사항: 건드리면 안 되는 것, 실패했던 시도
- D:\git\ev-platform-ng 본 체크아웃은 alpha/infra-release 에 미커밋 변경이 있어 건드리지 않고 worktree 를 사용.
