# 남은과제: Alpha 리소스 점검, deprecated 인프라 정리

- [1. 현재 상태](#1-현재-상태-한-줄-요약)
- [2. 미해결 질문](#2-미해결-질문--사용자-확인이-필요한-사항)
- [3. 다음에 할 일](#3-다음에-할-일-우선순위-순)
- [4. 변경된 파일 목록](#4-변경된-파일-목록--아직-커밋-안-된-변경)
- [5. 실행·검증 방법](#5-실행검증-방법-명령어)
- [6. 주의사항](#6-주의사항-건드리면-안-되는-것-실패했던-시도)

## 1. 현재 상태 (한 줄 요약)
MinIO 5개 → 공용 1개(`alpha-s3`) 통합을 ev-webservice-ng 에 구현해 `alpha/infra-release` 에 커밋·master 병합·push 함. 서버에 공용 MinIO `alpha-minio` 는 떠 있고(healthy, 버킷 5개), PR 병합·5개 프로젝트 compose 설치까지 끝남. **다섯 프로젝트 재배포는 다른 작업과 묶여 있어 각 담당자 배포를 기다리는 중**이라 옛 MinIO 5개도 아직 돎(2026-12-11). pgadmin 은 ev-loki-logsearch(i-02af6eb2b8dc99408)로 확정되었고, beta·prod logsearch DB 도 같은 서버라 종료하면 안 됨.

## 2. 미해결 질문 / 사용자 확인이 필요한 사항
- PR 생성·병합 시점(두 레포 `alpha/infra-release` 에 push 만 함).
- beta·prod logsearch DB·pgadmin 을 계속 ev-loki-logsearch 에 둘지, 다른 곳(EKS, RDS)으로 옮길지.
- 옛 ev-alpha(i-0c560ac22a56dffb6) 정리 시점(webhook-receiver 를 먼저 끄거나 옮겨야 함).

## 3. 다음에 할 일 (우선순위 순)
### 3-1. MinIO 통합 반영 (ev-webservice-ng)
결정: 배포 때 **자기 버킷만 비움**, 공용 compose 는 `ci/alpha-s3/alpha/compose.yml`.

바뀐 구성:

| 프로젝트 | 예전 컨테이너 (지워짐) | 버킷 (그대로) | 새 endpoint |
|---|---|---|---|
| cm15 | cm15-alpha-minio (31700) | cm15-alpha-bucket | http://alpha-s3:9000 |
| ev-web-app | ev-web-app-alpha-minio (32370) | ev-web-app-alpha-bucket | http://alpha-s3:9000 |
| home | home-alpha-minio (32700, 별칭 home-s3) | home-alpha-bucket | http://alpha-s3:9000 |
| partner | partner-alpha-minio (32470) | partner-alpha-bucket | http://alpha-s3:9000 |
| opening | opening-alpha-minio (32170) | opening-alpha-bucket | http://alpha-s3:9000 |

- 각 compose 에 1회성 `s3-reset` 서비스를 넣음: 공용 MinIO 에 버킷이 없으면 만들고 내용을 비운 뒤 끝남. app 은 이것이 성공해야 뜸.
- 공용 MinIO: `alpha-minio`, 네트워크 `alpha-s3`, named volume, `restart: unless-stopped`, 512m, 호스트 포트 없음.

남은 순서:
1. PR 병합 (2026-12-11 커밋·push 완료: ev-webservice-ng `02e80a61`+병합 `0d96fcaf`, ev-platform-ng `56bb7710`+병합 `6850e91a`).
   - master 병합 때 compose 5개가 충돌함: master 가 12-07 에 DB 를 통합 testdb(`testdb_default`)로 바꿔서. master 쪽을 기준으로 MinIO 통합만 다시 적용함(앱 네트워크 `[default, testdb, alpha-s3]`).
2. CloudShell(ev-webservice-ng, 병합 후 master): (2026-12-11 모두 완료)
   ```bash
   bash infra/alpha/install.sh compose alpha-s3
   bash infra/alpha/install.sh up alpha-s3          # 네트워크 alpha-s3 생성, alpha-minio healthy 확인
   for p in ev-web-app home cm15 partner opening; do bash infra/alpha/install.sh compose $p || break; done
   ```
   - **compose 를 설치한 뒤 재배포 전까지** 서버 파일과 실행 중 컨테이너가 다름. 지금 이 상태로 대기 중: 누가 어느 프로젝트를 배포하든 그 프로젝트는 공용 MinIO 로 바뀌고 자기 버킷이 비워짐.
   - 대기 중에는 `alpha-minio` 를 내리지 말 것(내려 있으면 그 배포가 `s3-reset` 에서 실패).
3. 다섯 프로젝트 재배포(태그 push) — **대기: 다른 작업과 묶여 있어 각 담당자가 배포할 때 반영.** **ev-web-app 을 먼저**(home·ev-web-app-ws 가 그 네트워크·DB 를 씀). 재배포하면 옛 `*-alpha-minio` 는 `--remove-orphans` 로 지워짐.
4. 확인(5장) 후 ctx 와 02_spec 검증 결과 기록.

### 3-2. 그 밖에
1. t3.large CPU 크레딧 확인(us+sy 10~35%, 기준선 30% 근처): CloudWatch `CPUCreditBalance`, `CPUSurplusCreditsCharged`.
2. ev-loki-logsearch 정리 방향 결정(남길 것: beta·prod logsearch DB·mcp·web·web-gre, intra-gateway, pgadmin).
3. 옛 ev-alpha 의 실제 컨테이너 목록 확보 → webhook-receiver 정리 → 중지 → 1주 관찰 → 백업 → 종료.

## 4. 변경된 파일 목록 / 아직 커밋 안 된 변경
- ev-webservice-ng (`alpha/infra-release`, push 완료): 신규 `ci/alpha-s3/alpha/compose.yml`, 수정 `ci/{cm15,ev-web-app,home,partner,opening}/alpha/compose.yml`, `infra/alpha/README.md`
  - 이 작업과 무관한 미추적 파일 `ci/wiki/`, `tag-remove-unused-tags.bat` 는 건드리지 않음
- ev-platform-ng (`alpha/infra-release`, push 완료): 수정 `doc/alpha/00_alpha_init.md`
- ctx/2026/12/12-02_alpha-리소스점검-deprecated-인프라정리/* (이 갱신분은 커밋 안 함)

## 5. 실행·검증 방법 (명령어)
```bash
# 로컬 문법 확인 (각 폴더에 빈 .env 가 있어야 함)
IMAGE_TAG=x REGISTRY=r docker compose -f ci/{project}/alpha/compose.yml config --quiet

# 서버 (ev-alpha-ng, Session Manager)
free -m
sudo docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}' | grep -i -E 'minio|s3'
sudo docker ps -a --filter name=s3-reset --format '{{.Names}} {{.Status}}'   # Exited (0) 이어야 함
sudo docker run --rm --network alpha-s3 -e MC_HOST_s3=http://alpha-minio-key:alpha-minio-secret@alpha-s3:9000 --entrypoint mc bitnamilegacy/minio:latest ls s3   # 버킷 5개
sudo dmesg -T | grep -i -E 'oom|killed process'
```
- 앱별 확인: cm15 펌웨어 업로드·목록·삭제, 회원웹 첨부, home·partner·opening 파일 업로드.
- 그 밖에는 02_spec.md 의 각 "검증" 항목 참조.

## 6. 주의사항: 건드리면 안 되는 것, 실패했던 시도
- MinIO 를 통합하면 한 컨테이너가 멈출 때 5개 서비스의 파일 기능이 함께 멈춤. `restart: unless-stopped` 와 healthcheck 를 둘 것.
- `alpha-s3` 를 `docker compose down` 하면 네트워크가 사라져 다섯 프로젝트를 다시 배포할 수 없음. 내렸다면 `install.sh up alpha-s3`.
- 공용 MinIO 의 메모리 상한을 너무 낮게 잡지 말 것(옛 ev-alpha 에서 192MB 상한이 빠듯해 320MB 로 올린 이력, opening compose 주석).
- cm15 `AmazonFirmwareFileService.ALPHA_MINIO_PUBLIC_BASE`(http://alpha.starkoff.io:31700)는 이미 동작하지 않는 링크임. 통합 작업에서 고치지 않음(범위 밖).
- ev-loki-logsearch(i-02af6eb2b8dc99408, 172.31.46.234, pgadmin 도 여기)를 종료하거나 중지하면 sk-prod·sk-beta-gen2 의 fluent-bit pgsql 출력이 실패함(S3 출력은 계속됨).
- aws-diff 스냅샷(최신 2026-10-26)에는 ev-alpha-ng 와 타깃 그룹 등록 정보가 없음. 현재 상태는 AWS 에서 직접 조회해야 함.
- pgadmin 은 psql 수준으로 DB 에 접근할 수 있으므로 옮기더라도 Cognito 인증 없이 열지 말 것.
