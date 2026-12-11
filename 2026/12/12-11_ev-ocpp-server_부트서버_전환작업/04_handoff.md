# 남은과제: ev-ocpp-server_부트서버_전환작업

- [1. 현재 상태 (한 줄 요약)](#1-현재-상태-한-줄-요약)
- [2. 미해결 질문 / 사용자 확인이 필요한 사항](#2-미해결-질문--사용자-확인이-필요한-사항)
- [3. 다음에 할 일 (우선순위 순)](#3-다음에-할-일-우선순위-순)
- [4. 변경된 파일 목록 / 아직 커밋 안 된 변경](#4-변경된-파일-목록--아직-커밋-안-된-변경)
- [5. 실행·검증 방법 (명령어)](#5-실행검증-방법-명령어)
- [6. 주의사항: 건드리면 안 되는 것, 실패했던 시도](#6-주의사항-건드리면-안-되는-것-실패했던-시도)

## 1. 현재 상태 (한 줄 요약)
devops SQL/스크립트, reboot 재등록, v3.0.21 이관을 커밋했다(e95e7ba8, e53eff1c, 24659524, push 안 함). DB 와 운영 EC2 에서는 아직 실행하지 않았다.

## 2. 미해결 질문 / 사용자 확인이 필요한 사항
- 접속 판정은 wsserver.log 로 뽑은 목록(connected_device_ids)을 쓴다. 목록을 비우면 status_time 35분 이내로 대신 판정하는데, 이 경우 어느 서버에 붙어 있는지는 구분하지 못한다
- 운영 EC2 로그 경로가 /opt/ev/log 인지 (Makefile 의 tail 경로 기준으로 정했다)
- 1.5.7 자체는 "최신으로 업데이트" 대상으로 처리했다 (boot.py 와 동일)
- 접속목록은 실행 직전에 뽑아야 한다. 목록을 뽑은 뒤(최대 35분 전) 이관된 충전기도 목록에 남아 reboot 로 판정될 수 있다 (Reset 성공 이력이 있으면 skip_migrated)
- python 서버는 RebootRequired 응답 시 Reset 을 자동등록해야 한다(notification.py). EE000531 처럼 Reset 없이 남은 원인을 확인해야 한다 (배포 버전 확인 등)
- python boot.py 는 v3.0.22 일 때만 이관명령을 등록한다. v3.0.21 충전기는 재부팅해도 자동 이관명령이 생기지 않으므로 SQL 로만 이관된다
- 134 특수펌웨어를 1.5.7 업데이트 대상에서 뺄지

## 3. 다음에 할 일 (우선순위 순)
1. ev-platform-ng devops/ev-ocpp-server-charge-pro-migration 브랜치 push (요청 시)
2. beta 검증 → 상용 소량 실행 → §3 모니터링

## 4. 변경된 파일 목록 / 아직 커밋 안 된 변경
- ev-platform-ng:devops/ev-ocpp-server-charge-pro-migration 커밋 e95e7ba8, e53eff1c, 24659524 (push 안 함)
  - sql/public/devops/20261211_ev-ocpp-server_charge_pro_migration.sql
  - sql/public/devops/20261211_ev-ocpp-server_connected_charge_points.sh (+x)
- ctx: 2026/12/12-11_ev-ocpp-server_부트서버_전환작업/* (신규, git add)

## 5. 실행·검증 방법 (명령어)
```
# python 서버 EC2
./20261211_ev-ocpp-server_connected_charge_points.sh        # 목록
./20261211_ev-ocpp-server_connected_charge_points.sh -s     # 'TID','TID',... → §0 ARRAY[ ... ] 안에 붙여넣기

psql -h {host} -U {user} -d {db} -X
\i sql/public/devops/20261211_ev-ocpp-server_charge_pro_migration.sql   -- 또는 §0, §1 만 붙여넣기
-- §2 는 BEGIN 후 RETURNING 결과를 확인하고 COMMIT / ROLLBACK
```

## 6. 주의사항: 건드리면 안 되는 것, 실패했던 시도
- 1.5.7 업데이트는 FirmwareStatusNotification 이 오지 않는다. 그래서 UpdateFirmware 명령 상태로 성공 여부를 판단하지 않는다
  - 접속 중이면 python 폴러가 전달 20분 뒤 Timeout(-6) 으로 바꾼다 (notification.py)
  - 그 전에 157 로 부팅보고가 오면 boot.py 가 Success 로 닫고 최신 업데이트를 등록한다
  - 성공 여부는 table_ocpp_device.ocpp_firmware_version 으로 본다
- §0 의 버전/location/ServerURL 값은 ev-server-ocpp control/boot.py 상수와 반드시 같아야 한다. 다르면 부팅보고 때 중복명령/실패처리가 생긴다
- EB002754 는 이관 제외 (migration_policy.py)
- ev-platform-ng 로컬 작업폴더는 alpha/infra-release 에 사용자 미커밋 변경(doc/alpha/00_alpha_init.md)이 있다. 브랜치를 전환할 때는 이 파일만 stash 했다가 원래 브랜치로 돌아와서 pop 한다
- 파일 전체를 -f 로 실행하면 §2 가 BEGIN 상태로 끝난다. 절 단위로 실행할 것
