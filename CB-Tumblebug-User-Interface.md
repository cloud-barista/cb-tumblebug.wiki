
- ### CB-Tumblebug User Interface 종류

  - *CB-Tumblebug CLI Tool*
    - CB-Tumblebug는 터미널 환경 사용자를 위한 CLI 도구인 cbadm을 제공한다. 
    - cbadm은 yaml 또는 json 형식의 입출력을 선택적으로 활용이 가능하다.

  - *CB-Tumblebug REST API* 
    - CB-Tumblebug는 REST(Representational State Transfer) 환경 개발자를 위한 REST API를 제공한다. 
    - REST API를 위한 별도 라이브러리를 제공하지 않으며, 개발 언어별 REST 표준 라이브러리를 활용할 수 있다.

  - *CB-Tumblebug Go API*
    - CB-Tumblebug는 Go 언어 개발자를 위한 Go API를 제공하며, 전용 클라이언트 라이브러리를 제공한다. 
    - Go API는 gRPC(google RPC) 기반으로 개발되었으며, 통신 속도가 빠르고 개발 언어 확장이 가능하다. 

- ### CB-Tumblebug User Interface and Examples
  | Version | REST API | Go API| CLI Tool | Release Date |  |
  |:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|:-------------:|
  | v0.4.0           | [[Swagger doc]](https://cloud-barista.github.io/rest-api/v0.4.0/tumblebug/)          | [[Examples]](https://github.com/cloud-barista/cb-tumblebug/wiki/Go-API-Examples)          | [[CLI Spec]](CLI-Command-Specs) &nbsp;&nbsp;[[Examples]](https://github.com/cloud-barista/cb-tumblebug/wiki/CLI-Examples)          | Jun 2021          |           |
  | v0.3.0         | [[Swagger doc]](https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/v0.3.0.yaml)          | [[Examples]](https://github.com/cloud-barista/cb-tumblebug/wiki/Go-API-Examples)          |  -         |  Dec 2020         |           |
  | v0.2.0           | [[API spec/samples]](https://github.com/cloud-barista/docs/blob/master/technical_docs/cloud-barista/API/CB-User_REST-API.md#%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%86%B5%ED%95%A9-%EA%B4%80%EB%A6%AC-cb-tumblebug-2)          | -          | -          | Jun 2020          |           |          |
  | v0.1.0       | [[API spec/samples]](https://github.com/cloud-barista/docs/blob/master/technical_docs/cloud-barista/API/CB-User_REST-API.md#%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EC%9D%B8%ED%94%84%EB%9D%BC-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%86%B5%ED%95%A9-%EA%B4%80%EB%A6%AC-cb-tumblebug-3)          | -          | -          | Dec 2019          |           |

- ### 참고: CB-Tumblebug 사용자 기능 및 활용 가이드
  - https://github.com/cloud-barista/cb-tumblebug/wiki/features-and-usages
