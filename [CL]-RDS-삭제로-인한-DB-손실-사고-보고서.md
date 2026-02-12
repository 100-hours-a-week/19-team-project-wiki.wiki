#### RDS 삭제로 인한 DB 손실 사고에 대해 해당 사건 보고서 입니다.

**작성일:** 2026-02-11 09:30  
**사고 일시:** 2026-02-10 15:56 KST (06:56 UTC)  
**대상 리소스:** **RDS 인스턴스** (ap-northeast-2)  

<br>

## 1. 요약

**Terraform 실행 중 V1 Production RDS 인스턴스가 삭제**되었고,  
**최종 스냅샷 미생성** 및 **자동 백업 삭제** 옵션으로 인해 **DB 데이터와 자동 백업이 모두 삭제**되었습니다.

<p>
  <img width="834" height="311" alt="스크린샷 2026-02-12 14 05 32" src="https://github.com/user-attachments/assets/ca9e43e3-7586-4829-b668-2dac14af1fda" />
</p>

<br>

## 2. CloudTrail에 기록된 사고 관련 이벤트

<p>
  <img width="1000" height="280" alt="스크린샷 2026-02-12 14 13 01" src="https://github.com/user-attachments/assets/d52a0d23-bd21-499c-b329-cc0dea6e95fa" />
</p>

### 2.1 조회 방법

- **리전:** us-northeast-2 (CloudTrail 이벤트 조회 시)
- **시간:** 2월 10, 2026, 15:56:49 (UTC+09:00)

### 2.2 삭제 이벤트 상세 (DeleteDBInstance)

<p>
  <img width="900" height="200" alt="스크린샷 2026-02-12 14 14 08" src="https://github.com/user-attachments/assets/d98d62fe-26f7-48a2-a6c3-b94bc80f6788" />
</p>

| 항목 | 내용 |
|------|------|
| **EventId** | 14b5aa2f-1ad8-4024-81f4-c0bed279243f |
| **EventTime (UTC)** | 2026-02-10T06:56:49Z |
| **EventTime (KST)** | 2026-02-10 15:56:49 |
| **EventName** | DeleteDBInstance |
| **ReadOnly** | false (데이터 변경 이벤트) |
| **awsRegion** | ap-northeast-2 |
| **sourceIPAddress** | 211.244.225.166 |

**주체 (userIdentity):**

- **타입:** IAM User  
- **UserName:** refit-terraform  
- **PrincipalId:** AIDA3X4MBSVWMU2ZLXSII  
- **Arn:** arn:aws:iam::807210685804:user/refit-terraform  
- **AccessKeyId:** AKIA3X4MBSVWLFFATQUI  

**호출 출처 (userAgent):**

- **HashiCorp Terraform** 1.14.3  
- **terraform-provider-aws** 5.100.0  
- aws-sdk-go-v2/1.36.3, api/rds#1.97.0  

**요청 파라미터 (requestParameters):**

| 파라미터 | 값 | 의미 |
|----------|-----|------|
| dBInstanceIdentifier | refit-postgres | 삭제된 RDS 인스턴스 식별자 |
| **skipFinalSnapshot** | **true** | 삭제 전 최종 스냅샷 미생성 |
| **deleteAutomatedBackups** | **true** | 삭제 시 자동 백업 즉시 삭제 |

<!-- [스크린샷] AWS CLI 또는 콘솔에서 위 EventId로 조회한 raw JSON 중 requestParameters / responseElements 일부. skipFinalSnapshot, deleteAutomatedBackups, deletionProtection 값이 명확히 보이면 좋음. -->

**응답 요약 (responseElements):**

- dBInstanceIdentifier: refit-postgres  
- dBInstanceStatus: **deleting**  
- engine: postgres, engineVersion: 17.7  
- backupRetentionPeriod: 7 (삭제 시점까지 7일 보관이었으나, 삭제 시 함께 제거됨)  
- **deletionProtection:** **false** (삭제 당시 삭제 방지 미적용)  
- instanceCreateTime: Feb 1, 2026, 1:47:52 PM  
- latestRestorableTime: Feb 10, 2026, 6:49:31 AM  

**연관 리소스 (Resources):**

- AWS::RDS::DBInstance → refit-postgres  
- AWS::RDS::DBSubnetGroup → refit-rds-subnet-group  
- AWS::EC2::SecurityGroup
- AWS::EC2::VPC
- 기타 서브넷, 옵션 그룹, 파라미터 그룹, KMS 키  

<br>

## 3. 원인 분석

### 3.1 근본적 원인

1. **Terraform apply/destroy 실행**  
   - Terraform이 `aws_db_instance` 리소스에 대해 “삭제”를 수행했고, 그 결과 AWS API `DeleteDBInstance`가 호출됨.

2. **삭제 시 적용된 옵션 (Terraform → AWS API)**  
   - **skip_final_snapshot = true**  
     - 삭제 전 최종 DB 스냅샷을 생성하지 않음.  
     - AWS API: `SkipFinalSnapshot: true`.  
   - **delete_automated_backups = true** (Terraform 기본값)  
     - 인스턴스 삭제와 동시에 자동 백업을 즉시 삭제.  
     - AWS API: `DeleteAutomatedBackups: true`.  

3. **삭제 방지 미적용**  
   - 삭제 당시 RDS 인스턴스의 **DeletionProtection**이 **false**였음(CloudTrail responseElements 기준).  
   - Terraform 리소스에 `deletion_protection = true`가 없었거나, 기존 인스턴스가 Terraform 관리 전부터 false였을 가능성.

4. **Terraform lifecycle**  
   - `prevent_destroy = true`가 없었거나, 삭제를 허용하기 위해 제거된 상태에서 apply/destroy가 실행된 경우, Terraform이 RDS 삭제를 수행할 수 있음.

### 3.2 왜 자동 백업까지 사라졌는지에 대한 원인 분석

- RDS **자동 백업(Automated Backups)**은 인스턴스에 붙어 있는 백업이며, **인스턴스 삭제 시 동작은 다음 두 가지로 나뉨**:
  - **DeleteAutomatedBackups = true (기본 동작)**  
    → 인스턴스 삭제와 함께 **자동 백업이 즉시 삭제**됨.  
  - **DeleteAutomatedBackups = false**  
    → 삭제 시점까지의 보관 기간(backup_retention_period) 동안 자동 백업이 남음(추가 비용 발생).  

- 본 사고에서는 Terraform이 **delete_automated_backups**를 명시하지 않아 **기본값 true**가 사용되었고, DeleteDBInstance 호출 시 `deleteAutomatedBackups: true`로 전달되어 **자동 백업까지 함께 삭제**된 상태입니다.  

<br>

## 4. 조치 사항

### 4.1 삭제 방지

<p>
  <img width="1073" height="179" alt="스크린샷 2026-02-12 14 24 31" src="https://github.com/user-attachments/assets/e00bdf46-b92b-40aa-827d-5739f06c79b5" />
</p>

| 구분 | 옵션 | 권장 값 | 비고 |
|------|------|---------|------|
| **AWS RDS** | Deletion Protection | **true** | 콘솔/API에서 삭제 방지. 삭제 전에 반드시 해제해야 함. |
| **Terraform** | `deletion_protection` | **true** | 프로덕션 DB는 true 권장. |

- **false일 때:** API/콘솔/Terraform으로 삭제 가능 → 본 사고와 같은 상황 발생 가능.  
- **true일 때:** 삭제 시도 시 거부됨. 의도적 삭제 시 먼저 ModifyDBInstance로 false로 변경해야 함.

### 4.2 삭제 시 최종 스냅샷 (마지막 복구 지점 확보)

<p> 
  <img width="707" height="86" alt="스크린샷 2026-02-12 14 27 47" src="https://github.com/user-attachments/assets/120f0842-788f-42c5-abec-9b80a77ca300" />
</p>

| 구분 | 옵션 | 권장 값 | 비고 |
|------|------|---------|------|
| **AWS API** | SkipFinalSnapshot | **false** 권장 | false면 삭제 전 최종 스냅샷 생성. |
| **Terraform** | `skip_final_snapshot` | **false** | false일 때 `final_snapshot_identifier` 지정 필수. |

- **skip_final_snapshot = true**  
  - 삭제 전 스냅샷을 만들지 않음.  
  - **프로덕션에서는 사용 금지에 가깝게 권장.**  
- **skip_final_snapshot = false**  
  - 삭제 전 자동으로 최종 스냅샷 생성.  
  - `final_snapshot_identifier`를 반드시 지정해야 함.

### 4.3 자동 백업 삭제 여부 (인스턴스 삭제 시)

| 구분 | 옵션 | 권장 값 | 비고 |
|------|------|---------|------|
| **AWS API** | DeleteAutomatedBackups | **false** 권장 | true면 인스턴스 삭제 시 자동 백업 즉시 삭제. |
| **Terraform** | `delete_automated_backups` | **false** | 프로덕션은 false로 명시 권장. |

- Terraform **기본값은 true**입니다.  
  - [Terraform AWS Provider – aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance):  
    *“Specifies whether to remove automated backups immediately after the DB instance is deleted. **Default is true.**”*  

- **true:** 인스턴스 삭제 시 자동 백업까지 함께 삭제 → 본 사고에서 **“백업까지 날아간”** 직접 원인.
- **false:** 인스턴스 삭제 후에도 기존 보관 기간(backup_retention_period) 동안 자동 백업 유지(비용 발생).

### 4.4 자동 백업 보관 기간
<p>
  <img width="946" height="473" alt="스크린샷 2026-02-12 14 32 50" src="https://github.com/user-attachments/assets/e35ca80c-e383-496e-b425-9347324a3091" />
</p>


| 구분 | 옵션 | 권장 | 비고 |
|------|------|------|------|
| **Terraform / AWS** | `backup_retention_period` | 7일 이상 권장 | 0이면 자동 백업 비활성화. |

- 0이면 자동 백업이 생성되지 않으며, 인스턴스 삭제 시 남을 “자동 백업” 자체가 없음.  
- 7일 등 1 이상이어도, **delete_automated_backups = true**이면 삭제 시 그 백업들이 바로 삭제됨.

### 4.5 Terraform으로 실수 삭제 방지 (리소스 차원)

| 구분 | 옵션 | 권장 | 비고 |
|------|------|------|------|
| **Terraform** | `lifecycle { prevent_destroy = true }` | RDS 리소스에 **true** | terraform destroy 시 해당 리소스 삭제 차단. |

- **prevent_destroy = true**인 리소스는 `terraform destroy`에서 제거되지 않음.  
- 의도적 삭제 시에는 해당 블록을 제거한 뒤 destroy 해야 함.

<br>

## 6. 재발 방지 대책

> terraform apply 전 plan 검토 습관화를 꼭 해주셨으면 좋겠습니다.

<p>
  <img width="1000" height="700" alt="스크린샷 2026-02-12 14 35 31" src="https://github.com/user-attachments/assets/84fa1ca2-8f33-4b05-b6a4-cef42e7b5ef1" />
</p>

- **rds.tf**에서 다음이 적용되어 있는지 확인·유지할 것:
  - `deletion_protection = true`
  - `skip_final_snapshot = false`
  - `final_snapshot_identifier` 또는 동적 이름으로 최종 스냅샷 식별자 지정
  - `delete_automated_backups = false` (Terraform 리소스에 명시)
  - `lifecycle { prevent_destroy = true }` (실수로 destroy 방지)
- **terraform plan** 실행 시 `aws_db_instance`에 대한 **destroy** 또는 **replace (-/+)** 가 나오면 apply 전 반드시 상위 승인 및 원인 확인.
- 프로덕션 RDS를 Terraform으로 “기존 인스턴스 참조”할 때는 `use_existing_rds` 및 identifier가 실제 운영 DB와 혼동되지 않도록 하고, 가능하면 **Terraform이 프로덕션 RDS를 생성/삭제 대상으로 두지 않는** 구성 검토.

---

## 7. 참고 자료

<!-- [스크린샷] (선택) AWS 문서 “Deleting a DB instance” 페이지 중 Skip final snapshot?, Retain automated backups 문단. 또는 Terraform aws_db_instance 문서의 delete_automated_backups, skip_final_snapshot 설명 부분. -->

- [AWS DeleteDBInstance API](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_DeleteDBInstance.html)  
- [Deleting a DB instance (User Guide)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html)  
- [Terraform aws_db_instance](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/db_instance) (`delete_automated_backups`, `deletion_protection`, `skip_final_snapshot` 등)  
- CloudTrail 이벤트: EventId `14b5aa2f-1ad8-4024-81f4-c0bed279243f`, 2026-02-10T06:56:49Z, refit-postgres DeleteDBInstance

---

*본 문서는 CloudTrail 로그 및 Terraform/AWS 문서를 근거로 작성되었으며, 상부 보고 및 재발 방지용으로 활용할 수 있습니다.*