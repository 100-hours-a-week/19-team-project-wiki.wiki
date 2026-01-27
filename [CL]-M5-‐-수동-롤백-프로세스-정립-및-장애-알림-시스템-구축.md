## 1. 개요

### 1.1 목적

이 문서는 Re-Fit 서비스의 **Backend / Frontend / AI** 세 가지 컴포넌트에 대해, GitHub Actions의 `rollback.yml` 워크플로우와 서버 내 백업 자원을 활용하여 **일관된 수동 롤백 절차**를 정의하는 것을 목적으로 합니다.

- 장애나 SLO 위반 발생 시, 운영자가 **안전하고 예측 가능한 방식**으로 이전 버전으로 되돌릴 수 있도록 합니다.
- BE/FE/AI가 각기 다른 빌드 산출물을 사용하지만, **동일한 롤백 개념과 플로우**로 관리할 수 있도록 합니다.

### 1.2 롤백 범위

#### **대상 서비스**
  - **Backend**: `refit-backend` Spring Boot 애플리케이션
  - **Frontend**: Next.js 기반 웹 프론트엔드
  - **AI**: Re-Fit 연동 AI 서비스 (`ai_app` 기반 Python 서비스)

#### **대상 환경**
  - 단일 EC2 인스턴스 운영
  - Caddy + PM2 기반 프로세스/라우팅 구조

#### **대상 배포 산출물**
  - **Backend**: `refit-backend-0.0.1-SNAPSHOT.jar`
  - **Frontend**: `.next` 빌드 산출물 및 관련 설정(`package.json`, `pnpm-lock.yaml`, `next.config.ts`, `public/`)
  - **AI**: `ai_app` 코드 디렉터리와 Python 패키지(whl) 기반 배포 코드

#### **비포함 항목**
  - 데이터베이스 스키마 및 데이터 롤백
  - 외부 서비스(AI 인퍼런스 서버, Kakao OAuth, 이메일, Redis/Kafka 등)의 설정 및 배포 롤백

---

## 2. 롤백 아키텍처 개요

### 2.1 공통 구성 요소

#### **GitHub Actions 워크플로우 (각 레포 공통)**
  - `ci.yml`
    - 서비스별 빌드, 테스트 및 아티팩트 업로드
  - `cd.yml`
    - 빌드 산출물을 EC2로 배포
    - 배포 전 기존 버전을 **백업 디렉터리**에 보관
  - `rollback.yml`
    - EC2 내에 축적된 백업을 이용해 **수동 롤백** 수행
    - AWS SSM `AWS-RunShellScript`를 사용하여 원격으로 쉘 스크립트 실행

#### **EC2 인스턴스 (공통 인프라)**
  - 기본 루트 경로: `${SERVER_BASE_PATH}`
  - Backend 디렉터리: `${SERVER_BASE_PATH}/app/backend/refit-backend`
  - Frontend 디렉터리: `${SERVER_BASE_PATH}/app/frontend`
  - AI 디렉터리: `${SERVER_BASE_PATH}/app/ai` (`ai_app` 하위에 실제 코드 존재)
  - 공통 백업 디렉터리:
    - Backend: `${SERVER_BASE_PATH}/backups/backend`
    - Frontend: `${SERVER_BASE_PATH}/backups/frontend`
    - AI: `${SERVER_BASE_PATH}/backups/ai`

#### **백업 파일/디렉터리 패턴**
  - **Backend**
    - 배포 시 백업: `backend-YYYYMMDDHHMMSS.jar`
    - 롤백 시 Safety 백업: `safety_before_rollback_YYYYMMDDHHMMSS.jar`
  - **Frontend**
    - 배포 시 백업 디렉터리: `next_YYYYMMDDHHMMSS`
      - 내부에 `.next`, `package.json`, `pnpm-lock.yaml`, `next.config.ts`, `public/` 포함
    - 롤백 시 Safety 백업: `safety_before_rollback_YYYYMMDDHHMMSS/`
  - **AI**
    - 배포 시 코드 스냅샷: `code_YYYYMMDDHHMMSS` (전체 `ai_app` 디렉터리 복사)
    - whl 패키지는 S3 + pip를 통해 다시 설치

#### **실행/라우팅 계층**
  - 프로세스 매니저: `pm2`
    - Backend 프로세스명: `backend`
    - Frontend 프로세스명: `frontend`
    - AI 프로세스명: `ai-service`
  - 프록시/웹 서버: `caddy`
    - BE/FE/AI 업데이트 후, 필요 시 `systemctl reload caddy` 수행

### 2.2 공통 동작 방식 개요

1. **배포(cd.yml)**  
   새 버전 배포 전, 현재 실행 중인 코드/산출물을 서비스별 백업 디렉터리에 보관합니다.
2. **롤백(rollback.yml)**  
   운영자가 GitHub Actions에서 수동으로 `rollback.yml`을 실행합니다.
3. **AWS SSM 실행**  
   GitHub Actions가 AWS SSM을 통해 EC2 인스턴스에 롤백 스크립트를 전달합니다.
4. **백업 기반 교체**  
   EC2 스크립트가 선택된 백업을 이용해 현재 버전을 교체합니다.
5. **PM2 재시작 및 헬스체크**  
   PM2를 통해 서비스를 재시작하고, `HEALTH_CHECK_URL`에 대한 HTTP 200 응답을 기준으로 롤백 성공 여부를 판단합니다.

---

## 3. GitHub Actions 롤백 워크플로우 구조 (공통)

### 3.1 트리거 및 입력 값

- **워크플로우 이름**
  - Backend 레포: `Backend System Rollback`
  - Frontend 레포: `System Rollback`
  - AI 레포: `AI System Rollback`

- **트리거**
  - `workflow_dispatch` (수동 실행)

- **입력 파라미터 (공통)**
  - `mode` (필수, choice)
    - `list`  
      → 백업 목록만 조회 (실제 롤백 수행 없음)
    - `restore`  
      → 지정하거나 자동 선택한 백업으로 롤백 수행
  - `backup_id` (선택, string)
    - Backend 예시: `backend-20260127193434.jar`
    - Frontend 예시: `next_20260127193434`
    - AI 예시: `code_20260127193434`
    - 비워 두면, 서비스별 규칙에 따라 **가장 최신 백업**을 자동 선택합니다.

### 3.2 공통 환경 변수 및 서비스별 경로

각 레포의 `rollback.yml`은 다음 공통 환경 변수를 사용합니다.

| 구분 | 변수명 | 설명 |
|------|--------|------|
| 공통 | `SERVER_BASE_PATH` | 서버 루트 경로 (예: `/home/ubuntu/refit`) |
| 공통 | `EC2_INSTANCE_ID` | 롤백 대상 EC2 인스턴스 ID |
| 공통 | `HEALTH_CHECK_URL` | 롤백 후 상태 검증용 HTTP 엔드포인트 |
| 공통 | `MODE` | `inputs.mode` 값 (`list` / `restore`) |
| 공통 | `BACKUP_ID` | `inputs.backup_id` 값 (또는 빈 문자열) |

서비스별로 스크립트에 전달되는 주요 경로와 이름은 아래와 같습니다.

- Backend
  - 애플리케이션 디렉터리: `${SERVER_BASE_PATH}/app/backend/refit-backend`
  - JAR 경로: `${SERVER_BASE_PATH}/app/backend/refit-backend/build/libs/refit-backend-0.0.1-SNAPSHOT.jar`
  - 백업 디렉터리: `${SERVER_BASE_PATH}/backups/backend`
  - PM2 프로세스명: `backend`

- Frontend
  - 애플리케이션 디렉터리: `${SERVER_BASE_PATH}/app/frontend`
  - 백업 디렉터리: `${SERVER_BASE_PATH}/backups/frontend`
  - PM2 프로세스명: `frontend`

- AI
  - 애플리케이션 디렉터리: `${SERVER_BASE_PATH}/app/ai/ai_app`
  - 백업 디렉터리: `${SERVER_BASE_PATH}/backups/ai`
  - PM2 프로세스명: `ai-service`
  - PM2 설정 파일: `${SERVER_BASE_PATH}/infra/pm2/ecosystem.ai.config.js`

### 3.3 롤백 스크립트 공통 단계

각 서비스의 `rollback.yml`은 AWS SSM `AWS-RunShellScript`를 사용하여 EC2 내에서 거의 동일한 패턴으로 롤백을 수행합니다.  

#### 1. **모드 분기**
   - `mode = list` : 서비스별 백업 디렉터리(backend / frontend / ai)에서 최근 백업 목록만 출력합니다.
   - `mode = restore` : 실제 롤백을 수행합니다.

#### 2. **롤백 대상 백업 선택**
   - `backup_id`가 비어 있으면, 서비스별로 **가장 최신 백업**(Backend: `backend-*.jar`, Frontend: `next_*`, AI: `code_*`)을 자동 선택합니다.
   - `backup_id`를 지정하면 해당 백업만 사용하며, 대상 파일/디렉터리가 없으면 즉시 실패 처리합니다.

#### 3. **현재 상태 Safety 백업**
   - 롤백 적용 전, 현재 실행 중인 버전을 한 번 더 백업하여 **되돌릴 구명보트**를 만들어 둡니다.
   - Backend: 현재 JAR 파일 추가 백업, Frontend: `.next`·`package.json` 등 백업, AI: 현재 코드 디렉터리 스냅샷 백업.

#### 4. **산출물 교체 및 권한 정리**
   - 선택된 백업을 배포 디렉터리에 덮어쓰고, 소유권·권한을 `ubuntu` 기준으로 정리합니다.
   - Backend는 JAR 파일 교체, Frontend는 `.next`/`public` 및 관련 설정 파일 교체, AI는 코드 디렉터리 교체를 중심으로 동작합니다.

#### 5. **PM2 기반 서비스 재시작**
   - 서비스별 PM2 프로세스(`backend`, `frontend`, `ai-service`)를 재시작하거나, 필요 시 삭제 후 다시 시작합니다.
   - AI의 경우 `ecosystem.ai.config.js`를 사용해 production 모드로 재기동합니다.

#### 6. **헬스체크 및 Discord 알림**
   - `HEALTH_CHECK_URL`을 최대 몇 차례 재시도하면서 HTTP 200 응답 여부만 확인합니다.
   - 성공 시 `pm2 save` 후 Discord에 “Rollback Successful”, 실패 시 최근 로그 일부와 함께 “Rollback Failed”를 전송해, 팀이 즉시 인지할 수 있도록 합니다.

---

## 4. 수동 롤백 플로우 (워크플로우 다이어그램)

### 4.1 전체 흐름 (공통)

```mermaid
flowchart TD
    A[운영자 - GitHub Actions 수동 실행] --> B{mode 선택}

    B -->|list| C[백업 목록 조회]
    C --> D[백업 ID 후보 확인]

    B -->|restore| E[backup_id 입력 여부 확인]
    E -->|값 없음| F[최신 백업 자동 선택]
    E -->|값 있음| G[특정 backup_id 선택]

    F --> H[선택된 TARGET_BACKUP 검증]
    G --> H

    H -->|존재하지 않음| H1[백업 없음 오류 반환]
    H1 --> Z[워크플로우 실패]

    H -->|존재함| I[AWS SSM 통해 EC2 롤백 스크립트 실행]
    I --> J[현재 상태 Safety 백업 생성]
    J --> K[선택된 백업으로 교체 및 권한 복구]
    K --> L[PM2 기반 서비스 재시작]
    L --> M[기동 대기 및 Caddy 리로드]
    M --> N{헬스체크 수행}

    N -->|성공| O[pm2 save 및 상태 확인]
    O --> P[Discord 알림 - Rollback Successful]
    P --> Q[워크플로우 성공]

    N -->|연속 실패| R[pm2 logs 출력]
    R --> S[Discord 알림 - Rollback Failed]
    S --> Z[워크플로우 실패]
```

### 4.2 모드별 사용 목적

- **`list` 모드**
  - 실제 롤백 전에, **현 시점에 서버에 존재하는 백업 목록**을 빠르게 확인하기 위한 용도입니다.
  - 특정 시점의 빌드로 되돌릴지 결정하기 전에, 백업 인벤토리를 파악할 수 있습니다.

- **`restore` 모드**
  - 이미 롤백 대상이 결정되었을 때 사용하는 모드입니다.
  - `backup_id`를 지정하면 해당 백업으로 되돌리고, 비워 두면 **서비스별 최신 백업으로 자동 롤백**합니다.

<br>

### 4.3 사용 방법 (Github Actions)

### 1. System Rollback 워크플로우 선택

<img width="1000" height="270" alt="스크린샷 2026-01-27 21 35 11" src="https://github.com/user-attachments/assets/da7fe7fc-b412-4843-9fe1-21640cd98632" />

<br><br>

### 2. 최신 백업 리스트 조회 워크플로우 실행 (list 모드)

<img width="1000" height="500" alt="스크린샷 2026-01-27 20 13 11" src="https://github.com/user-attachments/assets/09e8a8bd-a0f1-4dcd-8b00-d06e7c353a61" />

<br><br>

### 3. 최신 백업 리스트 조회 목록 보러가기 - 완료된 워크플로우 클릭

<img width="1000" height="450" alt="스크린샷 2026-01-27 20 14 30" src="https://github.com/user-attachments/assets/ab0a51f1-2124-413f-8843-ba2c22f1f72a" />

<br><br>

### 3-1. 최신 백업 리스트 조회 목록 보러가기 - 조회된 백업 리스트 이름 확인하여 복사

<img width="1000" height="500" alt="스크린샷 2026-01-27 21 32 25" src="https://github.com/user-attachments/assets/79b17d82-cb6f-42c2-aa75-2079cda3dc65" />

<br><br>

### 4. 수동 롤백 워크플로우 실행 (restore 모드)

<img width="1000" height="544" alt="스크린샷 2026-01-27 20 17 57" src="https://github.com/user-attachments/assets/a5591ebe-90a5-4e9c-8d6b-d3d30891eed2" />

<br><br>

### 5. 디스코드 롤백 작업 상태(완료/실패) 확인

<img width="1000" height="650" alt="스크린샷 2026-01-27 20 49 42" src="https://github.com/user-attachments/assets/c7a87565-590c-418c-9644-72668352c81f" />






---

## 5. 실패 시나리오 및 대응 전략

### 5.1 백업 미존재 또는 잘못된 backup_id

- **증상**
  - `Backup file not found` 또는 `Backup directory not found` 메시지
  - GitHub Actions 로그 상 SSM 명령이 `exit status 1`로 종료
- **가능 원인**
  - 입력한 `backup_id`가 실제 백업 디렉터리/파일 이름과 다름
  - 너무 오래된 백업이 정리되어 삭제된 상태
- **대응 방법**
  1. `mode=list`로 다시 실행하여 실제 존재하는 백업 이름을 확인합니다.
  2. 존재하는 값만 `backup_id`에 입력하여 `restore` 모드로 재수행합니다.
  3. 백업이 전혀 없는 경우, CD 워크플로우를 통해 **안정된 버전으로 재배포**한 뒤 다시 백업을 축적합니다.

### 5.2 PM2 프로세스 기동 실패

- **증상**
  - Backend: `PM2 process not running after reload`  
  - Frontend / AI: `pm2 describe <APP_NAME>` 실패 또는 즉시 종료
- **가능 원인**
  - 롤백 대상으로 선택한 버전의 코드/설정에 오류가 있음
  - 포트 충돌, 환경 변수 누락, 의존성 문제 등으로 애플리케이션이 기동 직후 종료
- **대응 방법**
  1. EC2에 SSH 접속 후 `pm2 status backend|frontend|ai-service` 로 상태를 확인합니다.
  2. `pm2 logs <APP_NAME>` 를 통해 에러 로그를 분석합니다.
  3. 다른 시점의 백업으로 다시 롤백하거나, CD 워크플로우를 통해 **검증된 버전으로 재배포**합니다.

### 5.3 헬스체크 실패

- **증상**
  - `Health check failed after rollback` 메시지와 함께 `pm2 logs` 일부가 출력됩니다.
- **가능 원인**
  - 애플리케이션은 기동했지만, `HEALTH_CHECK_URL` 이 200을 반환하지 않는 상태
    - DB 연결 실패, 외부 의존성 장애, 설정 오류, 마이그레이션 불일치 등
- **대응 방법**
  1. EC2에서 직접 `curl -v "${HEALTH_CHECK_URL}"` 로 응답 상태를 확인합니다.
  2. 애플리케이션 로그를 기반으로 원인을 파악한 뒤, 필요 시 **다른 백업 버전으로 재롤백**합니다.
  3. 외부 의존성 장애인 경우, 장애 해소 후 별도 롤백 없이 자연 복구되는지 모니터링합니다.

### 5.4 SSM 통신 및 IAM 권한 문제

- **증상**
  - `aws ssm send-command` / `get-command-invocation` 호출 오류
  - SSM 명령 상태가 `Cancelled`, `TimedOut`, `Unknown` 등으로 남음
- **가능 원인**
  - EC2 인스턴스의 SSM 에이전트 비정상 동작
  - IAM 권한 부족, 잘못된 AWS 자격 증명
  - 네트워크 문제로 SSM Endpoint에 도달하지 못함
- **대응 방법**
  1. EC2에서 `sudo systemctl status amazon-ssm-agent` 로 상태를 확인합니다.
  2. 필요 시 `sudo systemctl restart amazon-ssm-agent` 로 재시작합니다.
  3. IAM Role 정책과 GitHub Actions에서 사용하는 IAM 자격 증명을 점검한 후, 다시 롤백 워크플로우를 실행합니다.

---

## 6. 모니터링 및 감사 로그

### 6.1 GitHub Actions 레벨

- 각 레포의 `rollback.yml` 실행 이력을 통해 **누가, 언제, 어떤 모드/backup_id로 롤백을 수행했는지** 추적할 수 있습니다.
- 실패한 경우, GitHub Actions 로그에는 AWS SSM 명령 상태, EC2 스크립트의 표준 출력/에러, PM2/헬스체크 결과가 모두 남습니다.

### 6.2 서버(EC2) 레벨

- **백업 인벤토리 관리**
  - `${SERVER_BASE_PATH}/backups/backend`, `${SERVER_BASE_PATH}/backups/frontend`, `${SERVER_BASE_PATH}/backups/ai` 디렉터리의 용량과 파일 수를 주기적으로 점검합니다.
  - 필요 시 7일 이상 지난 백업을 정리하는 등 정책을 수립할 수 있습니다.
- **애플리케이션 로그**
  - `pm2 logs backend|frontend|ai-service` 를 통해 롤백 전/후의 동작을 비교해 볼 수 있습니다.

### 6.3 SLO/SLI와의 연계

- 롤백 이후에는 SLI/SLO 문서에서 정의한 지표(가용성, 오류율, 응답 시간 등)를 활용하여 **롤백 효과**를 검증하는 것이 좋습니다.
- 특히 Backend의 Tier 1 API, Frontend 주요 페이지, AI 핵심 엔드포인트에 대해:
  - 롤백 전/후 5분, 1시간, 24시간 단위의 지표를 비교해 **서비스 품질이 개선되었는지** 확인합니다.
