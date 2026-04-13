# ☁️ Cloud Wiki

> Cloud Wiki는 **Re:fit 서비스의 클라우드 인프라 아키텍처, CI/CD 자동화, IaC, 모니터링 및 운영 전략**을 단계별로 정리한 공간입니다.  

> 

<br>

## 클라우드 인프라 설계 문서

초기 **단일 서버(Big Bang 배포)에서 시작**하여, 트래픽 증가와 서비스 안정성 요구에 따라   
**컨테이너 오케스트레이션과 Kubernetes 기반 배포 자동화까지 확장**되는 전체 경험을 담고 있습니다.

<br>

## [1단계: Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-1.-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)
단일 서버 기반 수작업 배포 방식 및 리스크 정의

<br>

## [2단계: CI(지속적 통합) 파이프라인 구축 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-2.-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)
GitHub Actions 기반 자동 빌드·테스트 파이프라인 설계

<br>

## [3단계: CD(지속적 배포) 파이프라인 구축](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-3.-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)
운영/스테이징 환경 자동 배포 및 롤백 전략 정의

<br>

## [4단계: Docker 컨테이너화 배포](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-4.-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)
애플리케이션 및 구성요소 Docker 컨테이너화 및 이미지 관리

<br>

## [5단계: Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-5.-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)
kubeadm 기반 Kubernetes 클러스터 구성 및 워크로드 운영

<br><br>

## 클라우드 인프라 운영 문서

실제 트래픽과 장애 상황 속에서 **부하테스트·모니터링·롤백·장애 대응·보안·비용 최적화** 등  
**다양한 문제 상황 속에서 어떻게 설계하고 풀어갔는지** 그 과정과 고민들의 전체 여정을 담고 있습니다.

<br>

## SLI/SLO 설계 문서화 및 CD 검증

| 레이어 | SLI/SLO 설계 문서 | CD 검증 절차 문서 |
| ---- | ------- | :-------------: |
| AI | [SLI/SLO 설계 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M4-%E2%80%90-SLI-SLO-%EC%84%A4%EA%B3%84-(AI)) | - |
| FE | [SLI/SLO 설계 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M4-%E2%80%90-SLI-SLO-%EC%84%A4%EA%B3%84-(FE)) | [CD 검증 절차 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M4-%E2%80%90-SLI-SLO-%EA%B8%B0%EB%B0%98-CD-%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8-(FE)) |
| BE | [SLI/SLO 설계 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M4-%E2%80%90-SLI-SLO-%EC%84%A4%EA%B3%84-(BE)) | [CD 검증 절차 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M4-%E2%80%90-SLI-SLO-%EA%B8%B0%EB%B0%98-CD-%EA%B2%80%EC%A6%9D-%EC%A0%88%EC%B0%A8-(BE)) |

<br>

## [프론트엔드 배포 아키텍처 Serverless로의 전환(EC2 → OpenNext SST)](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-V2-FE-%EB%B0%B0%ED%8F%AC-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EC%A0%84%ED%99%98-EC2-%E2%86%92-OpenNext---SST-(CloudFront---S3---Lambda))
서비스 버전 업데이트(V1 → V2)에 따른 프론트엔드 배포 아키텍처 전환

<br>

## [수동 롤백 프로세스 정립](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M5-%E2%80%90-%EC%88%98%EB%8F%99-%EB%A1%A4%EB%B0%B1-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%A0%95%EB%A6%BD)
GitHub Actions 기반 EC2 수동 롤백 프로세스 정립

<br>

## [장애 알림 시스템 및 모니터링 구축](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M5-%E2%80%90-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%B0%8F-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EA%B5%AC%EC%B6%95)
서비스 메트릭·로그를 기반으로 실시간 상태 모니터링 및 장애 발생 시 알림을 통한 즉각 대응 체계 구축

<br>

## [서비스 로그 중앙 관리 - CloudWatch](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M5-%E2%80%90-CloudWatch%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EC%84%9C%EB%B2%84-%EB%A1%9C%EA%B7%B8-%ED%99%95%EC%9D%B8%ED%95%98%EA%B8%B0)
FE, BE, AI의 서비스 로그를 CloudWatch에서 중앙 관리 가능

<br>

## [침해사고 분석 및 대응 보고서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BCL%5D-M5-%E2%80%90-%EC%B9%A8%ED%95%B4%EC%82%AC%EA%B3%A0-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%8C%80%EC%9D%91-%EB%B3%B4%EA%B3%A0%EC%84%9C)
실제 발생한 침해사고 기반 원인 및 대응 1차 분석 보고서

