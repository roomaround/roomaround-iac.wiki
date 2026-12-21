[시작하기](https://github.com/roomaround/roomaround-iac/wiki)

## 아키텍처 결정 기록

- [ADR 0007 · 서버와 API 장애 신호를 따로 관측한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0007)

- [ADR 0006 · Caddy 한 대로 HTTPS를 종료한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0006)

- [ADR 0005 · 앱과 Flyway의 설정을 버전 단위로 분리한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0005)

- [ADR 0004 · 이미지 게시와 개발 서버 명령 실행을 별도 역할로 나눈다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0004)

- [ADR 0003 · 앱과 상태 버킷의 수명을 분리한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0003)

- [ADR 0002 · 서울 개발 서버는 ARM64 micro 한 대로 시작한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0002)

- [ADR 0001 · 공개 PR에서 AWS 접근 없이 검증한다](https://github.com/roomaround/roomaround-iac/wiki/ADR-0001)

## 이슈별 명세·설계·계획

- [#30](https://github.com/roomaround/roomaround-iac/issues/30) · [명세 · 개발 CloudWatch와 SNS 운영 경보 적용 준비](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/30/spec.md) · [설계 · 서울 dev 관측 리소스의 적용 경계와 검증 절차](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/30/design.md) · [계획 · 개발 CloudWatch와 SNS 운영 경보 적용 준비](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/30/plan.md)

- [#29](https://github.com/roomaround/roomaround-iac/issues/29) · [명세 · 개발 ECR과 OIDC 배포 권한 실환경 검증](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/29/spec.md) · [계획 · 개발 ECR과 OIDC 배포 권한 실환경 검증](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/29/plan.md)

- [#27](https://github.com/roomaround/roomaround-iac/issues/27) · [명세 · 인프라 작업의 병렬 배정 조건](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/27/spec.md) · [계획 · 인프라 작업 규칙의 적용과 검증](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/27/plan.md)

- [#21](https://github.com/roomaround/roomaround-iac/issues/21) · [명세 · 서울 개발 서버 최초 구성 권한](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/21/spec.md) · [설계 · 상태와 리소스 접근을 분리한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/21/design.md) · [계획 · 서버 실행 권한 준비](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/21/plan.md)

- [#11](https://github.com/roomaround/roomaround-iac/issues/11) · [명세 · 단일 개발 서버의 장애 신호를 구분한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/11/spec.md) · [설계 · 서버와 API 장애 신호를 따로 관측한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/11/design.md) · [계획 · 단일 개발 서버의 장애 신호를 구분한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/11/plan.md)

- [#10](https://github.com/roomaround/roomaround-iac/issues/10) · [명세 · Caddy로 개발 API만 공개한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/10/spec.md) · [설계 · Caddy 한 대로 HTTPS를 종료한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/10/design.md) · [계획 · Caddy로 개발 API만 공개한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/10/plan.md)

- [#9](https://github.com/roomaround/roomaround-iac/issues/9) · [명세 · 실행 설정과 이행 계정을 분리한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/9/spec.md) · [설계 · 앱과 Flyway의 설정을 버전 단위로 분리한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/9/design.md) · [계획 · 실행 설정과 이행 계정을 분리한다](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/9/plan.md)

- [#8](https://github.com/roomaround/roomaround-iac/issues/8) · [명세 · ECR 저장소와 GitHub Actions 배포 권한 분리](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/8/spec.md) · [설계 · ECR 저장소와 GitHub Actions 배포 권한 분리](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/8/design.md) · [계획 · ECR 저장소와 GitHub Actions 배포 권한 분리](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/8/plan.md)

- [#7](https://github.com/roomaround/roomaround-iac/issues/7) · [명세 · 개발 VPC와 EC2, 고정 IP 및 SSM 접속 구성](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/7/spec.md) · [설계 · 개발 VPC와 EC2, 고정 IP 및 SSM 접속 구성](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/7/design.md) · [계획 · 개발 VPC와 EC2, 고정 IP 및 SSM 접속 구성](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/7/plan.md)

- [#6](https://github.com/roomaround/roomaround-iac/issues/6) · [명세 · 환경별 Terraform 상태 보호](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/6/spec.md) · [설계 · S3 상태와 초기화 경계](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/6/design.md) · [계획 · S3 원격 상태 도입](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/6/plan.md)

- [#5](https://github.com/roomaround/roomaround-iac/issues/5) · [명세 · 서울 개발 서버의 선택 기준](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/5/spec.md) · [설계 · 서울 개발 서버의 월 비용과 메모리 검증](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/5/design.md) · [계획 · 서울 개발 서버 준비](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/5/plan.md)

- [#1](https://github.com/roomaround/roomaround-iac/issues/1) · [명세 · 개발 브랜치에서 작업 이력과 검증 근거 찾기](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/1/spec.md) · [계획 · 이슈에서 작업 계획과 검증 결과까지 연결하기](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/1/plan.md)

## 초기 작업 기록

- 2026-12-12 · [신규 개발자가 설계와 작업 이력을 한곳에서 찾을 수 있게 만들기](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/2026-12-12-wiki.md)

- 2026-12-12 · [macOS에서는 통과한 Terraform 검증이 Linux CI에서 실패한 이유](https://github.com/roomaround/roomaround-iac/blob/develop/docs/tasks/2026-12-12-provider-checksums.md)

[작업 기록 작성법](https://github.com/roomaround/roomaround-iac/tree/develop/docs/tasks)
