# 대화이력: Alpha 리소스 점검, deprecated 인프라 정리

---
### 세션 1 (2026-12-02)

**사용자**
> "Alpha 리소스 점검, deprecated 인프라 정리"라는 개발작업을 오늘날짜로 하나 만들어주세요.
>
> 1. 현재 알파서버 top 결과입니다. 메모리가 부족해보이지 않을까요?
> ```
> top - 17:40:04 up 12 days,  7:33,  1 user,  load average: 0.79, 1.39, 1.49
> Tasks: 416 total,   1 running, 414 sleeping,   0 stopped,   1 zombie
> %Cpu(s):  0.0 us,  5.9 sy,  0.0 ni, 91.2 id,  0.0 wa,  0.0 hi,  0.0 si,  2.9 st
> MiB Mem :   7819.8 total,    124.8 free,   6781.6 used,    913.4 buff/cache
> MiB Swap:   2048.0 total,    295.9 free,   1752.1 used.    589.9 avail Mem
> ```
>
> 2. 현재 pgadmin.intra.ng.starkoff.io 가 서비스되는 파드가 어디인가요?
> psql 을 직접 수행할 수 있는 서비스가 돌아가고 있습니다.
> kube-infra 에서 현재 AWS status 를 토대로 찾아주세요. 제 추정은 특정 EC2 에 있고 logsearch 베타/상용 이미지가 쿠버네티스에 있으니 해당 EC2는 종료해도된다는게 가정입니다.

**클로드 질문**
- top 결과는 어느 서버(ev-alpha-ng / 옛 ev-alpha / ev-loki-logsearch)에서 실행한 것인가요?
- EV-INTRA ALB 의 INTRA-GATEWAY 타깃 그룹에 등록된 인스턴스를 확인해 주실 수 있나요? (스냅샷에는 타깃 정보가 없음)

**사용자**
> top은 ev-alpha-ng 에서 실행한 결과입니다.
> 실행결과: (vmstat 1 10, docker stats, ps aux --sort=-rss 결과 붙여넣음. 요지만 기록)
> - vmstat: swpd 217972, free 약 265MB, cache 약 2.28GB, si/so 0(첫 줄 1/2), us+sy 10~35%, wa 0~1, st 0~3
> - docker stats: 컨테이너 40개 합계 약 5.2GB. 큰 것: logsearch-alpha--pgsql 435.6MiB/1GiB, app-kapt-alpha 411.1MiB/768MiB, cm15-alpha-minio 292.7MiB/320MiB, app-cm15-alpha 290.9MiB/384MiB, app-scheduler-alpha 269.1MiB/384MiB, minio 5개 각 203~293MiB/320MiB
> - ps: dockerd RSS 약 390MB, Java 앱 각 230~310MB, minio 프로세스 각 240~270MB

**클로드 질문**
- ev-alpha-ng 인스턴스 타입(현재 8GB)과 증설 예산이 있는지?

**사용자**
> 1. OOM 결과는 표시되지 않음
> 2. MinIO 통합 좋은 제시방향이고 handoff 에 정리합시다.
> 3. 현재 인스턴스는 t3.large 입니다.

- [결정] ev-alpha-ng 메모리 대책은 MinIO 통합으로 진행. 계획은 04_handoff 에 정리.

**사용자**
> 1. (a) 버킷만 비우기, ev-webservice-ng/ci/alpha-s3 로 진행
> 2. pgadmin 은 i-02af6eb2b8dc99408 (ev-loki-logsearch) 인스턴스에서 돌고있습니다.

- [결정] MinIO 통합 후 배포 때 자기 버킷만 비움(a). 공용 MinIO compose 위치는 ev-webservice-ng `ci/alpha-s3`.
- [결정] pgadmin 서버는 ev-loki-logsearch(i-02af6eb2b8dc99408)로 확정(사용자 AWS 조회).
