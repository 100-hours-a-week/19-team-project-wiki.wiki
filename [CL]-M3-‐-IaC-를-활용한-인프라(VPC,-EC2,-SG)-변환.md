# 설계 문서

# IaC(Infrastructure as Code) 설계 문서

**프로젝트**: Re-Fit

**작성일**: 2026-01-23

**버전**: 1.0

**작성자**: 클라우드 인프라팀

---

## 1. 개요

### 1.1 문서 목적

본 문서는 Re-Fit 서비스의 인프라 관리에 IaC(Infrastructure as Code)를 도입하기 위한 설계 문서이다. 도입 배경, 도구 선정 근거, 적용 범위, 구현 계획을 정의한다.

### 1.2 현재 인프라 현황

| 항목 | 내용 |
| --- | --- |
| 클라우드 | AWS (단일 리전) |
| 서버 구성 | 단일 EC2 인스턴스 |
| 서비스 구성 | Frontend (Next.js), Backend (Spring Boot), AI (FastAPI) |
| 웹서버 | Caddy (리버스 프록시, SSL 종단) |
| 데이터베이스 | PostgreSQL (동일 인스턴스) |
| 설치 방식 | 직접 설치 (Non-containerized) |
| 배포 방식 | CI/CD 파이프라인 구축 완료 |
| 팀 규모 | 인프라팀 3명 |

### 1.3 서비스 특성

Re-Fit은 AI 기반 이력서 분석 서비스로, 채용 시즌에 트래픽이 급증하는 특성을 가진다.

| 구분 | DAU |
| --- | --- |
| 평시 | 5,000 ~ 8,000 |
| 채용 시즌 | 30,000 ~ 50,000 |

---

## 2. IaC 도입 배경

### 2.1 도입 동기

**선제적 학습 및 준비**

현재 단일 인스턴스로 운영 중이나, 트래픽 버스트 대응을 위한 인프라 확장이 예정되어 있다. 인프라 확장 시점에 IaC 도구 학습과 인프라 구축을 동시에 진행하면 리스크가 크므로, 규모가 작은 현재 시점에 먼저 도입하여 팀 역량을 확보한다.

**현재 관리 방식의 한계**

| 문제점 | 설명 |
| --- | --- |
| 변경 추적 불가 | 콘솔/SSH를 통한 수동 변경은 이력이 남지 않음 |
| 재현성 부재 | 서버 재구성 시 동일한 환경 보장 어려움 |
| 협업 한계 | 인프라 변경에 대한 코드 리뷰 프로세스 부재 |
| 문서화 부담 | 수동 작업은 별도 문서화가 필요하나 관리 어려움 |

### 2.2 도입 목적

1. 인프라 상태를 코드로 정의하여 버전 관리
2. 변경 이력 추적 및 롤백 가능한 구조 확보
3. 환경 재현성 보장 (재해 복구, 환경 복제)
4. 향후 인프라 확장 시 효율적인 관리 기반 마련
5. 팀 협업을 위한 PR 기반 워크플로우 구축

---

## 3. 기대 효과

### 3.1 정량적 효과

| 항목 | 현재 (수동) | 도입 후 (IaC) |
| --- | --- | --- |
| 서버 셋업 시간 | 2~4시간 | 30분 이내 |
| 설정 변경 오류율 | 측정 불가 | 코드 리뷰로 사전 검증 |
| 환경 복제 | 불가능 | 변수만 변경하여 즉시 가능 |
| 변경 이력 | CloudTrail (맥락 없음) | Git 커밋 (의도 포함) |

### 3.2 정성적 효과

**운영 안정성 향상**: 멱등성 보장으로 동일한 코드 실행 시 동일한 결과를 얻을 수 있다. 설정 드리프트를 감지하고 원복할 수 있다.

**협업 효율화**: PR 기반 인프라 변경으로 코드 리뷰가 가능해진다. 팀원 온보딩 시 코드만으로 인프라 구조 파악이 가능하다.

**확장 준비**: Auto Scaling Group, 멀티 AZ 구성 등 향후 확장 시 동일한 도구와 패턴으로 대응할 수 있다.

---

## 4. 도구 비교 및 선정

### 4.1 IaC 도구 분류

IaC 도구는 크게 두 영역으로 나뉜다.

| 영역 | 설명 | 대표 도구 |
| --- | --- | --- |
| 인프라 프로비저닝 | 클라우드 리소스 생성/관리 | Terraform, CloudFormation, Pulumi |
| 구성 관리 | 서버 내부 설정/패키지 관리 | Ansible, Chef, Puppet |

### 4.2 인프라 프로비저닝 도구 비교

| 기준 | Terraform | CloudFormation | Pulumi |
| --- | --- | --- | --- |
| 클라우드 지원 | 멀티 클라우드 | AWS 전용 | 멀티 클라우드 |
| 언어 | HCL (선언적) | YAML/JSON | TypeScript/Python 등 |
| 학습 곡선 | 중간 | 낮음 | 높음 |
| 상태 관리 | 상태 파일 (S3 저장 가능) | AWS 관리형 | Pulumi Cloud 또는 자체 관리 |
| 기존 리소스 import | 지원 (import 블록) | 제한적 지원 | 지원 |
| 커뮤니티/생태계 | 매우 활발 | AWS 문서 중심 | 성장 중 |
| 모듈 재사용 | Terraform Registry | StackSets | 패키지 매니저 활용 |

**선정: Terraform**

선정 근거는 다음과 같다.

- 향후 멀티 클라우드 또는 서드파티 서비스(Cloudflare, Datadog 등) 통합 가능성 대비
- 활발한 커뮤니티로 문제 해결 리소스 풍부
- HCL이 인프라 의도를 명확히 표현하여 코드 리뷰에 유리
- 기존 EC2 인스턴스를 `terraform import`로 상태에 반영 가능
- 팀 규모(3명)에 적합한 복잡도

### 4.3 구성 관리 도구 비교

| 기준 | Ansible | Chef | Puppet |
| --- | --- | --- | --- |
| 아키텍처 | Agentless (SSH) | Agent 기반 | Agent 기반 |
| 언어 | YAML (선언적) | Ruby DSL | Puppet DSL |
| 학습 곡선 | 낮음 | 높음 | 중간 |
| 초기 설정 | 최소 (SSH만 필요) | 복잡 (Chef Server) | 복잡 (Puppet Master) |
| 실행 방식 | Push | Pull | Pull |
| 적합 규모 | 소~중규모 | 대규모 | 대규모 |

**선정: Ansible**

선정 근거는 다음과 같다.

- Agentless 구조로 서버에 추가 설치 불필요
- YAML 기반으로 학습 곡선이 낮음
- 단일 서버부터 시작하여 점진적 확장에 적합
- 직접 설치 기반 환경의 패키지/설정 관리에 강점
- Terraform과의 연동이 자연스러움 (output → inventory)

### 4.4 최종 도구 조합

```
┌─────────────────────────────────────────────────────────┐
│                      IaC 도구 구성                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   [Terraform]                    [Ansible]              │
│   인프라 프로비저닝                구성 관리               │
│                                                         │
│   • VPC, Subnet                  • 패키지 설치           │
│   • Security Group               • 런타임 설치           │
│   • EC2 인스턴스                   (Node, JDK, Python)   │
│   • S3 버킷                      • Caddy 설치/설정       │
│   • IAM Role/Policy              • PostgreSQL 설치/설정  │
│   • (향후) RDS, ALB, ASG         • 환경 변수 설정        │
│                                  • 서비스 구동           │
│                                                         │
│            Terraform output ──▶ Ansible inventory       │
│                                                         │
└─────────────────────────────────────────────────────────┘

```

---

## 5. 적용 범위

### 5.1 Phase 1: 현재 인프라 코드화 (Terraform)

| 리소스 | 설명 | 우선순위 |
| --- | --- | --- |
| VPC | 기본 네트워크 | 높음 |
| Subnet | 퍼블릭/프라이빗 서브넷 | 높음 |
| Internet Gateway | 외부 통신용 | 높음 |
| Security Group | 인바운드/아웃바운드 규칙 | 높음 |
| EC2 Instance | 메인 서버 (기존 import) | 높음 |
| Elastic IP | 고정 IP | 높음 |
| S3 Bucket | Terraform 상태 저장용 | 높음 |
| DynamoDB Table | 상태 잠금용 | 높음 |

### 5.2 Phase 2: 서버 구성 코드화 (Ansible)

| 구성 요소 | 작업 내용 | 우선순위 |
| --- | --- | --- |
| 기본 패키지 | git, curl, htop 등 설치 | 높음 |
| Node.js | Next.js 런타임 | 높음 |
| JDK | Spring Boot 런타임 | 높음 |
| Python | FastAPI 런타임 | 높음 |
| Caddy | 설치 및 Caddyfile 설정 | 높음 |
| PostgreSQL | 설치, 초기 설정, 사용자 생성 | 높음 |
| 환경 변수 | 각 서비스별 환경 설정 | 중간 |
| 시스템 설정 | 방화벽, 사용자, SSH 키 | 중간 |

### 5.3 Phase 3: 확장 인프라 (향후)

| 리소스 | 시점 | 비고 |
| --- | --- | --- |
| RDS | DB 분리 시 | PostgreSQL 마이그레이션 |
| ALB | 로드밸런싱 필요 시 | Caddy SSL 종단 이관 |
| Auto Scaling Group | 트래픽 버스트 대응 시 | 채용 시즌 대비 |
| 멀티 AZ 구성 | 고가용성 필요 시 | 장애 대응 |

---

## 6. 디렉토리 구조

```
infra/
├── README.md                    # 전체 구조 및 사용법 설명
│
├── terraform/
│   ├── environments/
│   │   ├── prod/                # 프로덕션 환경
│   │   │   ├── main.tf
│   │   │   ├── variables.tf
│   │   │   ├── outputs.tf
│   │   │   ├── terraform.tfvars
│   │   │   └── backend.tf
│   │   └── dev/                 # (향후) 개발 환경
│   │
│   └── modules/                 # 재사용 가능한 모듈
│       ├── vpc/
│       ├── ec2/
│       └── security-group/
│
├── ansible/
│   ├── inventory/
│   │   ├── prod.yml             # 프로덕션 인벤토리
│   │   └── dev.yml              # (향후) 개발 인벤토리
│   │
│   ├── playbooks/
│   │   ├── site.yml             # 전체 설정 플레이북
│   │   ├── setup-base.yml       # 기본 패키지
│   │   └── setup-services.yml   # 서비스별 설정
│   │
│   ├── roles/
│   │   ├── common/              # 공통 설정
│   │   ├── nodejs/              # Node.js 설치
│   │   ├── java/                # JDK 설치
│   │   ├── python/              # Python 설치
│   │   ├── caddy/               # Caddy 설치/설정
│   │   └── postgresql/          # PostgreSQL 설치/설정
│   │
│   └── group_vars/
│       └── all.yml              # 전역 변수
│
└── scripts/
    ├── init-terraform.sh        # Terraform 초기화
    └── generate-inventory.sh    # Terraform → Ansible 인벤토리 생성

```

---

## 7. 상태 관리 전략

### 7.1 Terraform 상태 관리

원격 백엔드를 사용하여 팀 협업과 상태 보호를 보장한다.

| 구성 요소 | 용도 |
| --- | --- |
| S3 Bucket | 상태 파일 저장 |
| DynamoDB Table | 동시 실행 방지를 위한 상태 잠금 |
| 버저닝 | S3 버저닝으로 상태 파일 이력 보관 |
| 암호화 | S3 서버 사이드 암호화 적용 |

```hcl
# backend.tf 예시
terraform {
  backend "s3" {
    bucket         = "refit-terraform-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "refit-terraform-locks"
    encrypt        = true
  }
}

```

### 7.2 코드 저장소 전략

| 항목 | 방안 |
| --- | --- |
| 저장소 | 기존 서비스 저장소 내 `infra/` 디렉토리 또는 별도 저장소 |
| 브랜치 전략 | main (프로덕션), feature/* (작업) |
| 변경 프로세스 | PR 생성 → 코드 리뷰 → `terraform plan` 확인 → 머지 → 적용 |

---

## 8. 학습 및 적용 로드맵

### 8.1 Phase 1: Terraform 도입 (2주)

| 주차 | 목표 | 산출물 |
| --- | --- | --- |
| 1주차 | Terraform 기초 학습 | HCL 문법, 상태 관리 이해 |
| 1주차 | S3 백엔드 구성 | 상태 저장용 S3, DynamoDB 생성 |
| 2주차 | 기존 리소스 import | VPC, Subnet, SG, EC2 코드화 |
| 2주차 | 모듈화 | 재사용 가능한 모듈 구조 정립 |

### 8.2 Phase 2: Ansible 도입 (2주)

| 주차 | 목표 | 산출물 |
| --- | --- | --- |
| 3주차 | Ansible 기초 학습 | 인벤토리, 플레이북, 롤 이해 |
| 3주차 | 기본 롤 작성 | common, nodejs, java, python 롤 |
| 4주차 | 서비스 롤 작성 | caddy, postgresql 롤 |
| 4주차 | Terraform 연동 | output → inventory 자동화 |

### 8.3 Phase 3: 통합 및 안정화 (1주)

| 주차 | 목표 | 산출물 |
| --- | --- | --- |
| 5주차 | 전체 플로우 테스트 | 신규 인스턴스 자동 프로비저닝 검증 |
| 5주차 | 문서화 | README, 운영 가이드 작성 |
| 5주차 | 팀 공유 | 전체 팀 대상 사용법 공유 |

---

## 9. 위험 요소 및 대응 방안

| 위험 요소 | 영향도 | 대응 방안 |
| --- | --- | --- |
| Terraform 상태 파일 손실 | 높음 | S3 버저닝, 정기 백업 |
| 상태 파일 충돌 | 중간 | DynamoDB 잠금, 작업 전 커뮤니케이션 |
| 기존 리소스 import 실패 | 중간 | 테스트 환경에서 먼저 검증 |
| 학습 곡선으로 인한 일정 지연 | 중간 | 버퍼 기간 확보, 단계별 목표 설정 |
| 수동 변경으로 인한 드리프트 | 중간 | 콘솔 직접 수정 금지 정책, 정기 드리프트 감지 |

---

## 10. 성공 기준

### 10.1 도입 완료 기준

- [ ]  현재 운영 중인 모든 AWS 리소스가 Terraform 코드로 정의됨
- [ ]  서버 내부 구성이 Ansible 플레이북으로 재현 가능함
- [ ]  신규 EC2 인스턴스를 코드만으로 완전히 프로비저닝 가능함
- [ ]  모든 인프라 변경이 PR 기반으로 진행됨
- [ ]  팀 전원이 IaC 코드를 이해하고 수정할 수 있음

### 10.2 장기 성공 지표

| 지표 | 목표 |
| --- | --- |
| 인프라 변경 리드 타임 | PR 생성부터 적용까지 1일 이내 |
| 환경 복제 시간 | 동일 환경 생성 30분 이내 |
| 설정 드리프트 | 월 0건 |
| 수동 콘솔 변경 | 월 0건 |

---

## 11. 참고 자료

### 11.1 공식 문서

- Terraform AWS Provider: https://registry.terraform.io/providers/hashicorp/aws/latest/docs
- Ansible Documentation: https://docs.ansible.com/
- Terraform Best Practices: https://www.terraform-best-practices.com/

### 11.2 학습 자료

- Terraform Up & Running (책)
- Ansible for DevOps (책)
- HashiCorp Learn: https://learn.hashicorp.com/terraform

---

## 부록 A: 용어 정의

| 용어 | 정의 |
| --- | --- |
| IaC | Infrastructure as Code. 인프라를 코드로 정의하고 관리하는 방식 |
| HCL | HashiCorp Configuration Language. Terraform에서 사용하는 선언적 언어 |
| 프로비저닝 | 클라우드 리소스를 생성하고 설정하는 과정 |
| 구성 관리 | 서버 내부의 소프트웨어와 설정을 관리하는 과정 |
| 상태 파일 | Terraform이 관리하는 인프라의 현재 상태를 저장하는 파일 |
| 멱등성 | 동일한 작업을 여러 번 수행해도 결과가 같은 성질 |
| 드리프트 | 코드로 정의된 상태와 실제 인프라 상태의 불일치 |

---

## 부록 B: 변경 이력

| 버전 | 날짜 | 작성자 | 변경 내용 |
| --- | --- | --- | --- |
| 1.0 | 2026-01-23 | 클라우드 인프라팀 | 최초 작성 |