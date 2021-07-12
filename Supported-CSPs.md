## CB-Tumblebug 연동 클라우드 현황 및 시험 정보 (v0.4.0)
- v0.4.0 릴리스 타겟: AWS, Azure, GCP, Alibaba, Cloudit
- 관리자: @jihoon-seo @seokho-son 

## CB-Tumblebug FW 의존성 및 버전
- CB-Spider: https://github.com/cloud-barista/cb-spider/releases/tag/v0.4.0
- CB-Dragonfly: https://github.com/cloud-barista/cb-dragonfly/releases/tag/v0.4.0 (CB-TB 자동 제어 기능 필요시 활용)

## CB-Tumblebug 연동 현황 (v0.4.0, as of 2021-07-12)

  | CloudOS (CSP) | 연동현황 | 시험현황 (기본, Agent 설치) | 비고 |
  |:-------------:|:-------------:|:-------------:|:-------------:|
  | **AWS**            | 완료                             | 완료, 완료          | -                      | 
  | **Azure**          | 완료                             | 완료, 완료          | 한계: 느린 VM 생성 및 삭제 속도, 특정 이미지에 대한 에이전트 설치 오류 (CB-Spider Azure 드라이버 오류 관련 개선 필요)                    | 
  | **GCP**            | 완료                             | 완료, 완료          | -                                                     | 
  | **Alibaba**       | 완료                             | 완료, 완료          | -                      | 
  | [**Cloudit**](https://github.com/cloud-barista/cb-tumblebug/discussions/529)        | 완료                            | 완료, 완료             | 시험  상세: [#529](https://github.com/cloud-barista/cb-tumblebug/discussions/529), 한계: 드라이버에 제약 (SG CIDR 이슈 [#585](https://github.com/cloud-barista/cb-tumblebug/pull/585)), 모니터링이 되지 않는다는 리포트 CB-DF에서 확인 필요 |
  | [OpenStack](https://github.com/cloud-barista/cb-tumblebug/discussions/430)  | 완료                     | 완료, 완료       | [#431](https://github.com/cloud-barista/cb-tumblebug/pull/431), [#430](https://github.com/cloud-barista/cb-tumblebug/discussions/430), 시험 환경 한정 확인 | 
  | Mock          | 완료                             | 완료, 미적용          | 시험 이슈 [#426](https://github.com/cloud-barista/cb-tumblebug/issues/426)               | 
  | [Tencent](https://github.com/cloud-barista/cb-tumblebug/discussions/602) | 미완료 | 미완료 |  |
<!--  | Docker        | 지원여부미정       | -               | -                   | 
  | [Cloud(Beta)](https://github.com/cloud-barista/cb-tumblebug/discussions/439)  | 완료                          |  오류 발견               | 시험 상세: [#439](https://github.com/cloud-barista/cb-tumblebug/discussions/439), 오류 리포트: https://github.com/cloud-barista/ncp/issues/40 , 한계: 드라이버 제약 
  | [Cloud-Twin](https://github.com/cloud-barista/cb-tumblebug/discussions/472)  | 완료                             | 완료, 미적용 (wip에서 확인 예정)           | 연동시험용 환경 한정 |-->

- 연동시험(기본): 기본적인 MCIR 및 MCIS 라이프사이클 제어 기능의 동작 확인
- 연동시험(Agent 설치): MCIS 프로비저닝시, CB-Dragonfly의 모니터링 에이전트 자동 설치 확인
- CB-Spider 구현 현황: https://github.com/cloud-barista/cb-spider#3-제공-자원