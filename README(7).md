# 시스템 관제 자동화 스크립트 개발 과제 수행 내역서

> 이 README는 제출용 요구사항 수행 내역서입니다.  
> 실제 실행 결과는 각 항목의 `결과 증거` 칸에 직접 붙여넣으세요.

---

## 1. 최종 결과물

### 제출 파일

- `README.md`
- `monitor.sh`

### 보너스 수행 시 추가 제출 가능 파일

- `report.sh`
- `log_retention.sh`

---

## 2. 과제 목표

Linux 서버 운영 환경에서 다음 항목을 직접 구성하고 설명할 수 있도록 한다.

- SSH 포트 변경 및 root 원격 접속 차단
- 방화벽을 이용한 허용 포트 제한
- 역할 기반 계정/그룹 구성
- 디렉토리 권한 및 ACL 설정
- 환경 변수 기반 애플리케이션 실행
- Bash 기반 시스템 관제 자동화
- `cron`을 이용한 주기적 실행
- `monitor.log` 누적 기록 및 로그 용량 관리
- 보너스: `report.sh` 요약 리포트 생성
- 보너스: 시간 기반 로그 보존 정책 구현

---

## 3. 실습 환경

```text
운영체제:
실습 환경:
컨테이너/VM 이름:
Ubuntu 버전:
작성자:
제출일:
```

---

## 4. 기능 요구 사항 수행 내역

---

## 4-1. SSH 설정

### 수행 내용

- SSH 접속 포트를 `20022`로 변경
- root 원격 접속 차단

### 사용 명령어

```bash
grep -E '^(Port|PermitRootLogin)' /etc/ssh/sshd_config
ss -tulnp | grep ':20022'
```

### 결과 증거

```text

```

### 설명

기본 SSH 포트인 `22`번은 공격자가 가장 먼저 스캔하는 포트이므로 포트를 변경하면 무작위 공격 노출을 줄일 수 있다.  
또한 root 직접 접속을 차단하면 관리자 계정이 바로 탈취되는 위험을 줄일 수 있다.

---

## 4-2. 방화벽 설정

### 수행 내용

- UFW 활성화
- `20022/tcp` 허용
- `15034/tcp` 허용
- 그 외 inbound 기본 차단

### 사용 명령어

```bash
ufw status verbose
```

### 결과 증거

```text

```

### 설명

서버는 필요한 포트만 외부에 열어야 한다.  
이 과제에서는 SSH 접속용 `20022/tcp`와 앱 접속용 `15034/tcp`만 허용한다.

---

## 4-3. 계정 및 그룹 구성

### 생성 계정

- `agent-admin`
- `agent-dev`
- `agent-test`

### 생성 그룹

- `agent-common`
- `agent-core`

### 권한 정책

```text
agent-common: agent-admin, agent-dev, agent-test
agent-core  : agent-admin, agent-dev
```

### 사용 명령어

```bash
id agent-admin
id agent-dev
id agent-test
getent group agent-common
getent group agent-core
```

### 결과 증거

```text

```

### 설명

`agent-common`은 일반 공유 디렉토리 접근용 그룹이고, `agent-core`는 민감한 파일과 로그에 접근 가능한 운영 그룹이다.  
이를 통해 개발/운영/테스트 계정의 권한을 분리한다.

---

## 4-4. 디렉토리 및 권한 구성

### 디렉토리 구조

```text
/home/agent-admin/agent-app
/home/agent-admin/agent-app/upload_files
/home/agent-admin/agent-app/api_keys
/var/log/agent-app
```

### 권한 정책

- `upload_files`: `agent-common` 그룹 읽기/쓰기 가능
- `api_keys`: `agent-core` 그룹만 읽기/쓰기 가능
- `/var/log/agent-app`: `agent-core` 그룹만 읽기/쓰기 가능
- `monitor.sh`: 소유자 `agent-dev`, 그룹 `agent-core`, 권한 `750`

### 사용 명령어

```bash
ls -ld /home/agent-admin/agent-app
ls -ld /home/agent-admin/agent-app/upload_files
ls -ld /home/agent-admin/agent-app/api_keys
ls -ld /var/log/agent-app
ls -l /home/agent-admin/agent-app/bin/monitor.sh

getfacl /home/agent-admin/agent-app/upload_files
getfacl /home/agent-admin/agent-app/api_keys
getfacl /var/log/agent-app
```

### 결과 증거

```text

```

### 설명

공유 파일 디렉토리와 보안 파일 디렉토리를 분리하여 최소 권한 원칙을 적용했다.  
`agent-test`는 `agent-common`에는 포함되지만 `agent-core`에는 포함되지 않으므로 `api_keys`와 로그 디렉토리에 접근하지 못한다.

---

## 4-5. 애플리케이션 실행 환경 구성

### 환경 변수

```text
AGENT_HOME=/home/agent-admin/agent-app
AGENT_PORT=15034
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys/t_secret.key
AGENT_LOG_DIR=/var/log/agent-app
```

### 키 파일

```text
/home/agent-admin/agent-app/api_keys/t_secret.key
```

키 파일 내용:

```text
agent_api_key_test
```

### 실행 명령어

```bash
sudo -iu agent-admin /home/agent-admin/agent-app/bin/run_agent.sh
```

### 성공 기준

- Boot Sequence 5단계 모두 `[OK]`
- `Agent READY` 출력
- `0.0.0.0:15034` LISTEN 상태

### 결과 증거: Boot Sequence

```text

```

### 결과 증거: 포트 확인

```bash
ss -tulnp | grep ':15034'
```

```text

```

### 설명

앱 실행에 필요한 경로와 포트를 환경 변수로 고정하면 실행 환경이 명확해지고, 다른 계정이나 경로에서 실행했을 때 발생하는 오류를 줄일 수 있다.

---

## 4-6. monitor.sh 구현 및 실행 확인

### 파일 위치

```text
/home/agent-admin/agent-app/bin/monitor.sh
```

### 권한

```text
소유자: agent-dev
그룹: agent-core
권한: 750
실행 계정: agent-admin
```

### 구현 기능

- `agent_app.py` 프로세스 실행 여부 확인
- TCP `15034` 포트 LISTEN 확인
- UFW 또는 firewalld 활성화 상태 확인
- CPU 사용률 수집
- MEM 사용률 수집
- Root partition DISK 사용률 수집
- 임계값 초과 시 `[WARNING]` 출력
- `/var/log/agent-app/monitor.log`에 지정 포맷으로 기록
- `monitor.log` 10MB 초과 시 최대 10개 파일 유지

### 실행 명령어

```bash
sudo -u agent-admin /home/agent-admin/agent-app/bin/monitor.sh
```

### 결과 증거

```text

```

### 설명

프로세스와 포트 확인은 앱 서비스가 실제로 동작하는지 판단하는 핵심 조건이다.  
따라서 실패 시 `exit 1`로 종료한다.  
반면 방화벽 비활성화나 리소스 임계값 초과는 즉시 앱 종료 상태는 아니므로 경고만 출력한다.

---

## 4-7. monitor.log 누적 기록 확인

### 로그 파일

```text
/var/log/agent-app/monitor.log
```

### 로그 포맷

```text
[YYYY-MM-DD HH:MM:SS] PID:... CPU:..% MEM:..% DISK_USED:..%
```

### 확인 명령어

```bash
tail -n 5 /var/log/agent-app/monitor.log
```

### 결과 증거

```text

```

### 설명

장애 발생 시 이전 상태를 추적하려면 로그가 누적되어야 한다.  
`monitor.log`는 시간, PID, CPU, MEM, DISK 사용률을 기록하여 원인 분석 자료로 활용할 수 있다.

---

## 4-8. cron 자동 실행 확인

### 등록 내용

```text
* * * * * /home/agent-admin/agent-app/bin/monitor.sh >/dev/null 2>&1
```

### 확인 명령어

```bash
crontab -u agent-admin -l
wc -l /var/log/agent-app/monitor.log
sleep 70
wc -l /var/log/agent-app/monitor.log
tail -n 5 /var/log/agent-app/monitor.log
```

### 결과 증거

```text

```

### 설명

`cron`을 사용하면 운영자가 직접 명령어를 실행하지 않아도 정해진 주기로 시스템 상태를 자동 수집할 수 있다.  
이 과제에서는 매분 `monitor.sh`가 실행되도록 설정했다.

---

## 4-9. monitor.log 용량 관리

### 수행 내용

- `monitor.log`가 10MB 이상이면 로그 회전 수행
- 최대 10개 파일 유지

### 확인 명령어

```bash
ls -lh /var/log/agent-app/
```

### 결과 증거

```text

```

### 설명

로그가 무제한으로 증가하면 디스크가 가득 차서 장애가 발생할 수 있다.  
따라서 용량 기준으로 로그를 회전하고 보존 개수를 제한한다.

---

## 5. 보너스 과제 1: report.sh 요약 리포트

### 파일 위치

```text
/home/agent-admin/agent-app/bin/report.sh
```

### 수행 내용

`monitor.log`를 분석해 다음 항목을 출력한다.

- CPU 평균/최대/최소
- MEM 평균/최대/최소
- DISK 평균/최대/최소
- 샘플 수

### 실행 명령어

```bash
sudo -u agent-admin /home/agent-admin/agent-app/bin/report.sh
```

### 시간 구간 지정 실행

```bash
sudo -u agent-admin /home/agent-admin/agent-app/bin/report.sh "YYYY-MM-DD HH:MM:SS" "YYYY-MM-DD HH:MM:SS"
```

### 결과 증거

```text

```

### 설명

`report.sh`는 누적된 로그를 요약하여 시스템 상태의 평균과 최대/최소 값을 빠르게 확인하기 위한 스크립트다.

---

## 6. 보너스 과제 2: 시간 기반 로그 보존 정책

### 파일 위치

```text
/home/agent-admin/agent-app/bin/log_retention.sh
```

### 수행 내용

- 7일 이상 지난 `.log` 파일 압축
- 압축 파일을 `/var/log/monitor/agent-app/archive/`로 이동
- 30일 이상 지난 `.gz` 아카이브 삭제
- 대상 파일이 없어도 안전하게 종료

### 실행 명령어

```bash
sudo /home/agent-admin/agent-app/bin/log_retention.sh
```

### 결과 증거

```text

```

### 설명

시간 기반 로그 보존 정책은 오래된 로그를 압축하거나 삭제하여 디스크 사용량을 관리하는 방식이다.  
운영 환경에서는 로그가 계속 쌓이므로 보존 기간과 삭제 기준이 필요하다.

---

## 7. 문제 해결 및 트러블슈팅

### 발생 문제 1

```text

```

### 원인

```text

```

### 해결 방법

```text

```

---

### 발생 문제 2

```text

```

### 원인

```text

```

### 해결 방법

```text

```

---

## 8. 최종 제출 체크리스트

- [ ] SSH 포트 `20022` 변경 확인
- [ ] root 원격 접속 차단 확인
- [ ] UFW/firewalld 활성화 확인
- [ ] `20022/tcp`, `15034/tcp` 허용 확인
- [ ] `agent-admin`, `agent-dev`, `agent-test` 계정 생성 확인
- [ ] `agent-common`, `agent-core` 그룹 구성 확인
- [ ] `upload_files`, `api_keys`, `/var/log/agent-app` 권한 확인
- [ ] 앱 Boot Sequence 5단계 `[OK]` 확인
- [ ] `Agent READY` 출력 확인
- [ ] `15034` 포트 LISTEN 확인
- [ ] `monitor.sh` 수동 실행 확인
- [ ] `/var/log/agent-app/monitor.log` 누적 확인
- [ ] `cron` 매분 자동 실행 확인
- [ ] `monitor.log` 용량 관리 정책 확인
- [ ] 보너스 `report.sh` 실행 확인
- [ ] 보너스 `log_retention.sh` 실행 확인

---

## 9. 제출 파일 목록

```text
README.md
monitor.sh
```

보너스까지 제출하는 경우:

```text
report.sh
log_retention.sh
```
