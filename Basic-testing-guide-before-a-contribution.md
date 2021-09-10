# CB-TB 기여자의 테스팅 준수 사항

CB-TB에는 아직 CI 테스트 자동화 구성이 완전하지 않습니다. 
(워크플로우에서 소스 코드 빌드, 컨테이너 이미지 빌드만 수행됨)

따라서, CB-TB 기여자는 PR 이전에 수정된 코드에 대한 기본 테스트를 진행해주셔야 합니다.

## 1. Go 관련 코드 수정시

### 1.1 빌드 및 서버 실행 테스트
- make
- make run

### 1.2 testclient script를 통한 MCIS 생성 및 삭제 테스트
- MCIS 생성 테스트 ([create-all.sh](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/sequentialFullTest/create-all.sh))
  - Ex: create-all.sh -n myname
  - testSet.env 파일 기본 설정에서는 가상 클라우드를 사용하므로, 비용 과금 없음
- MCIS 삭제 테스트 ([clean-all.sh](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/sequentialFullTest/create-all.sh))
  - Ex: clean-all.sh -n myname


## 2. Bash (script) 관련 코드 수정시

### 2.1 testclient script를 통한 MCIS 생성 및 삭제 테스트
- 수정한 script 테스트 
  - 필요시 MCIS 생성하여 테스트
  - 일부 스크립트는 CSP를 통한 테스트 필요
- MCIS 생성 테스트 ([create-all.sh](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/sequentialFullTest/create-all.sh))
  - Ex: create-all.sh -n myname
  - testSet.env 파일 기본 설정에서는 가상 클라우드를 사용하므로, 비용 과금 없음
- MCIS 삭제 테스트 ([clean-all.sh](https://github.com/cloud-barista/cb-tumblebug/blob/main/src/testclient/scripts/sequentialFullTest/create-all.sh))
  - Ex: clean-all.sh -n myname

## ETC
