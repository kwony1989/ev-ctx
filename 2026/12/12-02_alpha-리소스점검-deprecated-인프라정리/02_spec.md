# 기능요구사항: Alpha 리소스 점검, deprecated 인프라 정리

- [알파서버 메모리 점검](#알파서버-메모리-점검)
- [pgadmin 및 옛 EC2 정리](#pgadmin-및-옛-ec2-정리)
- [범위 밖 요구사항](#범위-밖-요구사항)

## 알파서버 메모리 점검
### 구현내역
1. 2026-12-02 17:40 top: 전체 7.8GB, 사용 6.8GB, 쓸 수 있는 메모리 590MB(7.5%), swap 2GB 중 1.75GB(85%) 사용.
2. 같은 시점 CPU idle 91%, iowait 0%, load 0.8 → 지금 당장 swap 때문에 느려지는 상태는 아님. 다만 여유가 거의 없어 컨테이너 하나만 늘어도 OOM 위험이 있음.
3. steal 2.9% → T 계열 burstable 인스턴스일 가능성이 있음(CPU 크레딧 확인 필요).
4. 결정 전 확인할 것: 대상 서버, 컨테이너별 사용량, 실제 swap in/out 발생 여부.
5. (세션1 측정) 대상 서버는 **ev-alpha-ng**. vmstat 10초 동안 si/so 0 → swap 을 넣었다 뺐다 하는 상태가 아님. swap 사용량은 top 때 1.75GB → 지금 213MB 로 줄어 있음(그 사이 무언가 메모리를 놓음, 원인 미확인).
6. 컨테이너 40개 합계 약 5.2GB + dockerd 약 0.4GB + OS·page cache. 구성:
   - Java 앱 12개 약 2.9GB (대부분 상한 384MB 에 230~290MB, 빠듯함)
   - **MinIO 5개 약 1.16GB** (cm15·ev-web-app·home·partner·opening 각 1개, 상한 320MB 에 200~293MB. cm15-minio 91%)
   - PostgreSQL 9개 약 0.71GB (이 중 logsearch-alpha--pgsql 436MB, 2026-12-01 추가)
   - 기타(fe nginx, wiki, static-hub, logsearch web/mcp/fluent-bit, redis) 약 0.4GB
7. 컨테이너 mem_limit 합계 11.9GB > 실제 메모리 7.8GB → 모두 상한까지 차면 커널 OOM 이 컨테이너 상한보다 먼저 동작함.
8. 판단: **지금은 버티는 상태지만 여유가 없음.** 2026-12-01 logsearch-alpha(약 0.6GB) 추가로 여유가 줄었고, 알파 서비스가 하나 더 늘면 부족해짐.
9. 줄일 수 있는 후보(효과 큰 순):
   - MinIO 5개 → 1개로 합치고 서비스별 버킷만 나눔: 약 0.9GB 절약. compose 5개(ev-webservice-ng `ci/{cm15,ev-web-app,home,partner,opening}/alpha/compose.yml`)와 앱 S3 엔드포인트 변경 필요.
   - Java 알파 컨테이너에 `-XX:MaxRAMPercentage`, `-XX:+UseSerialGC`, `-XX:TieredStopAtLevel=1`, `-Xss512k` 적용: 앱당 50~100MB 절약 예상(측정 필요).
   - logsearch-alpha--pgsql 의 shared_buffers·work_mem 축소.
   - 또는 인스턴스를 16GB 로 증설(가장 간단, 비용 증가).
10. (세션1) OOM 이력 없음(dmesg, OOMKilled 모두 결과 없음). 인스턴스는 **t3.large**(2 vCPU, 8GB, burstable).
    - t3.large 기준 CPU 사용률은 30%. vmstat us+sy 가 10~35% 라 기준선 근처 → CloudWatch `CPUCreditBalance`, `CPUSurplusCreditsCharged` 확인 필요(unlimited 모드면 추가 요금).
11. [결정] MinIO 통합으로 진행. 증설(t3.xlarge, 16GB)은 통합 후에도 부족할 때 검토.

### 검증
4. 조치 후 `free -m` 의 available 이 1.5GB 이상, `vmstat 1 60` si/so 0 유지.
5. `dmesg -T | grep -i -E 'oom|killed process'` 와 `docker inspect -f '{{.Name}} {{.State.OOMKilled}}' $(docker ps -q)` 로 OOM 이력 확인.

### 검증
1. `vmstat 1 10` 의 si/so 열이 계속 0보다 크면 swap 때문에 느려지는 중(증설 필요).
2. `sudo docker stats --no-stream --format 'table {{.Name}}\t{{.MemUsage}}' | sort -k2 -h` 로 컨테이너별 사용량 확인.
3. `ps aux --sort=-rss | head -15`, `free -m`, `ps -eo stat,pid,ppid,cmd | grep '^Z'`(좀비 1개의 부모 확인).

## pgadmin 및 옛 EC2 정리
### 구현내역
1. 경로(kube-infra 기준): `pgadmin.intra.ng.starkoff.io` → ALB **EV-INTRA**(Cognito 인증, 규칙 우선순위 10 `/*`) → 타깃 그룹 **INTRA-GATEWAY**(:58888, instance 타입) → EC2 의 nginx 컨테이너 `intra-gateway`(`kube-infra/intra-gateway/build-context/nginx.template`) → `localhost:58080` → Docker 컨테이너 **`logsearch--pgadmin--alpha`**(dpage/pgadmin4, `kube-infra/logsearch/pgsql/alpha/pgadmin.mk`).
   - 쿠버네티스 파드가 아니라 **EC2 위의 Docker 컨테이너**임. sk-beta-gen2·sk-prod 매니페스트에 pgadmin·logsearch 리소스는 없음.
2. 같은 EC2 에 있는 것: `logsearch--pgsql15--alpha`(:55432, beta·prod 로그 DB), `logsearch--mcp--alpha`(:58090), `logsearch--web--alpha`(:58091, logsearch.intra), `logsearch--web-gre--alpha`(:58092, gre-logsearch.ng).
3. **beta·prod logsearch 는 EKS 에 있지 않음.** EKS 에는 fluent-bit 만 있고, 로그는 EC2 의 DB 로 들어감.
   - sk-prod fluent-bit → `logsearch-prod.ng.internal.starkoff.io:55432` → `172.31.46.234`(aws-diff 1020 기록) = EIP `ev-alpha-loki` 의 사설 IP = 인스턴스 `i-02af6eb2b8dc99408` **ev-loki-logsearch**.
   - sk-beta-gen2 fluent-bit → `logsearch-beta.ng.internal.starkoff.io`(같은 서버일 가능성 높음, 확인 필요).
   - ev-platform-ng `ci/logsearch` 는 알파 전용 logsearch(ev-alpha-ng, log.alpha.ng)이며 beta·prod 용과 별개.
4. 결론: 이 EC2 를 종료하면 beta·prod 로그 수집(fluent-bit pgsql 출력)과 logsearch.intra / gre-logsearch 화면이 멈춤. **사용자 가정(종료해도 됨)은 현재 상태로는 성립하지 않음.**
5. (확정, 사용자 AWS 조회) pgadmin 은 **ev-loki-logsearch(i-02af6eb2b8dc99408)** 에서 돎. ev-platform-ng `doc/05_alpha-beta-log.md`(2026-01-20)에 옛 알파 `172.31.37.72` 로 적힌 목록은 예전 상태.
6. 옛 ev-alpha(i-0c560ac22a56dffb6)는 정리 후보: 알파가 ev-alpha-ng 로 옮겨짐(2026-11-26 옛 알파 설정 삭제). 다만 ev-platform-ng `infra/README.md` 에 "webhook 이 옛 알파 ev-alpha 에서 빌드·실행" 기록이 있어 webhook-receiver 를 먼저 끄거나 옮겨야 함.

### 검증
1. pgadmin 이 도는 인스턴스: `aws elbv2 describe-target-health --target-group-arn arn:aws:elasticloadbalancing:ap-northeast-2:641525751754:targetgroup/INTRA-GATEWAY/43935587063c94a2`
2. 내부 DNS 확인: `aws route53 list-resource-record-sets` 에서 `logsearch-beta`·`logsearch-prod.ng.internal` 레코드 값.
3. 각 옛 EC2 에서 `sudo docker ps --format '{{.Names}}\t{{.Ports}}'` 로 실제 컨테이너 목록 확보.
4. 종료 전: 인스턴스 **중지** 후 1주간 beta·prod 로그 수집, 알림, 접속 이상이 없는지 관찰 → AMI/스냅샷 백업 → 종료.

## MinIO 통합 (ev-alpha-ng)
### 구현내역
1. 지금: ev-webservice-ng `ci/{cm15,ev-web-app,home,partner,opening}/alpha/compose.yml` 이 각자 MinIO(`bitnamilegacy/minio`, 320m)를 띄움. 계정 같음(alpha-minio-key), 버킷만 다름. 배포할 때마다 MinIO 도 새로 만들어 데이터가 초기화됨.
2. 목표: 알파 공용 MinIO 1개 + 서비스별 버킷 5개.
3. [결정] 배포 때 자기 버킷만 비움. 공용 compose 는 ev-webservice-ng `ci/alpha-s3/alpha/compose.yml`.
4. (세션1 구현, 커밋 전) 공용 MinIO: 컨테이너 `alpha-minio`, 네트워크 `alpha-s3`(별칭 alpha-s3), named volume, `restart: unless-stopped`, 512m, healthcheck `/minio/health/live`, 호스트 포트 없음.
5. (세션1 구현) 프로젝트 5개: `s3` 서비스 삭제 → 1회성 `s3-reset`(같은 이미지의 `mc`, `MC_HOST_s3` 환경변수로 접속, `mc mb --ignore-existing` 후 `mc rm --recursive --force`), app 은 `s3-reset` 완료 후 기동(`service_completed_successfully`), app 을 `alpha-s3` 네트워크에 연결, `aws_s3_endpoint: http://alpha-s3:9000`. 버킷 이름·계정은 그대로라 앱 코드 변경 없음.
   - 옛 MinIO 컨테이너(`*-alpha-minio`)는 다음 배포 때 deploy.sh 의 `--remove-orphans` 로 지워짐.
   - home 의 `home-s3` 별칭은 필요 없어져 없앰.
6. 문서: ev-webservice-ng `infra/alpha/README.md`, ev-platform-ng `doc/alpha/00_alpha_init.md`, 각 compose 머리 주석.

### 검증
1. 각 앱에서 첨부·펌웨어 업로드·목록·삭제가 되는지.
2. `docker stats` 에서 MinIO 합계 1.16GB → 약 0.3GB, `free -m` available 증가 확인.
3. (세션1, 로컬 Docker 24.0.7 / compose v2.23.3, 서버는 v2.32.4) 시험용 compose 로 확인함:
   - `bitnamilegacy/minio` 이미지에 `mc`(/opt/bitnami/minio-client/bin/mc)와 `curl` 있음.
   - 버킷이 없을 때: 만들고 비움 → app 기동, `up --wait` 종료코드 0.
   - 객체가 있을 때: 객체 2개 삭제 후 app 기동, 다른 버킷은 그대로.
   - 공용 MinIO 를 멈춘 상태: `s3-reset` exit 1 → `up --wait` 종료코드 1(배포 실패로 드러남).
   - 공용 MinIO 하나의 idle 메모리 204MiB.
   - 5개 compose 모두 `docker compose config` 통과.
4. (세션2, 2026-12-11 ev-alpha-ng) 공용 MinIO 기동 확인:
   - `alpha-minio` Up (healthy), 네트워크 `alpha-s3`(bridge) 있음.
   - `mc ls s3`: cm15·ev-web-app·home·opening·partner `-alpha-bucket` 5개(02:27:11 UTC 생성, 비어 있음).
   - 옛 MinIO 5개(`cm15/ev-web-app/home/partner/opening-alpha-minio`)는 아직 실행 중 → 각 프로젝트 재배포 전이라 정상. 재배포하면 지워짐.
5. (세션2, 2026-12-11) PR 병합, 5개 프로젝트 compose 서버 설치 완료(사용자). 알파 재배포는 다른 작업과 묶여 있어 각 담당자 배포 때 반영됨.

## 범위 밖 요구사항
1. 알파 전용 logsearch(ev-alpha-ng, log.alpha.ng) 구조 변경.
2. beta·prod logsearch 를 EKS 로 옮기는 작업 자체(필요하면 별도 개발작업으로 분리).
