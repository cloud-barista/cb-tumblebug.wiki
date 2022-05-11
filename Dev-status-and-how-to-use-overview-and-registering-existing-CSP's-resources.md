## 기능 개요

문서 작성 기준 버전: https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.5.4

CB-TB에 의해서 생성된 자원이 아닌, 사용자가 CSP의 인터페이스를 이용하여 직접 생성한 자원들을

CB-TB의 자원(오브젝트)으로 등록하여, CB-TB가 제어할 수 있도록 하는 등록 기능

(1단계)
* 개별 자원 등록/조회/삭제: VPC, Subnet, SG, SSHKey, VM
* MCIS에 개별 자원 연동: MCIS 구성에서 개별 자원 연계 활용
* MCIS 라이프사이클 제어 기능을 통해 VM 관리 (Terminate, Suspend, Resume, Reboot 등)

(1단계 진행 후, 가능여부 타진)
* MCIS 원격 커맨드 (SSH 필요)
* MCIS 모니터링 (에이전트 설치 필요)
* MCKS (SSH 필요, Image 검증 필요)

## 기능 관련 API

### inspectResources
- CB-TB, CSP, CB-Spider에 등록되어 있는 자원 현황을 분석 (단일 connection에 대해서 처리)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_inspectResources

### inspectResourcesOverview
- CB-TB, CSP, CB-Spider에 등록되어 있는 자원 현황을 분석 (모든 connection에 대해서 overview)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/get_inspectResourcesOverview

### registerCspResources
- CSP에만 등록되어 있고 CB-TB에는 등록되지 않는 자원을 파악하여 자원 등록 (단일 connection에 대해서 처리)
- inspectResources를 통해서 CSP에만 있는 자원을 파악 후, vNet, Subnet, SG, SSHKey, VM를 순서대로 등록 (단일 connection에 대해서 처리)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_registerCspResources

### registerCspResourcesAll
- CSP에만 등록되어 있고 CB-TB에는 등록되지 않는 자원을 파악하여 자원 등록 (모든 connection에 대해서 overview)
- inspectResources를 통해서 CSP에만 있는 자원을 파악 후, vNet, Subnet, SG, SSHKey, VM를 순서대로 등록 (모든 connection에 대해서 병렬 수행)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_registerCspResourcesAll

## 개발 현황
 - VPC, Subnet, SG, SSHKey를 각각을 CB-TB 오브젝트로 순서대로 등록
 - API 개발 (개별 등록 API, 통합 등록 API)
 - 네임스페이스 및 ConnectionConfig 처리 형태 고안 (ns 지정 가능, ConnectionConfig 지정 가능)
 - CB 생성 자원과 CB비생성 자원을 구분할 수 있는 Tagging 체계 수립 (systemLabel에 지정)
 - (진행중) 개별 자원간 연계 정보 리빌딩 (CB-Spider 협업)
 - 개별 등록 VM 관리 형태 (MCIS) 고안 및 처리 (기존에 있는 mcis를 명시하면, 기존의 mcis에 vm들이 추가로 등록. 없다면, 해당 mcis 오브젝트를 생성하고, vm을 추가 등록)
 - (진행중) MCIS 간 멤버 VM 이동 기능 추가
 - (일부완료: 4 CSP) CSP별 MCIS 라이프사이클 제어 구동 여부 테스트

## 이슈
 - 전체 등록 처리 시간 오래 걸림 (130여개 region에 대해, 1000~2000초 소요)
 - 등록 실패하는 항목들 있으며 분석 필요
 - 현재 CB-TB의 시험도구들이 CSP의 여러 credential을 단위로 처리하기 어려운 구조


![image](https://user-images.githubusercontent.com/5966944/167760429-0f2e94d1-437e-4e53-beb6-0b994e061541.png)
