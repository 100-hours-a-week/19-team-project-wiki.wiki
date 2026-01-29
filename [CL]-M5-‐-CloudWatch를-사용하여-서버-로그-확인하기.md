# AWS CloudWatch 로그 모니터링 구축 문서

해당 문서는 **IAM 권한 설정**부터 **ARM64 환경**의 로그 관리 과정을 다룹니다.

<br>

## 1단계: IAM 역할(Role) 생성 및 EC2 연결 (Pre-requisite)

에이전트가 AWS 서비스에 접근할 수 있도록 권한을 부여하는 가장 첫 번째 단계입니다.

### 1. IAM 역할 생성

- **AWS 콘솔 > IAM > 역할 > 역할 생성**을 클릭합니다.
- **신뢰할 수 있는 엔터티 유형**: AWS 서비스
- **서비스 또는 유스케이스**: EC2를 선택하고 다음으로 넘어갑니다.

### 2. 정책 연결

- 권한 추가 화면의 검색창에 `CloudWatchAgentServerPolicy`를 입력하고 체크합니다.
    
    > 이 정책은 로그 업로드, 지표 전송 등 에이전트 구동에 필요한 최소 권한을 담고 있습니다.
    > 
- 역할 이름(예: `EC2-CloudWatch-Role`)을 정하고 **역할 생성**을 완료합니다.

### 3. EC2 인스턴스에 역할 할당

- **EC2 콘솔**에서 해당 인스턴스를 선택합니다.
- 작업(Actions) > 보안(Security) > IAM 역할 수정(Modify IAM Role)으로 이동합니다.
- 방금 만든 역할을 선택하고 **역할 업데이트**를 클릭합니다.

---

## 2단계: CloudWatch Agent 설치 (ARM64)

Ubuntu 기본 저장소에는 에이전트가 없으므로 전용 패키지를 다운로드합니다.

```bash
# 1. ARM64 전용 설치 파일 다운로드
wget https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/arm64/latest/amazon-cloudwatch-agent.deb

# 2. 패키지 설치
sudo dpkg -i -E ./amazon-cloudwatch-agent.deb

# 3. 설치 결과 확인
dpkg -l | grep amazon-cloudwatch-agent
```

---

## 3단계: 에이전트 설정 파일 작성

수집할 지표(메모리, 디스크)와 PM2 로그 경로를 정의합니다.

- **설정 파일 위치**: `/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json`

```bash
# 각 서비스별 로그 경로 확인 예시
pm2 info [서비스명] | grep "out log path"
pm2 info [서비스명] | grep "error log path"
```

```json
{
  "agent": {
    "metrics_collection_interval": 60,
    "run_as_user": "root"
  },
  "metrics": {
    "metrics_collected": {
      "mem": { "measurement": ["mem_used_percent"] },
      "disk": { "resources": ["/"], "measurement": ["disk_used_percent"] }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/home/ubuntu/refit/logs/frontend/out.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "FE-Output"
          },
          {
            "file_path": "/home/ubuntu/refit/logs/frontend/error.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "FE-Error"
          },
          {
            "file_path": "/home/ubuntu/.pm2/logs/backend-out.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "BE-Output"
          },
          {
            "file_path": "/home/ubuntu/.pm2/logs/backend-error.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "BE-Error"
          },
          {
            "file_path": "/home/ubuntu/refit/logs/ai/out.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "AI-Output"
          },
          {
            "file_path": "/home/ubuntu/refit/logs/ai/error.log",
            "log_group_name": "PM2-Service-Logs",
            "log_stream_name": "AI-Error"
          }
        ]
      }
    }
  }
}
```

---

## 4단계: 에이전트 구동 및 상태 확인

작성한 설정을 적용하고 에이전트가 IAM 권한을 사용하여 데이터를 보내는지 확인합니다.

```bash
# 설정 적용 및 에이전트 시작
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:/opt/aws/amazon-cloudwatch-agent/etc/amazon-cloudwatch-agent.json

# 에이전트 상태 확인
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

---

## 5단계: 모니터링 대시보드 및 알림 확인

- **CloudWatch Logs**: 콘솔의 '로그 그룹' 메뉴에서 `PM2-Service-Logs`가 생성되었는지 확인합니다.