# 기능요구사항: ev-ocpp-server_부트서버_전환작업

- [접속중 차지프로 대상 선정](#접속중-차지프로-대상-선정)
- [펌웨어 버전별 명령 등록](#펌웨어-버전별-명령-등록)
- [범위 밖 요구사항](#범위-밖-요구사항)

## 접속중 차지프로 대상 선정
### 구현내역
1. table_ocpp_device 의 vendor/model 이 STARKOFF/Charge_Pro 이고, 폐기되지 않은 충전기
2. 이관 제외 충전기(EB002754)는 뺀다. migration_policy.py 와 같은 목록
3. 접속 판정: §0 connected_device_ids 에 넣은 충전기만 대상으로 한다. 목록은 접속 충전기 추출 스크립트로 만든다
   - 목록을 비우면 table_device_status.status_time 35분 이내로 판정한다. 자바서버도 이 값을 갱신해서 서버를 구분하지 못한다
   - 목록에는 있는데 대상이 아닌 충전기(모델이 다르거나, 폐기됐거나, 이관 제외)는 §1 에서 따로 보여준다
4. 충전중 제외: 어떤 커넥터든 status_charge_idx 가 있거나 charge_status 가 -1/-2 이면 제외
5. UpdateFirmware/ChangeConfiguration/Reset 명령이 Waiting/Processing 이면 제외
6. 접속목록을 비운 경우만: ServerURL(ev-csms) 변경명령이 Success 인 적이 있거나, RebootRequired 응답 후 부팅보고가 있으면 이관완료로 보고 제외
7. §2 등록 직전에 충전중 여부와 처리중 명령을 다시 확인한다

### 검증
1. §1 의 동작별 대수, 대상 목록을 운영 관리화면 접속/충전 상태와 대조

## 접속 충전기 추출 스크립트
### 구현내역
1. 로그 형식: `{"log_level": "INFO", "msg": "ON_Heartbeat", "charge_point_id": "...", "time": "YYYY-MM-DDTHH:MM:SSZ", "scenario": "heartbeat", "params": {}}` (log_util.py, log_json_formatter.py, control/report.py)
2. 로그는 매시간 로테이션(TimedRotatingFileHandler, when=h)된다. 그래서 최근 N분(기본 35) 안에 수정된 wsserver.log* 파일을 모두 읽는다
3. 고른 파일 안에서도 "time"(UTC)이 N분 전보다 오래된 줄은 버린다
4. charge_point_id 를 sort -u 로 정리해 출력한다. -s 를 주면 `'TID','TID',...` 한 줄로 출력한다 (§0 ARRAY[ ... ] 안에 붙여넣기)
6. Heartbeat 줄이 없어도 오류 없이 0건으로 끝난다 (grep 무결과 + pipefail 로 조용히 종료되던 문제 수정)
5. 옵션: -d 로그 디렉터리(기본 /opt/ev/log), -m 분, -s

### 검증
1. 임시 로그로 확인: 중복 제거, 2시간 전 줄 제외, ON_Heartbeat 가 아닌 줄 제외, -s 출력 형식, Heartbeat 0건 [세션#1 확인]
2. 운영 EC2 에서 실행한 대수가 python 서버 접속 대수와 비슷한지 확인

## 펌웨어 버전별 명령 등록
### 구현내역
1. 버전 해석: 숫자 3자리 '156' → {1,5,6}, 'v3.0.22' → {3,0,22}. 해석할 수 없으면 건너뛴다
2. 버전 < 1.5.7 → UpdateFirmware(19), location v1.5.7, target_firmware_version '157'
3. 1.5.7 <= 버전 < v3.0.21 → UpdateFirmware(19), location charge_pro/ethernet/v3.0.22, target 'v3.0.22'
4. v3.0.21 <= 버전 <= 최신(v3.0.22) → ChangeConfiguration(3) {"key":"ServerURL","value":"ev-csms.ng.starkoff.io"}
   - v3.0.21 은 v3.0.22 와 거의 같아 업데이트하지 않는다 (§0 migratable_version)
5. 마지막 ServerURL 명령이 Accepted(2) / RebootRequired(-3) 인 충전기 (차지프로는 재부팅해야 새 서버로 접속한다)
   - 접속목록이 있으면 (목록에 있음 = 아직 python 서버에 있음)
     - 그 뒤 Reset Success 없음 → Reset {"type":"Hard"} 등록 (reboot)
   - 목록을 비우면 (table_ocpp_boot 는 python/자바 서버가 함께 써서 서버를 구분하지 못함)
     - Success 이력이 있거나 RebootRequired 후 부팅보고가 있으면 → skip_migrated
     - 그 외 RebootRequired → reboot
   - 목록 유무와 관계없이 이관명령 뒤 Reset 이 Success → 자바서버로 간 것으로 본다 (skip_migrated)
     목록은 최대 35분 전 Heartbeat 까지 포함해서, 재부팅 직후 이관된 충전기도 목록에 남아 있을 수 있다
   - 충전중이거나 처리중인 명령이 있으면 하지 않는다
6. data_request 형식은 boot.py 와 같다. 그래서 이후 부팅보고 때 중복 등록되지 않는다. command_master_idx = 0
7. batch_limit(기본 100) 으로 한 번에 등록할 대수를 제한한다. 순서는 reboot → migrate → update_to_latest → update_to_157

### 검증
1. docker postgres:16 에 최소 스키마를 만들어 전체 파일 실행: reboot/skip_migrated/skip_reset_sent/migrate/update_to_157/update_to_latest/skip_charging 판정과 등록 결과 확인 [세션#1 확인]
   - 접속목록 모드/빈 목록 모드 각각 Accepted·RebootRequired·Reset 성공·Rejected 시나리오 판정 확인 [세션#1 확인]
2. beta 에서 §0~§2 를 실행하고 ROLLBACK 해서 RETURNING 결과를 확인
3. 상용에서 소수(batch_limit 축소)로 COMMIT 한 뒤 §3 으로 명령 상태 추적: Processing → Success, 부팅 후 다음 단계 명령이 자동 등록되는지 확인

## 범위 밖 요구사항
1. python 서버 코드 변경 (python-boot-server-for-legacy-chargers 브랜치에서 진행 중)
2. 134 특수펌웨어 별도 조치 (현재는 boot.py 와 같이 1.5.7 업데이트 대상에 포함)
3. 자바서버(ev-csms) 쪽 수용 확인
