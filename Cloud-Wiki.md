# ☁️ Cloud Wiki

> Cloud Wiki는 **Re-fit 서비스의 클라우드 인프라 아키텍처, CI/CD 자동화, IaC, 모니터링 및 운영 전략**을 단계별로 정리한 공간입니다.  

> 초기 **단일 서버(Big Bang 배포)에서 시작**하여,  
트래픽 증가와 서비스 안정성 요구에 따라 **컨테이너 오케스트레이션과 Kubernetes 기반 배포 자동화까지 확장**되는 전체 여정을 담고 있습니다.

<br>

## 클라우드 인프라 설계 문서

## [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-1.-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
단일 서버 기반 수작업 배포 방식 및 리스크 정의

<br>

### [2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-2.-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
GitHub Actions 기반 자동 빌드·테스트 파이프라인 설계

<br>

### [3단계: CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-3.-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
운영/스테이징 환경 자동 배포 및 롤백 전략 정의

<br>

### [4단계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-4.-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
애플리케이션 및 구성요소 Docker 컨테이너화 및 이미지 관리

<br>

### [5단계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-5.-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
kubeadm 기반 Kubernetes 클러스터 구성 및 워크로드 운영

<br>
### [6단계: Kubernetes 기반 배포 자동화](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-6.-Kubernetes-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)
Kubernetes 클러스터에서의 자동 배포 및 GitOps 기반 운영

---

## ☁️ Cloud Wiki – 클라우드 인프라 운영 문서

- **1차 부하테스트 시행**  
  초기 아키텍처 기준 성능·가용성 검증을 위한 부하테스트

- **모니터링 시스템 구축**  
  서비스 메트릭·로그 기반 모니터링 및 알람 시스템 구성

- **추가) APM 구성**  
  트랜잭션 단위 애플리케이션 성능 추적 및 병목 분석

- **GitHub Actions 기반 CI/CD 구축기**  
  Big Bang 배포부터 Docker 기반 배포까지 CI/CD 고도화 과정 기록

- **2차 부하테스트 시행 (3-tier V1 기준)**  
  3-tier V1 아키텍처 기준 재부하테스트 및 성능 검증

- **인프라 구축을 위한 Terraform**  
  Re-fit 인프라를 코드로 관리하기 위한 Terraform 구성 및 운영

- **kubeadm을 통한 k8s 환경 구축**  
  kubeadm 기반 k8s 클러스터 구축 및 운영 절차 정리

- **Re-fit 재해복구 대응 고가용성 DB 구성 보고서**  
  DB 고가용성·재해복구 구조 및 Failover 전략 정리