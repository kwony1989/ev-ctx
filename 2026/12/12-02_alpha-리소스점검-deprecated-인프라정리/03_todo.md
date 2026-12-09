# 진행내역: Alpha 리소스 점검, deprecated 인프라 정리
## 할 일 목록
- [x] pgadmin.intra 경로 추적(ALB EV-INTRA → INTRA-GATEWAY → intra-gateway → pgadmin 컨테이너) [세션#1, 2026-12-02]
- [x] beta·prod logsearch 가 EKS 가 아닌 EC2(ev-loki-logsearch)에 있음을 확인 [세션#1, 2026-12-02]
- [x] top 결과 1차 판단(메모리 여유 부족, swap 85%) [세션#1, 2026-12-02]
- [x] top 실행 서버 확정(ev-alpha-ng) 및 vmstat·docker stats 측정 [세션#1, 2026-12-02]
- [x] ev-alpha-ng OOM 이력 확인(없음) [세션#1, 2026-12-02]
- [x] 메모리 대책 결정: MinIO 통합 [세션#1, 2026-12-02]
- [x] MinIO 통합 계획 확정(버킷만 비우기, ci/alpha-s3) [세션#1, 2026-12-02]
- [x] MinIO 통합 구현(ev-webservice-ng compose 5개 + 공용 MinIO compose, 문서) 및 로컬 시험 [세션#1, 2026-12-02]
- [ ] MinIO 통합 커밋·PR (ev-webservice-ng, ev-platform-ng 문서)
- [ ] 서버 반영: install.sh compose/up alpha-s3 → 5개 프로젝트 compose 설치 → 재배포 → 메모리 확인
- [ ] t3.large CPU 크레딧 확인(CPUCreditBalance, CPUSurplusCreditsCharged)
- [x] INTRA-GATEWAY 타깃 그룹 등록 인스턴스 확인: ev-loki-logsearch(i-02af6eb2b8dc99408) [세션#1, 2026-12-02]
- [ ] 옛 ev-alpha, ev-loki-logsearch 의 실제 컨테이너 목록 확보
- [ ] 남길 것(beta·prod logsearch DB·web·mcp, pgadmin) 옮길 곳 결정
- [ ] ev-alpha webhook-receiver 정리 여부 확인
- [ ] 정리 대상 EC2 중지 → 1주 관찰 → 백업 → 종료
- [ ] 연관 리소스 정리(EIP, SG, 타깃 그룹 EV-INTRA(LB 미연결), Route53)
- [ ] kube-infra doc 갱신
