## 기능 개요

문서 작성 기준 버전: https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.5.4

CB-TB에 의해서 생성된 자원이 아닌, 사용자가 CSP의 인터페이스를 이용하여 직접 생성한 자원들을

CB-TB의 자원(오브젝트)으로 등록하여, CB-TB가 제어할 수 있도록 하는 등록 기능

(1단계)
* 개별 자원 등록/조회/삭제: VPC, Subnet, SG, SSHKey, VM
* MCIS에 개별 자원 연동: MCIS 구성에서 개별 자원 연계 활용
* MCIS 라이프사이클 제어 기능을 통해 VM 관리 (Terminate, Suspend, Resume, Reboot 등)

(1단계 진행 후, 추진 여부 타진)
* MCIS 원격 커맨드 (SSH 필요)
* MCIS 모니터링 (에이전트 설치 필요)
* MCKS (SSH 필요, Image 검증 필요)

## 기능 관련 API

### inspectResources
- CB-TB, CSP, CB-Spider에 등록되어 있는 자원 현황을 분석 (단일 connection에 대해서 처리)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_inspectResources

<details><summary>입력 예시</summary><p>

```json
{
  "connectionName": "aws-ap-southeast-1",
  "resourceType": "vNet"
}
```

</p></details>

<details><summary>출력 예시</summary><p>

```json
{
  "connectionName": "aws-ap-southeast-1",
  "resourceType": "vNet",
  "systemMessage": "",
  "resourceOverview": {
    "onTumblebug": 21,
    "onSpider": 21,
    "onCspTotal": 20,
    "onCspOnly": 0
  },
  "resources": {
    "onTumblebug": {
      "count": 21,
      "info": [
        {
          "idByTb": "aws-ap-southeast-1-vpc-00d004a5af80cb911",
          "idByCsp": "vpc-00d004a5af80cb911",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-00d004a5af80cb911"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-01898d54949ed51eb",
          "idByCsp": "vpc-01898d54949ed51eb",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-01898d54949ed51eb"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-028e341099ab9615b",
          "idByCsp": "vpc-028e341099ab9615b",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-028e341099ab9615b"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-031f3b02839cfdcaf",
          "idByCsp": "vpc-031f3b02839cfdcaf",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-031f3b02839cfdcaf"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-03e4610d8a4e151e7",
          "idByCsp": "vpc-03e4610d8a4e151e7",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-03e4610d8a4e151e7"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0499252e04cc361d5",
          "idByCsp": "vpc-0499252e04cc361d5",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0499252e04cc361d5"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-049b5e7485c8eefd7",
          "idByCsp": "vpc-049b5e7485c8eefd7",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-049b5e7485c8eefd7"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-049e173cfe142322e",
          "idByCsp": "vpc-049e173cfe142322e",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-049e173cfe142322e"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-068ba0241619a6552",
          "idByCsp": "vpc-068ba0241619a6552",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-068ba0241619a6552"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-06b128ab63f920907",
          "idByCsp": "vpc-06b128ab63f920907",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-06b128ab63f920907"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0757c665436c8f276",
          "idByCsp": "vpc-0757c665436c8f276",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0757c665436c8f276"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0a3f50515e12e5ea7",
          "idByCsp": "vpc-0a3f50515e12e5ea7",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0a3f50515e12e5ea7"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0adb418b3b621b080",
          "idByCsp": "vpc-0adb418b3b621b080",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0adb418b3b621b080"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0c5ac338023c4108d",
          "idByCsp": "vpc-0c5ac338023c4108d",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0c5ac338023c4108d"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0d176bed02b54c4a4",
          "idByCsp": "vpc-0d176bed02b54c4a4",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0d176bed02b54c4a4"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0d66c5d1321877a3b",
          "idByCsp": "vpc-0d66c5d1321877a3b",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0d66c5d1321877a3b"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0dbc2796370f73912",
          "idByCsp": "vpc-0dbc2796370f73912",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0dbc2796370f73912"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0dc98cae471133af0",
          "idByCsp": "vpc-0dc98cae471133af0",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0dc98cae471133af0"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0f0d8caa95dd7a620",
          "idByCsp": "vpc-0f0d8caa95dd7a620",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0f0d8caa95dd7a620"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-0f5c4a299ef3e63ee",
          "idByCsp": "vpc-0f5c4a299ef3e63ee",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-0f5c4a299ef3e63ee"
        },
        {
          "idByTb": "aws-ap-southeast-1-vpc-e4f4d483",
          "idByCsp": "vpc-e4f4d483",
          "nsId": "ns01",
          "objectKey": "/ns/ns01/resources/vNet/aws-ap-southeast-1-vpc-e4f4d483"
        }
      ]
    },
    "onSpider": {
      "count": 21,
      "info": [
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-00d004a5af80cb911",
          "idByCsp": "vpc-00d004a5af80cb911"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-01898d54949ed51eb",
          "idByCsp": "vpc-01898d54949ed51eb"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-028e341099ab9615b",
          "idByCsp": "vpc-028e341099ab9615b"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-031f3b02839cfdcaf",
          "idByCsp": "vpc-031f3b02839cfdcaf"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-03e4610d8a4e151e7",
          "idByCsp": "vpc-03e4610d8a4e151e7"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0499252e04cc361d5",
          "idByCsp": "vpc-0499252e04cc361d5"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-049b5e7485c8eefd7",
          "idByCsp": "vpc-049b5e7485c8eefd7"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-049e173cfe142322e",
          "idByCsp": "vpc-049e173cfe142322e"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-068ba0241619a6552",
          "idByCsp": "vpc-068ba0241619a6552"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-06b128ab63f920907",
          "idByCsp": "vpc-06b128ab63f920907"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0757c665436c8f276",
          "idByCsp": "vpc-0757c665436c8f276"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0a3f50515e12e5ea7",
          "idByCsp": "vpc-0a3f50515e12e5ea7"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0adb418b3b621b080",
          "idByCsp": "vpc-0adb418b3b621b080"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0c5ac338023c4108d",
          "idByCsp": "vpc-0c5ac338023c4108d"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0d176bed02b54c4a4",
          "idByCsp": "vpc-0d176bed02b54c4a4"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0d66c5d1321877a3b",
          "idByCsp": "vpc-0d66c5d1321877a3b"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0dbc2796370f73912",
          "idByCsp": "vpc-0dbc2796370f73912"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0dc98cae471133af0",
          "idByCsp": "vpc-0dc98cae471133af0"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0f5c4a299ef3e63ee",
          "idByCsp": "vpc-0f5c4a299ef3e63ee"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-e4f4d483",
          "idByCsp": "vpc-e4f4d483"
        },
        {
          "idBySp": "ns01-aws-ap-southeast-1-vpc-0f0d8caa95dd7a620",
          "idByCsp": "vpc-0f0d8caa95dd7a620"
        }
      ]
    },
    "onCspTotal": {
      "count": 20,
      "info": [
        {
          "idByCsp": "vpc-00d004a5af80cb911",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-00d004a5af80cb911"
        },
        {
          "idByCsp": "vpc-01898d54949ed51eb",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-01898d54949ed51eb"
        },
        {
          "idByCsp": "vpc-028e341099ab9615b",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-028e341099ab9615b"
        },
        {
          "idByCsp": "vpc-031f3b02839cfdcaf",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-031f3b02839cfdcaf"
        },
        {
          "idByCsp": "vpc-03e4610d8a4e151e7",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-03e4610d8a4e151e7"
        },
        {
          "idByCsp": "vpc-0499252e04cc361d5",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0499252e04cc361d5"
        },
        {
          "idByCsp": "vpc-049b5e7485c8eefd7",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-049b5e7485c8eefd7"
        },
        {
          "idByCsp": "vpc-049e173cfe142322e",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-049e173cfe142322e"
        },
        {
          "idByCsp": "vpc-068ba0241619a6552",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-068ba0241619a6552"
        },
        {
          "idByCsp": "vpc-06b128ab63f920907",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-06b128ab63f920907"
        },
        {
          "idByCsp": "vpc-0757c665436c8f276",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0757c665436c8f276"
        },
        {
          "idByCsp": "vpc-0a3f50515e12e5ea7",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0a3f50515e12e5ea7"
        },
        {
          "idByCsp": "vpc-0adb418b3b621b080",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0adb418b3b621b080"
        },
        {
          "idByCsp": "vpc-0c5ac338023c4108d",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0c5ac338023c4108d"
        },
        {
          "idByCsp": "vpc-0d176bed02b54c4a4",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0d176bed02b54c4a4"
        },
        {
          "idByCsp": "vpc-0d66c5d1321877a3b",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0d66c5d1321877a3b"
        },
        {
          "idByCsp": "vpc-0dbc2796370f73912",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0dbc2796370f73912"
        },
        {
          "idByCsp": "vpc-0dc98cae471133af0",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0dc98cae471133af0"
        },
        {
          "idByCsp": "vpc-0f5c4a299ef3e63ee",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-0f5c4a299ef3e63ee"
        },
        {
          "idByCsp": "vpc-e4f4d483",
          "refNameOrId": "ns01-aws-ap-southeast-1-vpc-e4f4d483"
        }
      ]
    },
    "onCspOnly": {
      "count": 0,
      "info": null
    }
  }
}
```

</p></details>

### inspectResourcesOverview
- CB-TB, CSP, CB-Spider에 등록되어 있는 자원 현황을 분석 (모든 connection에 대해서 overview)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/get_inspectResourcesOverview

<details><summary>입력 예시</summary><p>

입력 필드 없음.

</p></details>

<details><summary>출력 예시</summary><p>

```json
{
  "elapsedTime": 83,
  "registeredConnection": 146,
  "availableConnection": 134,
  "tumblebugOverview": {
    "vNet": 436,
    "securityGroup": 1045,
    "sshKey": 240,
    "vm": 29
  },
  "cspOnlyOverview": {
    "vNet": 10,
    "securityGroup": 10,
    "sshKey": 12,
    "vm": 1
  },
  "inspectResult": [
    {
      "connectionName": "alibaba-ap-northeast-1",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 9,
        "securityGroup": 7,
        "sshKey": 10,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-ap-south-1",
      "systemMessage": "",
      "elapsedTime": 8,
      "tumblebugOverview": {
        "vNet": 10,
        "securityGroup": 8,
        "sshKey": 7,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-1",
      "systemMessage": "",
      "elapsedTime": 7,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-2",
      "systemMessage": "",
      "elapsedTime": 5,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-3",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-5",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-beijing",
      "systemMessage": "",
      "elapsedTime": 7,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 4,
        "vm": 1
      },
      "cspOnlyOverview": {
        "vNet": 1,
        "securityGroup": 1,
        "sshKey": 1,
        "vm": 1
      }
    },
    {
      "connectionName": "alibaba-cn-chengdu",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-guangzhou",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-hangzhou",
      "systemMessage": "",
      "elapsedTime": 5,
      "tumblebugOverview": {
        "vNet": 6,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 1,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-heyuan",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-hongkong",
      "systemMessage": "",
      "elapsedTime": 5,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-huhehaote",
      "systemMessage": "",
      "elapsedTime": 5,
      "tumblebugOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 3,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-qingdao",
      "systemMessage": "",
      "elapsedTime": 5,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-shanghai",
      "systemMessage": "",
      "elapsedTime": 7,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-shenz",
      "systemMessage": "",
      "elapsedTime": 6,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-wulanchabu",
      "systemMessage": "",
      "elapsedTime": 10,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-cn-zhangjiakou",
      "systemMessage": "",
      "elapsedTime": 12,
      "tumblebugOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-eu-central-1",
      "systemMessage": "",
      "elapsedTime": 8,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-eu-west-1",
      "systemMessage": "",
      "elapsedTime": 7,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-me-east-1",
      "systemMessage": "",
      "elapsedTime": 8,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-us-east-1",
      "systemMessage": "",
      "elapsedTime": 7,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "alibaba-us-west-1",
      "systemMessage": "",
      "elapsedTime": 11,
      "tumblebugOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 4,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-af-south-1",
      "systemMessage": "",
      "elapsedTime": 13,
      "tumblebugOverview": {
        "vNet": 10,
        "securityGroup": 15,
        "sshKey": 3,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-east-1",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 11,
        "securityGroup": 17,
        "sshKey": 5,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-northeast-1",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 5,
        "securityGroup": 18,
        "sshKey": 13,
        "vm": 4
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-northeast-2",
      "systemMessage": "",
      "elapsedTime": 6,
      "tumblebugOverview": {
        "vNet": 20,
        "securityGroup": 116,
        "sshKey": 54,
        "vm": 14
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 2,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-northeast-3",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 20,
        "sshKey": 4,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-south-1",
      "systemMessage": "",
      "elapsedTime": 10,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 6,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-southeast-1",
      "systemMessage": "",
      "elapsedTime": 9,
      "tumblebugOverview": {
        "vNet": 21,
        "securityGroup": 40,
        "sshKey": 17,
        "vm": 3
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ap-southeast-2",
      "systemMessage": "",
      "elapsedTime": 6,
      "tumblebugOverview": {
        "vNet": 11,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-ca-central-1",
      "systemMessage": "",
      "elapsedTime": 8,
      "tumblebugOverview": {
        "vNet": 14,
        "securityGroup": 26,
        "sshKey": 6,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-central-1",
      "systemMessage": "",
      "elapsedTime": 11,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-north-1",
      "systemMessage": "",
      "elapsedTime": 12,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 4,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-south-1",
      "systemMessage": "",
      "elapsedTime": 13,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 18,
        "sshKey": 3,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-west-1",
      "systemMessage": "",
      "elapsedTime": 14,
      "tumblebugOverview": {
        "vNet": 14,
        "securityGroup": 22,
        "sshKey": 4,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-west-2",
      "systemMessage": "",
      "elapsedTime": 11,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 22,
        "sshKey": 5,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-eu-west-3",
      "systemMessage": "",
      "elapsedTime": 12,
      "tumblebugOverview": {
        "vNet": 14,
        "securityGroup": 23,
        "sshKey": 6,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-me-south-1",
      "systemMessage": "",
      "elapsedTime": 10,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 18,
        "sshKey": 3,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-sa-east-1",
      "systemMessage": "",
      "elapsedTime": 14,
      "tumblebugOverview": {
        "vNet": 15,
        "securityGroup": 27,
        "sshKey": 7,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-us-east-1",
      "systemMessage": "",
      "elapsedTime": 9,
      "tumblebugOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 6,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-us-east-2",
      "systemMessage": "",
      "elapsedTime": 11,
      "tumblebugOverview": {
        "vNet": 13,
        "securityGroup": 84,
        "sshKey": 9,
        "vm": 4
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-us-west-1",
      "systemMessage": "",
      "elapsedTime": 6,
      "tumblebugOverview": {
        "vNet": 11,
        "securityGroup": 20,
        "sshKey": 6,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "aws-us-west-2",
      "systemMessage": "",
      "elapsedTime": 8,
      "tumblebugOverview": {
        "vNet": 13,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-australiacentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-australiacentral2",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-australiaeast",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-australiasoutheast",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-brazilsouth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-canadacentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-canadaeast",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-centralindia",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-centralus",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-eastasia",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-eastus",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-eastus2",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-francecentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-francesouth",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-germanynorth",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-germanywestcentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-japaneast",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-japanwest",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-koreacentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-koreasouth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-northcentralus",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-northeurope",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-norwayeast",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-norwaywest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-southafricanorth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-southafricawest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-southcentralus",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-southeastasia",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-southindia",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-switzerlandnorth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-switzerlandwest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-uaecentral",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-uaenorth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-uksouth",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-ukwest",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-westcentralus",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-westeurope",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-westindia",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 2,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-westus",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 7,
        "securityGroup": 7,
        "sshKey": 6,
        "vm": 0
      }
    },
    {
      "connectionName": "azure-westus2",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-east1",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-east2",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-northeast1",
      "systemMessage": "",
      "elapsedTime": 26,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-northeast2",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-northeast3",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 3
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-south1",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-southeast1",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-asia-southeast2",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-australia-southeast1",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-central2",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-north1",
      "systemMessage": "",
      "elapsedTime": 24,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-west1",
      "systemMessage": "",
      "elapsedTime": 27,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-west2",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-west3",
      "systemMessage": "",
      "elapsedTime": 24,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-west4",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-europe-west6",
      "systemMessage": "",
      "elapsedTime": 22,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-northamerica-northeast1",
      "systemMessage": "",
      "elapsedTime": 28,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-southamerica-east1",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-central1",
      "systemMessage": "",
      "elapsedTime": 22,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-east1",
      "systemMessage": "",
      "elapsedTime": 26,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-east4",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-west1",
      "systemMessage": "",
      "elapsedTime": 23,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-west2",
      "systemMessage": "",
      "elapsedTime": 24,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-west3",
      "systemMessage": "",
      "elapsedTime": 25,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "gcp-us-west4",
      "systemMessage": "",
      "elapsedTime": 24,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-au-syd",
      "systemMessage": "",
      "elapsedTime": 11,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-br-sao",
      "systemMessage": "",
      "elapsedTime": 19,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 2,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-ca-tor",
      "systemMessage": "",
      "elapsedTime": 12,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-eu-de",
      "systemMessage": "",
      "elapsedTime": 9,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-eu-gb",
      "systemMessage": "",
      "elapsedTime": 13,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-jp-osa",
      "systemMessage": "",
      "elapsedTime": 10,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-jp-tok",
      "systemMessage": "",
      "elapsedTime": 9,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-us-east",
      "systemMessage": "",
      "elapsedTime": 10,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ibm-us-south",
      "systemMessage": "",
      "elapsedTime": 9,
      "tumblebugOverview": {
        "vNet": 1,
        "securityGroup": 2,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "mock-seoul",
      "systemMessage": "",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ncp-germany",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ncp-japan",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ncp-korea1",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ncp-singapore",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "ncp-us-western",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "openstack-region01",
      "systemMessage": "{\"message\":\"cloudtwin-credential01: does not exist!\"}\n{\"message\":\"cloudtwin-credential01: does not exist!\"}\n{\"message\":\"cloudtwin-credential01: does not exist!\"}\n{\"message\":\"cloudtwin-credential01: does not exist!\"}\n",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-bangkok",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-beijing",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-chengdu",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-chongqing",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-guangzhou",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-hongkong",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-jakarta",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-mumbai",
      "systemMessage": "",
      "elapsedTime": 4,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-nanjing",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-seoul",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-shanghai",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-singapore",
      "systemMessage": "",
      "elapsedTime": 1,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-ap-tokyo",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-eu-frankfurt",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-eu-moscow",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-na-ashburn",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-na-siliconvalley",
      "systemMessage": "",
      "elapsedTime": 2,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "tencent-na-toronto",
      "systemMessage": "",
      "elapsedTime": 3,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "testcloud01-seoul",
      "systemMessage": "",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "testcloud02-canada",
      "systemMessage": "",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    },
    {
      "connectionName": "testcloud03-frankfurt",
      "systemMessage": "",
      "elapsedTime": 0,
      "tumblebugOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      },
      "cspOnlyOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0
      }
    }
  ]
}
```

</p></details>

### registerCspResources
- CSP에만 등록되어 있고 CB-TB에는 등록되지 않는 자원을 파악하여 자원 등록 (단일 connection에 대해서 처리)
- inspectResources를 통해서 CSP에만 있는 자원을 파악 후, vNet, Subnet, SG, SSHKey, VM를 순서대로 등록 (단일 connection에 대해서 처리)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_registerCspResources

<details><summary>입력 예시</summary><p>

```json
{
  "connectionName": "aws-ap-southeast-1",
  "resourceType": "vNet"
}
```

</p></details>

<details><summary>출력 예시</summary><p>

```json

```

</p></details>

### registerCspResourcesAll
- CSP에만 등록되어 있고 CB-TB에는 등록되지 않는 자원을 파악하여 자원 등록 (모든 connection에 대해서 overview)
- inspectResources를 통해서 CSP에만 있는 자원을 파악 후, vNet, Subnet, SG, SSHKey, VM를 순서대로 등록 (모든 connection에 대해서 병렬 수행)
- API: https://cloud-barista.github.io/cb-tumblebug-api-web/?url=https://raw.githubusercontent.com/cloud-barista/cb-tumblebug/main/src/api/rest/docs/swagger.yaml#/%5BAdmin%5D%20System%20management/post_registerCspResourcesAll

<details><summary>입력 예시</summary><p>

```json
{
  "mcisName": "csp",
  "nsId": "ns01"
}
```

</p></details>

<details><summary>출력 예시</summary><p>

```json
{
  "elapsedTime": 1111,
  "registeredConnection": 146,
  "availableConnection": 134,
  "registerationOverview": {
    "vNet": 436,
    "securityGroup": 1045,
    "sshKey": 240,
    "vm": 0,
    "failed": 26
  },
  "registerationResult": [
    {
      "connectionName": "alibaba-ap-northeast-1",
      "systemMessage": "",
      "elapsedTime": 920,
      "registerationOverview": {
        "vNet": 9,
        "securityGroup": 7,
        "sshKey": 10,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-northeast-1-vpc-6wexo1tmvkbf395yrkhij",
          "vNet: alibaba-ap-northeast-1-vpc-6wewn4zv75h6153mj8h2k",
          "vNet: alibaba-ap-northeast-1-vpc-6wesifeqy2lk8a6cnvudn",
          "vNet: alibaba-ap-northeast-1-vpc-6weguvmgn3tdb3qu0artl",
          "vNet: alibaba-ap-northeast-1-vpc-6we7n249iv5gvpnd9icwq",
          "vNet: alibaba-ap-northeast-1-vpc-6we5yo5k67vrht5svrha2",
          "vNet: alibaba-ap-northeast-1-vpc-6we2rj37wo87rjrl37wha",
          "vNet: alibaba-ap-northeast-1-vpc-6weooqe33jor8ng2dzh7c",
          "vNet: alibaba-ap-northeast-1-vpc-6weokhflwu2nux86scxfx",
          "securityGroup: alibaba-ap-northeast-1-sg-6we4weyf6yj0o2s8na08",
          "securityGroup: alibaba-ap-northeast-1-sg-6we7dst3jl75jam7po8a",
          "securityGroup: alibaba-ap-northeast-1-sg-6wej7zgvzsxkkbibtkjt",
          "securityGroup: alibaba-ap-northeast-1-sg-6wedqwpa53sb7tcr2zed",
          "securityGroup: alibaba-ap-northeast-1-sg-6weg5hg3rkmsco6gd751",
          "securityGroup: alibaba-ap-northeast-1-sg-6weeb468u3niu10dqr9t",
          "securityGroup: alibaba-ap-northeast-1-sg-6wecdl364w9l5j4pg6v8",
          "sshKey: alibaba-ap-northeast-1-sc9ac9582a2b94a608ba8e3062a002",
          "sshKey: alibaba-ap-northeast-1-ali-ap-ne-1-yk003",
          "sshKey: alibaba-ap-northeast-1-ali-ap-ne-1-yk005",
          "sshKey: alibaba-ap-northeast-1-ali-ap-ne-1-ihp002",
          "sshKey: alibaba-ap-northeast-1-ali-ap-ne-1-chobobdec-02",
          "sshKey: alibaba-ap-northeast-1-ali-ap-ne-1-limsg",
          "sshKey: alibaba-ap-northeast-1-e1-alibab-c5psc6543424jhjo3ai0",
          "sshKey: alibaba-ap-northeast-1-e1-alibab-c6au9fl434207t772kh0",
          "sshKey: alibaba-ap-northeast-1-barista-a-c6bgas0vn0pblsmh901g",
          "sshKey: alibaba-ap-northeast-1-ns01-ns01-c6gca9qea7jr44dkavr0"
        ]
      }
    },
    {
      "connectionName": "alibaba-ap-south-1",
      "systemMessage": "",
      "elapsedTime": 913,
      "registerationOverview": {
        "vNet": 10,
        "securityGroup": 8,
        "sshKey": 7,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-south-1-vpc-a2dgm5btpqpss77d8fuda",
          "vNet: alibaba-ap-south-1-vpc-a2dxkk1qutbdbfqrjeof1",
          "vNet: alibaba-ap-south-1-vpc-a2dj0kv0jsbhfrrmjnp8x",
          "vNet: alibaba-ap-south-1-vpc-a2dyggf0zxtr9b3898hrs",
          "vNet: alibaba-ap-south-1-vpc-a2ddswhfqicbre8rglol6",
          "vNet: alibaba-ap-south-1-vpc-a2dqgr81ew84yd3yd29y6",
          "vNet: alibaba-ap-south-1-vpc-a2d7q3cyr9qxlxiyxjr3x",
          "vNet: alibaba-ap-south-1-vpc-a2ddi73m2blt5ahozgvzn",
          "vNet: alibaba-ap-south-1-vpc-a2dn01nbb14ow4t2rdyom",
          "vNet: alibaba-ap-south-1-vpc-a2dnyzduzgx97bvpkgmp7",
          "securityGroup: alibaba-ap-south-1-sg-a2dj3hkunqv31gsjfg9f",
          "securityGroup: alibaba-ap-south-1-sg-a2d4xk2xm858x5cwjsq0",
          "securityGroup: alibaba-ap-south-1-sg-a2d0dc15n1ouclrdec9d",
          "securityGroup: alibaba-ap-south-1-sg-a2d3bipsktcj7jyc5tqo",
          "securityGroup: alibaba-ap-south-1-sg-a2d2mlp9mri24syuxtu3",
          "securityGroup: alibaba-ap-south-1-sg-a2d2mlp9mri24syuxtu2",
          "securityGroup: alibaba-ap-south-1-sg-a2dexbj2rhquxpbjzqo0",
          "securityGroup: alibaba-ap-south-1-sg-a2d2mlp9mri24l2qhlxh",
          "sshKey: alibaba-ap-south-1-ali-ap-south-1-ihp002",
          "sshKey: alibaba-ap-south-1-ali-ap-south-1-chobobdec-02",
          "sshKey: alibaba-ap-south-1-ali-ap-south-1-suhyun01",
          "sshKey: alibaba-ap-south-1-ali-ap-south-1-limsg",
          "sshKey: alibaba-ap-south-1-e1-alibab-c5psc8l43424jhjo3ak0",
          "sshKey: alibaba-ap-south-1-e1-alibab-c6au9ht434207t772kj0",
          "sshKey: alibaba-ap-south-1-barista-a-c6bemugvn0pblsmh8vdg"
        ]
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-1",
      "systemMessage": "",
      "elapsedTime": 760,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-southeast-1-vpc-t4nftbj7764cbrpskqpsb",
          "vNet: alibaba-ap-southeast-1-vpc-t4n3y8bo3rx2elerm1pro",
          "vNet: alibaba-ap-southeast-1-vpc-t4n39l18rv9mrtwljh3mp",
          "vNet: alibaba-ap-southeast-1-vpc-t4ndb3vrpqjndeif3fy80",
          "vNet: alibaba-ap-southeast-1-vpc-t4nk0apxuom893ohnqrij",
          "securityGroup: alibaba-ap-southeast-1-sg-t4n7qao5l23t6qlo7g27",
          "securityGroup: alibaba-ap-southeast-1-sg-t4n2r37at459bsr2udhe",
          "securityGroup: alibaba-ap-southeast-1-sg-t4ndowfkjeuqfsrnaw5m",
          "sshKey: alibaba-ap-southeast-1-e1-alibab-c5pscd543424jhjo3am0",
          "sshKey: alibaba-ap-southeast-1-e1-alibab-c6au9ll434207t772kl0"
        ]
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-2",
      "systemMessage": "",
      "elapsedTime": 762,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-southeast-2-vpc-p0w3304h20ibjiizvzdjr",
          "vNet: alibaba-ap-southeast-2-vpc-p0wbovn4xy2ijoet3yo06",
          "vNet: alibaba-ap-southeast-2-vpc-p0wvham4d82v1t7r1ibpe",
          "vNet: alibaba-ap-southeast-2-vpc-p0wuywvb971n7dk5t0hoa",
          "vNet: alibaba-ap-southeast-2-vpc-p0wkrx5pjnufcwsrcwi8y",
          "securityGroup: alibaba-ap-southeast-2-sg-p0w5sqggr2480k13q1cy",
          "securityGroup: alibaba-ap-southeast-2-sg-p0wca5adi7nidu7ye2r2",
          "sshKey: alibaba-ap-southeast-2-e1-alibab-c5pscit43424jhjo3ao0",
          "sshKey: alibaba-ap-southeast-2-e1-alibab-c6au9rd434207t772kn0"
        ]
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-3",
      "systemMessage": "",
      "elapsedTime": 752,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-southeast-3-vpc-8ps5zytirl9irth4vdn7u",
          "vNet: alibaba-ap-southeast-3-vpc-8ps9btcrqc6w4ffijn5ru",
          "vNet: alibaba-ap-southeast-3-vpc-8psn4j5frmtleulwygcf8",
          "vNet: alibaba-ap-southeast-3-vpc-8psvsu89sz86s1pir481s",
          "vNet: alibaba-ap-southeast-3-vpc-8pstbo9jomy4giw3ryv2g",
          "securityGroup: alibaba-ap-southeast-3-sg-8psahcwxut4phsnr6eul",
          "securityGroup: alibaba-ap-southeast-3-sg-8psid8vw3pq1xrxbmgto",
          "sshKey: alibaba-ap-southeast-3-e1-alibab-c5pscm543424jhjo3aq0",
          "sshKey: alibaba-ap-southeast-3-e1-alibab-c6au9ut434207t772kp0"
        ]
      }
    },
    {
      "connectionName": "alibaba-ap-southeast-5",
      "systemMessage": "",
      "elapsedTime": 714,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-ap-southeast-5-vpc-k1akejz55hl6sgt5qd967",
          "vNet: alibaba-ap-southeast-5-vpc-k1aoe93rz56y4tf9ygn4v",
          "vNet: alibaba-ap-southeast-5-vpc-k1amkeef88qiorc83m77v",
          "vNet: alibaba-ap-southeast-5-vpc-k1a49oq37r0h8qocu285x",
          "vNet: alibaba-ap-southeast-5-vpc-k1aqxe5q3gim6staoxx8t",
          "securityGroup: alibaba-ap-southeast-5-sg-k1aiw67vd898cywnkzf8",
          "securityGroup: alibaba-ap-southeast-5-sg-k1a8qs4asllnijxm2enb",
          "sshKey: alibaba-ap-southeast-5-e1-alibab-c5pscol43424jhjo3as0",
          "sshKey: alibaba-ap-southeast-5-e1-alibab-c6aua1d434207t772kr0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-beijing",
      "systemMessage": "",
      "elapsedTime": 895,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 4,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-beijing-vpc-2zexrx06j0r42k73mde46",
          "vNet: alibaba-cn-beijing-vpc-2zep9qv2l1aav5mp10op5",
          "vNet: alibaba-cn-beijing-vpc-2zef6ddirigpjb717n8rz",
          "vNet: alibaba-cn-beijing-vpc-2zeaqshhv5yxonaabze2m",
          "vNet: alibaba-cn-beijing-vpc-2zea7hzv3qx4x6jsfgv8l",
          "vNet: alibaba-cn-beijing-vpc-2zexo5h3xwpptoozvx828",
          "vNet: alibaba-cn-beijing-vpc-2zeisfd4ipfhtr2x6x756",
          "securityGroup: alibaba-cn-beijing-sg-2ze9mgpkb99gy9ny0cjh",
          "securityGroup: alibaba-cn-beijing-sg-2ze0jazgwtuvzuuccz5k",
          "securityGroup: alibaba-cn-beijing-sg-2zeajl56rl9p0a7dczgc",
          "securityGroup: alibaba-cn-beijing-sg-2ze4mclb8upsuxphyzgo",
          "sshKey: alibaba-cn-beijing-shson-etri",
          "sshKey: alibaba-cn-beijing-alibaba-cn-beijing-shson03",
          "sshKey: alibaba-cn-beijing-e1-alibab-c5psdst43424jhjo3bc0",
          "sshKey: alibaba-cn-beijing-e1-alibab-c6aub8d434207t772lb0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-chengdu",
      "systemMessage": "",
      "elapsedTime": 793,
      "registerationOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-chengdu-vpc-2vc63b3srewd327e53w40",
          "vNet: alibaba-cn-chengdu-vpc-2vc7tuhb741r05sd3e0ww",
          "vNet: alibaba-cn-chengdu-vpc-2vc1aefa1s82e55t5007f",
          "vNet: alibaba-cn-chengdu-vpc-2vckk4pq3hfku8mov8bvr",
          "vNet: alibaba-cn-chengdu-vpc-2vc9iyeha55mwf231h2i3",
          "vNet: alibaba-cn-chengdu-vpc-2vcdokss1l91l9u85khtv",
          "securityGroup: alibaba-cn-chengdu-sg-2vca1dhcvfc2ozoote4c",
          "securityGroup: alibaba-cn-chengdu-sg-2vcef0wooamp1d3dyhvb",
          "sshKey: alibaba-cn-chengdu-e1-alibab-c5psf0l43424jhjo3bq0",
          "sshKey: alibaba-cn-chengdu-e1-alibab-c6aucod434207t772lp0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-guangzhou",
      "systemMessage": "",
      "elapsedTime": 752,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-guangzhou-vpc-7xvdr4ccd7bk5vsedyplr",
          "vNet: alibaba-cn-guangzhou-vpc-7xvbpr3e8mb5br3vn4bgz",
          "vNet: alibaba-cn-guangzhou-vpc-7xv7jtrddehb515zmstei",
          "vNet: alibaba-cn-guangzhou-vpc-7xvor9zotzpaajw5s7hjz",
          "vNet: alibaba-cn-guangzhou-vpc-7xv877wb7kc1id0pffi25",
          "securityGroup: alibaba-cn-guangzhou-sg-7xv620029d92fieobxii",
          "securityGroup: alibaba-cn-guangzhou-sg-7xv0o8fgkgdixhszzq3k",
          "sshKey: alibaba-cn-guangzhou-e1-alibab-c5psf9d43424jhjo3bu0",
          "sshKey: alibaba-cn-guangzhou-e1-alibab-c6aud7t434207t772lt0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-hangzhou",
      "systemMessage": "",
      "elapsedTime": 842,
      "registerationOverview": {
        "vNet": 6,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-hangzhou-vpc-bp13hx7dt93w2z8dxejee",
          "vNet: alibaba-cn-hangzhou-vpc-bp1n009b3gun6jpmr8d9r",
          "vNet: alibaba-cn-hangzhou-vpc-bp1fg5s0kl0joal2c0dmj",
          "vNet: alibaba-cn-hangzhou-vpc-bp114vhawpvfkzu1sdj0n",
          "vNet: alibaba-cn-hangzhou-vpc-bp1o8t0my7fa1oy0ijfmf",
          "vNet: alibaba-cn-hangzhou-vpc-bp1ww7aalo3xr9x3a0rzg",
          "securityGroup: alibaba-cn-hangzhou-sg-bp15bvjkdd0etxg9cym9",
          "securityGroup: alibaba-cn-hangzhou-sg-bp11pgy1lcrv3dfotilg",
          "securityGroup: alibaba-cn-hangzhou-sg-bp13sqrfo7e5mjgj22p6",
          "sshKey: alibaba-cn-hangzhou-e1-alibab-c5psegl43424jhjo3bk0",
          "sshKey: alibaba-cn-hangzhou-e1-alibab-c6auc5t434207t772lj0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-heyuan",
      "systemMessage": "",
      "elapsedTime": 796,
      "registerationOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-heyuan-vpc-f8z9bgsumbukokgv9mbfd",
          "vNet: alibaba-cn-heyuan-vpc-f8zabrr5zorcvwv1a8c2i",
          "vNet: alibaba-cn-heyuan-vpc-f8zumpt4t51qvn3t4b79q",
          "vNet: alibaba-cn-heyuan-vpc-f8zpshiypfdwuqdsvzrc5",
          "vNet: alibaba-cn-heyuan-vpc-f8ztozthqu7ebl9qfthgv",
          "vNet: alibaba-cn-heyuan-vpc-f8zwv2lrj8m88dv9ihgu9",
          "securityGroup: alibaba-cn-heyuan-sg-f8z2bt4oode28ginfozm",
          "securityGroup: alibaba-cn-heyuan-sg-f8zbo1wv4ol2mloimpzt",
          "sshKey: alibaba-cn-heyuan-e1-alibab-c5pserd43424jhjo3bo0",
          "sshKey: alibaba-cn-heyuan-e1-alibab-c6auckl434207t772ln0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-hongkong",
      "systemMessage": "",
      "elapsedTime": 847,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-hongkong-vpc-j6cxkt64z8dhtsfqzpvf1",
          "vNet: alibaba-cn-hongkong-vpc-j6ckbr9xf9bekabmfi9mi",
          "vNet: alibaba-cn-hongkong-vpc-j6c7r58rdda4fxqh56bi7",
          "vNet: alibaba-cn-hongkong-vpc-j6cmt0a9t8na5qv51djxs",
          "vNet: alibaba-cn-hongkong-vpc-j6cgp9weegwy9tbc9xulw",
          "vNet: alibaba-cn-hongkong-vpc-j6c7i2b97sgfnlwlhrp90",
          "vNet: alibaba-cn-hongkong-vpc-j6chkvbydq54zy85rmsn6",
          "securityGroup: alibaba-cn-hongkong-sg-j6c73hs8ypt4wy26beov",
          "securityGroup: alibaba-cn-hongkong-sg-j6c8l1o9y83sw72bo1fn",
          "sshKey: alibaba-cn-hongkong-e1-alibab-c5psdj543424jhjo3b80",
          "sshKey: alibaba-cn-hongkong-e1-alibab-c6auaql434207t772l70"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-huhehaote",
      "systemMessage": "",
      "elapsedTime": 747,
      "registerationOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 3,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-huhehaote-vpc-hp3ev406nj90a5s4zyi35",
          "vNet: alibaba-cn-huhehaote-vpc-hp3h61onsyvyy3kchtipp",
          "vNet: alibaba-cn-huhehaote-vpc-hp3g1y3mbwv84d83pqyeb",
          "vNet: alibaba-cn-huhehaote-vpc-hp3iaatf3542gwivt7uqx",
          "vNet: alibaba-cn-huhehaote-vpc-hp374zbkwsjk84rk5umc3",
          "vNet: alibaba-cn-huhehaote-vpc-hp3nxjkfxn5x8vqbcson9",
          "securityGroup: alibaba-cn-huhehaote-sg-hp3h226600kq9de5bt4j",
          "securityGroup: alibaba-cn-huhehaote-sg-hp35ucwnll0vq3qd34bz",
          "sshKey: alibaba-cn-huhehaote-alibaba-cn-huhehaote-shson07",
          "sshKey: alibaba-cn-huhehaote-e1-alibab-c5psect43424jhjo3bi0",
          "sshKey: alibaba-cn-huhehaote-e1-alibab-c6aubv5434207t772lh0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-qingdao",
      "systemMessage": "",
      "elapsedTime": 896,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-qingdao-vpc-m5ei131qq9pii32od2zii",
          "vNet: alibaba-cn-qingdao-vpc-m5elqqo26l4bdjgqcvtqq",
          "vNet: alibaba-cn-qingdao-vpc-m5emptg574nevp03buoll",
          "vNet: alibaba-cn-qingdao-vpc-m5eiilblg7k1xuent1co8",
          "vNet: alibaba-cn-qingdao-vpc-m5eoe1d8g9yfv3tecxp2i",
          "vNet: alibaba-cn-qingdao-vpc-m5eka34fkyzc5ez4fc4rt",
          "vNet: alibaba-cn-qingdao-vpc-m5e5zyfu0dds9slm26vjk",
          "securityGroup: alibaba-cn-qingdao-sg-m5ebuw7wu0p5u3mldv7i",
          "securityGroup: alibaba-cn-qingdao-sg-m5e1gsrukoi0zkb2tx6n",
          "securityGroup: alibaba-cn-qingdao-sg-m5e9bcapr3djx5c5iha7",
          "securityGroup: alibaba-cn-qingdao-sg-m5eca7jric8rdnnwptuh",
          "sshKey: alibaba-cn-qingdao-e1-alibab-c5pse2l43424jhjo3be0",
          "sshKey: alibaba-cn-qingdao-e1-alibab-c6aubed434207t772ld0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-shanghai",
      "systemMessage": "",
      "elapsedTime": 705,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-shanghai-vpc-uf6o0h9todrm1q5wmwyk5",
          "vNet: alibaba-cn-shanghai-vpc-uf6m0g7zcynm6chulxglk",
          "vNet: alibaba-cn-shanghai-vpc-uf6y761pa4oqa8tqbk3dq",
          "vNet: alibaba-cn-shanghai-vpc-uf6305zpymod4b012eicg",
          "vNet: alibaba-cn-shanghai-vpc-uf6otgq1ejlac8f9d7l4z",
          "securityGroup: alibaba-cn-shanghai-sg-uf6944wryo9dwhzwg13s",
          "securityGroup: alibaba-cn-shanghai-sg-uf6h7p2fgk6sifdb8n9t",
          "sshKey: alibaba-cn-shanghai-e1-alibab-c5psdnd43424jhjo3ba0",
          "sshKey: alibaba-cn-shanghai-e1-alibab-c6aub0t434207t772l90"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-shenz",
      "systemMessage": "",
      "elapsedTime": 852,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-shenz-vpc-wz9kncqmeafodfdpojqve",
          "vNet: alibaba-cn-shenz-vpc-wz9rwvi1msfk9gnqllraj",
          "vNet: alibaba-cn-shenz-vpc-wz9tm8qsouafg7bbhhn89",
          "vNet: alibaba-cn-shenz-vpc-wz9d1tafana0ndslzl3ti",
          "vNet: alibaba-cn-shenz-vpc-wz920afbxpkmjztd7bfw1",
          "vNet: alibaba-cn-shenz-vpc-wz95bwhy8k04helep26jd",
          "vNet: alibaba-cn-shenz-vpc-wz9ahzbfelvtar7qnayed",
          "securityGroup: alibaba-cn-shenz-sg-wz9d2q7oyizx7unn18uh",
          "securityGroup: alibaba-cn-shenz-sg-wz95g7tyywrr7ilgz4jq",
          "sshKey: alibaba-cn-shenz-e1-alibab-c5pseld43424jhjo3bm0",
          "sshKey: alibaba-cn-shenz-e1-alibab-c6auccd434207t772ll0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-wulanchabu",
      "systemMessage": "",
      "elapsedTime": 845,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 3,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-wulanchabu-vpc-0jllxchhu9z18ic5pxocc",
          "vNet: alibaba-cn-wulanchabu-vpc-0jlhgmw6il7ccqfzmxkl4",
          "vNet: alibaba-cn-wulanchabu-vpc-0jlw2yzd2vuujuxnfsw9r",
          "vNet: alibaba-cn-wulanchabu-vpc-0jlam94124gcbwmcyilfv",
          "vNet: alibaba-cn-wulanchabu-vpc-0jl1gbp23s9bd26c9yxc4",
          "vNet: alibaba-cn-wulanchabu-vpc-0jlxb6akg2ra67s0efjtz",
          "vNet: alibaba-cn-wulanchabu-vpc-0jlsghlu1v8q2wy12wego",
          "securityGroup: alibaba-cn-wulanchabu-sg-0jl4re0tu4w5q40act3h",
          "securityGroup: alibaba-cn-wulanchabu-sg-0jlg1b9vdao9ezjydmhw",
          "securityGroup: alibaba-cn-wulanchabu-sg-0jl353fhiw9k86dcofv1",
          "sshKey: alibaba-cn-wulanchabu-e1-alibab-c5psf5d43424jhjo3bs0",
          "sshKey: alibaba-cn-wulanchabu-e1-alibab-c6aud1t434207t772lr0"
        ]
      }
    },
    {
      "connectionName": "alibaba-cn-zhangjiakou",
      "systemMessage": "",
      "elapsedTime": 786,
      "registerationOverview": {
        "vNet": 6,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-cn-zhangjiakou-vpc-8vbrkbvbx6k9erj05frtu",
          "vNet: alibaba-cn-zhangjiakou-vpc-8vbt0fjy5xtd36h7c1pyd",
          "vNet: alibaba-cn-zhangjiakou-vpc-8vb32ulwv68h6v97ho9vm",
          "vNet: alibaba-cn-zhangjiakou-vpc-8vbhg822zyjcyzx41ndor",
          "vNet: alibaba-cn-zhangjiakou-vpc-8vbms85srcyghoerpu06n",
          "vNet: alibaba-cn-zhangjiakou-vpc-8vb7yamwsfedyqtixc5tt",
          "securityGroup: alibaba-cn-zhangjiakou-sg-8vbgaixknfz6bns2gt8r",
          "securityGroup: alibaba-cn-zhangjiakou-sg-8vbci3pyfwvxghi0gfgw",
          "sshKey: alibaba-cn-zhangjiakou-e1-alibab-c5pse8l43424jhjo3bg0",
          "sshKey: alibaba-cn-zhangjiakou-e1-alibab-c6aubll434207t772lf0"
        ]
      }
    },
    {
      "connectionName": "alibaba-eu-central-1",
      "systemMessage": "",
      "elapsedTime": 751,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-eu-central-1-vpc-gw8jgohfzgig2cqh3bahk",
          "vNet: alibaba-eu-central-1-vpc-gw8rpy80u2s43fwtjbdww",
          "vNet: alibaba-eu-central-1-vpc-gw8jk0tn3i2i2kkqt5u0q",
          "vNet: alibaba-eu-central-1-vpc-gw8gyg8okcrgyg6u89zwu",
          "vNet: alibaba-eu-central-1-vpc-gw8w5wh0rv9jqoukb6mx0",
          "securityGroup: alibaba-eu-central-1-sg-gw89fzxovsbll22bfemv",
          "securityGroup: alibaba-eu-central-1-sg-gw81z641z0hoh190yvn2",
          "sshKey: alibaba-eu-central-1-e1-alibab-c5psd6t43424jhjo3b20",
          "sshKey: alibaba-eu-central-1-e1-alibab-c6auaf5434207t772l10"
        ]
      }
    },
    {
      "connectionName": "alibaba-eu-west-1",
      "systemMessage": "",
      "elapsedTime": 757,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-eu-west-1-vpc-d7oybofcl379t8ecek316",
          "vNet: alibaba-eu-west-1-vpc-d7ob7pvcl7q0hmmyvu473",
          "vNet: alibaba-eu-west-1-vpc-d7otaglhvtvup0glk1ohq",
          "vNet: alibaba-eu-west-1-vpc-d7o5ntewrd9mhr91xcc93",
          "vNet: alibaba-eu-west-1-vpc-d7oqp6z20m2h0f0kgh8g9",
          "securityGroup: alibaba-eu-west-1-sg-d7o5igkzlheqx6nwzyb5",
          "securityGroup: alibaba-eu-west-1-sg-d7o3hcb0pefth93u6236",
          "sshKey: alibaba-eu-west-1-e1-alibab-c5psdal43424jhjo3b40",
          "sshKey: alibaba-eu-west-1-e1-alibab-c6auail434207t772l30"
        ]
      }
    },
    {
      "connectionName": "alibaba-me-east-1",
      "systemMessage": "",
      "elapsedTime": 698,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-me-east-1-vpc-eb3lh4x9xoh10rf7t93n9",
          "vNet: alibaba-me-east-1-vpc-eb3bckphoa7lwkkfk18jb",
          "vNet: alibaba-me-east-1-vpc-eb3eisynh7lrr89yyj35h",
          "vNet: alibaba-me-east-1-vpc-eb3k16q1natfsknonuchq",
          "vNet: alibaba-me-east-1-vpc-eb3dhfqacmbomq2rrx7sr",
          "securityGroup: alibaba-me-east-1-sg-eb34l0b8o2760b9efjvc",
          "securityGroup: alibaba-me-east-1-sg-eb3giaugigvwkijhk06b",
          "sshKey: alibaba-me-east-1-e1-alibab-c5psdel43424jhjo3b60",
          "sshKey: alibaba-me-east-1-e1-alibab-c6auamd434207t772l50"
        ]
      }
    },
    {
      "connectionName": "alibaba-us-east-1",
      "systemMessage": "",
      "elapsedTime": 757,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 2,
        "sshKey": 2,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-us-east-1-vpc-0xiy7pq6fryrek01e4hll",
          "vNet: alibaba-us-east-1-vpc-0xiayab3mwdynyrlwynzz",
          "vNet: alibaba-us-east-1-vpc-0xiuidmk67zujv073076x",
          "vNet: alibaba-us-east-1-vpc-0xi8z8oqo3byjw4dbdrbj",
          "vNet: alibaba-us-east-1-vpc-0xikgfe3vp8trxuo5nbvo",
          "securityGroup: alibaba-us-east-1-sg-0xiacf3u5y9k306hffs7",
          "securityGroup: alibaba-us-east-1-sg-0xi0ephck4n9y3xft08f",
          "sshKey: alibaba-us-east-1-e1-alibab-c5psd2l43424jhjo3b00",
          "sshKey: alibaba-us-east-1-e1-alibab-c6auab5434207t772kv0"
        ]
      }
    },
    {
      "connectionName": "alibaba-us-west-1",
      "systemMessage": "",
      "elapsedTime": 48,
      "registerationOverview": {
        "vNet": 7,
        "securityGroup": 4,
        "sshKey": 4,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: alibaba-us-west-1-vpc-rj9e82j3e06dv9zcszxz0",
          "vNet: alibaba-us-west-1-vpc-rj9068ohdq16iil3en0g2",
          "vNet: alibaba-us-west-1-vpc-rj9t37sb5e0ckmn0khv7h",
          "vNet: alibaba-us-west-1-vpc-rj9ybe57i7o81lvtbri55",
          "vNet: alibaba-us-west-1-vpc-rj9qanoubad8mny9vexw4",
          "vNet: alibaba-us-west-1-vpc-rj9kec8lqaafk7glh0h8v",
          "vNet: alibaba-us-west-1-vpc-rj98crczaonwafnhggj27",
          "securityGroup: alibaba-us-west-1-sg-rj932kqny0b6vhlq5s80",
          "securityGroup: alibaba-us-west-1-sg-rj9etajd439vg5ll2xbn",
          "securityGroup: alibaba-us-west-1-sg-rj9cptoov44mqx9icovu",
          "securityGroup: alibaba-us-west-1-sg-rj93qh8xxif5mfgi53e5",
          "sshKey: alibaba-us-west-1-alibaba-us-west-1",
          "sshKey: alibaba-us-west-1-e1-alibab-c5pscsd43424jhjo3au0",
          "sshKey: alibaba-us-west-1-e1-alibab-c6aua4t434207t772kt0",
          "sshKey: alibaba-us-west-1-barista-a-c6ben4gvn0pblsmh8ve0"
        ]
      }
    },
    {
      "connectionName": "aws-af-south-1",
      "systemMessage": "",
      "elapsedTime": 833,
      "registerationOverview": {
        "vNet": 10,
        "securityGroup": 15,
        "sshKey": 3,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-af-south-1-vpc-07eb408033fdc4b7c",
          "vNet: aws-af-south-1-vpc-edae4384",
          "vNet: aws-af-south-1-vpc-009d7f4ece4d09b5f",
          "vNet: aws-af-south-1-vpc-0e6d03cc171678e4b",
          "vNet: aws-af-south-1-vpc-09d967f7ab48fa0c8",
          "vNet: aws-af-south-1-vpc-0586e6af375e00836",
          "vNet: aws-af-south-1-vpc-03ac70771a32457d3",
          "vNet: aws-af-south-1-vpc-0d9065905f3e74ac3",
          "vNet: aws-af-south-1-vpc-055acb96837d09443",
          "vNet: aws-af-south-1-vpc-06a6e0ea19d55a424",
          "securityGroup: aws-af-south-1-sg-001ecbccd470d229b",
          "securityGroup: aws-af-south-1-sg-0282a898c3bf79f7a",
          "securityGroup: aws-af-south-1-sg-0336f312e18f116b7",
          "securityGroup: aws-af-south-1-sg-06ab6c48fb998ef0f",
          "securityGroup: aws-af-south-1-sg-06e1e393b68a7aaf8",
          "securityGroup: aws-af-south-1-sg-073ea082d7ac7b9de",
          "securityGroup: aws-af-south-1-sg-07fe0afcbd99769e5",
          "securityGroup: aws-af-south-1-sg-0912b51aec35e7f11",
          "securityGroup: aws-af-south-1-sg-094bbb47e3f60a3ad",
          "securityGroup: aws-af-south-1-sg-09f4b5b450aabf99c",
          "securityGroup: aws-af-south-1-sg-0b4b1b54b65cdcb9a",
          "securityGroup: aws-af-south-1-sg-0c24279ac8986557d",
          "securityGroup: aws-af-south-1-sg-0d63c1aef345fb7ba",
          "securityGroup: aws-af-south-1-sg-0fb32c8fd609c877a",
          "securityGroup: aws-af-south-1-sg-e107d18b",
          "sshKey: aws-af-south-1-aws-af-south-1",
          "sshKey: aws-af-south-1-e1-aws-af-c5psc2t43424jhjo3ae0",
          "sshKey: aws-af-south-1-e1-aws-af-c6au9cd434207t772kd0"
        ]
      }
    },
    {
      "connectionName": "aws-ap-east-1",
      "systemMessage": "",
      "elapsedTime": 886,
      "registerationOverview": {
        "vNet": 11,
        "securityGroup": 17,
        "sshKey": 5,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-east-1-vpc-02ce811d71b03891d",
          "vNet: aws-ap-east-1-vpc-b07090d9",
          "vNet: aws-ap-east-1-vpc-072de8f244dc9b0be",
          "vNet: aws-ap-east-1-vpc-0be942839880221d9",
          "vNet: aws-ap-east-1-vpc-012e83b73649592e7",
          "vNet: aws-ap-east-1-vpc-00a337bfda53dfa24",
          "vNet: aws-ap-east-1-vpc-078a597ad14f23341",
          "vNet: aws-ap-east-1-vpc-0f4d724d49cb51ef3",
          "vNet: aws-ap-east-1-vpc-0c1c9d5aff0eeeb93",
          "vNet: aws-ap-east-1-vpc-0eea02f478eac1a8f",
          "vNet: aws-ap-east-1-vpc-0062b92bd175bea1a",
          "securityGroup: aws-ap-east-1-sg-00a07bd6410429bd7",
          "securityGroup: aws-ap-east-1-sg-0245d8426e4329c3e",
          "securityGroup: aws-ap-east-1-sg-03183cdd1470846df",
          "securityGroup: aws-ap-east-1-sg-036379a6dddf842c2",
          "securityGroup: aws-ap-east-1-sg-0396b123f7aae4dab",
          "securityGroup: aws-ap-east-1-sg-043a857430c1020e2",
          "securityGroup: aws-ap-east-1-sg-0479025be10f595f9",
          "securityGroup: aws-ap-east-1-sg-049e24087f71953bc",
          "securityGroup: aws-ap-east-1-sg-06d4675eb3217b711",
          "securityGroup: aws-ap-east-1-sg-072817b1ea53e8eae",
          "securityGroup: aws-ap-east-1-sg-0731c325f25af0d1e",
          "securityGroup: aws-ap-east-1-sg-07605b5afc1a16dd2",
          "securityGroup: aws-ap-east-1-sg-08f81f0abe94b78e2",
          "securityGroup: aws-ap-east-1-sg-0955fc1a17da22ad5",
          "securityGroup: aws-ap-east-1-sg-0d2232891ac925e2a",
          "securityGroup: aws-ap-east-1-sg-0f059a2b3b4983af9",
          "securityGroup: aws-ap-east-1-sg-f276629b",
          "sshKey: aws-ap-east-1-sean-aws-ssh-key1",
          "sshKey: aws-ap-east-1-aws-ap-east-1",
          "sshKey: aws-ap-east-1-e1-aws-ap-c5psbvl43424jhjo3aa0",
          "sshKey: aws-ap-east-1-e1-aws-ap-c6au995434207t772k90",
          "sshKey: aws-ap-east-1-lb-ns-k-a-c60dqqft5mjhe0gmfeng"
        ]
      }
    },
    {
      "connectionName": "aws-ap-northeast-1",
      "systemMessage": "",
      "elapsedTime": 822,
      "registerationOverview": {
        "vNet": 5,
        "securityGroup": 18,
        "sshKey": 13,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-northeast-1-vpc-0f57785640d01e691",
          "vNet: aws-ap-northeast-1-vpc-00c99edad0f6d6cf6",
          "vNet: aws-ap-northeast-1-vpc-025dfc2ab4e604385",
          "vNet: aws-ap-northeast-1-vpc-0c616cb406f46f778",
          "vNet: aws-ap-northeast-1-vpc-118f9875",
          "securityGroup: aws-ap-northeast-1-sg-03c7937e62a57670f",
          "securityGroup: aws-ap-northeast-1-sg-03e77059deb060fe2",
          "securityGroup: aws-ap-northeast-1-sg-0651ee5f9c85a40fc",
          "securityGroup: aws-ap-northeast-1-sg-0710c736697a8c521",
          "securityGroup: aws-ap-northeast-1-sg-0792b567678012b8e",
          "securityGroup: aws-ap-northeast-1-sg-0811c966e24b4767a",
          "securityGroup: aws-ap-northeast-1-sg-099110bc4ed4722e7",
          "securityGroup: aws-ap-northeast-1-sg-09a74d1d36408dfac",
          "securityGroup: aws-ap-northeast-1-sg-0ae84c740481e9e67",
          "securityGroup: aws-ap-northeast-1-sg-0af8ada2d615835bc",
          "securityGroup: aws-ap-northeast-1-sg-0b04881cf50a4e073",
          "securityGroup: aws-ap-northeast-1-sg-0b2a0692eea1dd83e",
          "securityGroup: aws-ap-northeast-1-sg-0b42ff95610d7617b",
          "securityGroup: aws-ap-northeast-1-sg-0b49a0b8dd3033ba9",
          "securityGroup: aws-ap-northeast-1-sg-0bed1375738e24ce6",
          "securityGroup: aws-ap-northeast-1-sg-0db4ea3e2ee1c5022",
          "securityGroup: aws-ap-northeast-1-sg-0f79637a350a19141",
          "securityGroup: aws-ap-northeast-1-sg-cd1410ab",
          "sshKey: aws-ap-northeast-1-etri-csb-shson-key-japan",
          "sshKey: aws-ap-northeast-1-aws-ap-ne-1-game04",
          "sshKey: aws-ap-northeast-1-aws-ap-no-c5vqhrft5mjga178qjc0",
          "sshKey: aws-ap-northeast-1-aws-ap-northeast-1",
          "sshKey: aws-ap-northeast-1-cb-mcks-n-c8phi8os2hsaglan2psg",
          "sshKey: aws-ap-northeast-1-cb-operator",
          "sshKey: aws-ap-northeast-1-e1-aws-ap-c5psbe543424jhjo39g0",
          "sshKey: aws-ap-northeast-1-e1-aws-ap-c6au8nd434207t772jf0",
          "sshKey: aws-ap-northeast-1-k-aws-ap-c5vsb9vt5mjhe0gmfed0",
          "sshKey: aws-ap-northeast-1-lb-ns-k-a-c62g9lft5mjrqv44j3tg",
          "sshKey: aws-ap-northeast-1-mcb-keypair-powerkim",
          "sshKey: aws-ap-northeast-1-powerkim-c6s43ent5mjqn1s381e0",
          "sshKey: aws-ap-northeast-1-powerkim-tokyo"
        ]
      }
    },
    {
      "connectionName": "aws-ap-northeast-2",
      "systemMessage": "",
      "elapsedTime": 937,
      "registerationOverview": {
        "vNet": 20,
        "securityGroup": 116,
        "sshKey": 54,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-northeast-2-vpc-0648739c1f9f8e375",
          "vNet: aws-ap-northeast-2-vpc-08c50231fcbba1c6e",
          "vNet: aws-ap-northeast-2-vpc-03e35b4a37fff3b8d",
          "vNet: aws-ap-northeast-2-vpc-0e1a72fb1fb96c7fd",
          "vNet: aws-ap-northeast-2-vpc-0df6c04ab5cdf9b47",
          "vNet: aws-ap-northeast-2-vpc-0f1702b48dc711a10",
          "vNet: aws-ap-northeast-2-vpc-03c219d59aeabbcf2",
          "vNet: aws-ap-northeast-2-vpc-06fe1ac4fce0fb16a",
          "vNet: aws-ap-northeast-2-vpc-0fc92ad7acd70806e",
          "vNet: aws-ap-northeast-2-vpc-23ed0a4b",
          "vNet: aws-ap-northeast-2-vpc-0b3ea7cc1ca7798c6",
          "vNet: aws-ap-northeast-2-vpc-0a1ffc1989020eac0",
          "vNet: aws-ap-northeast-2-vpc-052385635f2e4bebb",
          "vNet: aws-ap-northeast-2-vpc-09ac0de78ede4f002",
          "vNet: aws-ap-northeast-2-vpc-0db976fa486671137",
          "vNet: aws-ap-northeast-2-vpc-02d4b3e3d638df874",
          "vNet: aws-ap-northeast-2-vpc-0f547cea304d97552",
          "vNet: aws-ap-northeast-2-vpc-09dfe5544fefdf7c5",
          "vNet: aws-ap-northeast-2-vpc-016ded67fbcc60b87",
          "vNet: aws-ap-northeast-2-vpc-00d550ca97d9837af",
          "securityGroup: aws-ap-northeast-2-sg-003d5087363a732d5",
          "securityGroup: aws-ap-northeast-2-sg-005473be27528d375",
          "securityGroup: aws-ap-northeast-2-sg-007d82443ed24b488",
          "securityGroup: aws-ap-northeast-2-sg-0085510df240155aa",
          "securityGroup: aws-ap-northeast-2-sg-00ac4333eaca00365",
          "securityGroup: aws-ap-northeast-2-sg-00beb0cba1dcf37ad",
          "securityGroup: aws-ap-northeast-2-sg-00c343f65152cb473",
          "securityGroup: aws-ap-northeast-2-sg-00c6ee8f09a25b00f",
          "securityGroup: aws-ap-northeast-2-sg-00f77e596a005ae37",
          "securityGroup: aws-ap-northeast-2-sg-0124fed7bfe8c0a5a",
          "securityGroup: aws-ap-northeast-2-sg-01a8c4e8dfb139652",
          "securityGroup: aws-ap-northeast-2-sg-01b1d910946954a24",
          "securityGroup: aws-ap-northeast-2-sg-023e0db2d387675f7",
          "securityGroup: aws-ap-northeast-2-sg-02442a0715b390876",
          "securityGroup: aws-ap-northeast-2-sg-0283a208935403534",
          "securityGroup: aws-ap-northeast-2-sg-029b30c96c4b6e1bd",
          "securityGroup: aws-ap-northeast-2-sg-029c7571ffdb5bbb6",
          "securityGroup: aws-ap-northeast-2-sg-02a3aa41f3aaf39e5",
          "securityGroup: aws-ap-northeast-2-sg-02cc0a6e6a09b723a",
          "securityGroup: aws-ap-northeast-2-sg-02f96aef769cec710",
          "securityGroup: aws-ap-northeast-2-sg-03181680b1dd43a11",
          "securityGroup: aws-ap-northeast-2-sg-031dc0acb208c0bf5",
          "securityGroup: aws-ap-northeast-2-sg-03203c203ad45ef90",
          "securityGroup: aws-ap-northeast-2-sg-03632a5e7bf7cd03b",
          "securityGroup: aws-ap-northeast-2-sg-036ac09400222be87",
          "securityGroup: aws-ap-northeast-2-sg-037d94f5a5ec039c1",
          "securityGroup: aws-ap-northeast-2-sg-03d39c76996c94f21",
          "securityGroup: aws-ap-northeast-2-sg-03fbfcfc96dd92e95",
          "securityGroup: aws-ap-northeast-2-sg-0426509d5e0c84f03",
          "securityGroup: aws-ap-northeast-2-sg-046a9be9dc3394a66",
          "securityGroup: aws-ap-northeast-2-sg-04c1c9c0e97125be9",
          "securityGroup: aws-ap-northeast-2-sg-04c7cf0541ec33431",
          "securityGroup: aws-ap-northeast-2-sg-04f164fba5ef68ee8",
          "securityGroup: aws-ap-northeast-2-sg-04f165ccfa0be754a",
          "securityGroup: aws-ap-northeast-2-sg-050409b8964a1a656",
          "securityGroup: aws-ap-northeast-2-sg-052575b23159ced84",
          "securityGroup: aws-ap-northeast-2-sg-05259b4d98d9b7002",
          "securityGroup: aws-ap-northeast-2-sg-05311f34ad895ee3f",
          "securityGroup: aws-ap-northeast-2-sg-054999cb82ac6b815",
          "securityGroup: aws-ap-northeast-2-sg-05884f25ec2eb5f87",
          "securityGroup: aws-ap-northeast-2-sg-059a81df1b4380f65",
          "securityGroup: aws-ap-northeast-2-sg-059c535940f6bf228",
          "securityGroup: aws-ap-northeast-2-sg-06dacacdefd97c554",
          "securityGroup: aws-ap-northeast-2-sg-07325b643b0adf3bb",
          "securityGroup: aws-ap-northeast-2-sg-074d20a4546c993d2",
          "securityGroup: aws-ap-northeast-2-sg-076a0ea3b2cc88f16",
          "securityGroup: aws-ap-northeast-2-sg-07ca647d3facb2298",
          "securityGroup: aws-ap-northeast-2-sg-07dfb097abfc99d0e",
          "securityGroup: aws-ap-northeast-2-sg-07ff296354e2518a6",
          "securityGroup: aws-ap-northeast-2-sg-08506db7110a58271",
          "securityGroup: aws-ap-northeast-2-sg-087b818877386fa59",
          "securityGroup: aws-ap-northeast-2-sg-08bd014b5e4301625",
          "securityGroup: aws-ap-northeast-2-sg-08ce9d1408da9c7b3",
          "securityGroup: aws-ap-northeast-2-sg-08cf36a0e86d459d2",
          "securityGroup: aws-ap-northeast-2-sg-090374bc62661b2f5",
          "securityGroup: aws-ap-northeast-2-sg-091d4af4850a6cc41",
          "securityGroup: aws-ap-northeast-2-sg-0933dac70179bbad6",
          "securityGroup: aws-ap-northeast-2-sg-097a6411f97f21b74",
          "securityGroup: aws-ap-northeast-2-sg-097c784fcd75f06a3",
          "securityGroup: aws-ap-northeast-2-sg-097eb1616729ec44b",
          "securityGroup: aws-ap-northeast-2-sg-09b81fc2e26d79aa2",
          "securityGroup: aws-ap-northeast-2-sg-09f5129e99fe9a374",
          "securityGroup: aws-ap-northeast-2-sg-0a0d8842348b7ee6d",
          "securityGroup: aws-ap-northeast-2-sg-0a0ec3a56dbe0e0fe",
          "securityGroup: aws-ap-northeast-2-sg-0a2b92ecb85357c71",
          "securityGroup: aws-ap-northeast-2-sg-0a469ec6cbbf04ef3",
          "securityGroup: aws-ap-northeast-2-sg-0a5f58cd447bced7b",
          "securityGroup: aws-ap-northeast-2-sg-0a7441d99a584110f",
          "securityGroup: aws-ap-northeast-2-sg-0a847c0188eb9f623",
          "securityGroup: aws-ap-northeast-2-sg-0ac909ddb55bfc8ae",
          "securityGroup: aws-ap-northeast-2-sg-0ad7bd8cc3af1d49e",
          "securityGroup: aws-ap-northeast-2-sg-0aec4c221ec9e811d",
          "securityGroup: aws-ap-northeast-2-sg-0b38f748d84a4a839",
          "securityGroup: aws-ap-northeast-2-sg-0b425446396b426d0",
          "securityGroup: aws-ap-northeast-2-sg-0b9939b0e9c64e9be",
          "securityGroup: aws-ap-northeast-2-sg-0bb0179c12bfb4915",
          "securityGroup: aws-ap-northeast-2-sg-0bf0328952b8d4926",
          "securityGroup: aws-ap-northeast-2-sg-0c063a3aaf22f044b",
          "securityGroup: aws-ap-northeast-2-sg-0c0ea0d53ef37c925",
          "securityGroup: aws-ap-northeast-2-sg-0c0eafb8db38a4119",
          "securityGroup: aws-ap-northeast-2-sg-0c439566",
          "securityGroup: aws-ap-northeast-2-sg-0c5d52a2f1d174d8a",
          "securityGroup: aws-ap-northeast-2-sg-0c7d47ef491a38320",
          "securityGroup: aws-ap-northeast-2-sg-0c80f56d80eb74cd7",
          "securityGroup: aws-ap-northeast-2-sg-0ca461c376f528b76",
          "securityGroup: aws-ap-northeast-2-sg-0cd271cbb433b7f5b",
          "securityGroup: aws-ap-northeast-2-sg-0ce81ef1a4a5fc6d0",
          "securityGroup: aws-ap-northeast-2-sg-0d0d404c7867bb877",
          "securityGroup: aws-ap-northeast-2-sg-0d78c64325a0ff96f",
          "securityGroup: aws-ap-northeast-2-sg-0d797672283d49eb8",
          "securityGroup: aws-ap-northeast-2-sg-0d9241e7c3048bcfc",
          "securityGroup: aws-ap-northeast-2-sg-0db1dc4ce37465fce",
          "securityGroup: aws-ap-northeast-2-sg-0dbad0037f5327853",
          "securityGroup: aws-ap-northeast-2-sg-0dc4d23185afabb87",
          "securityGroup: aws-ap-northeast-2-sg-0dcbdffd9af7373a3",
          "securityGroup: aws-ap-northeast-2-sg-0dcc30d7c754a2b5b",
          "securityGroup: aws-ap-northeast-2-sg-0dceb711deb7152fb",
          "securityGroup: aws-ap-northeast-2-sg-0dd6fedd5b4481e2b",
          "securityGroup: aws-ap-northeast-2-sg-0de734459c6abcb43",
          "securityGroup: aws-ap-northeast-2-sg-0dff426176a8beb8d",
          "securityGroup: aws-ap-northeast-2-sg-0e38e1e1687d91bea",
          "securityGroup: aws-ap-northeast-2-sg-0e5ee54398d0e28e2",
          "securityGroup: aws-ap-northeast-2-sg-0e91d100bf8d10e78",
          "securityGroup: aws-ap-northeast-2-sg-0e94921b926ce691b",
          "securityGroup: aws-ap-northeast-2-sg-0ec11c7b18695a34a",
          "securityGroup: aws-ap-northeast-2-sg-0eee175ced80bdd73",
          "securityGroup: aws-ap-northeast-2-sg-0f09512b7dbeda06e",
          "securityGroup: aws-ap-northeast-2-sg-0f5a3cdb3572fc518",
          "securityGroup: aws-ap-northeast-2-sg-0f7ef8566f2acf28e",
          "securityGroup: aws-ap-northeast-2-sg-0f854926b01ba00b2",
          "securityGroup: aws-ap-northeast-2-sg-0fa2a5370c3520230",
          "securityGroup: aws-ap-northeast-2-sg-0fb7411c16cdbc3ca",
          "securityGroup: aws-ap-northeast-2-sg-0fc294bae3a4a20db",
          "securityGroup: aws-ap-northeast-2-sg-0fd5634caf9678696",
          "securityGroup: aws-ap-northeast-2-sg-0ff93c83dea76ccd2",
          "securityGroup: aws-ap-northeast-2-sg-c689a8ae",
          "sshKey: aws-ap-northeast-2-aws-ec2-ssh-key-01",
          "sshKey: aws-ap-northeast-2-scalr-rolesbuilder-b75b01f7-2",
          "sshKey: aws-ap-northeast-2-ssh-key-winserver2012r2-1",
          "sshKey: aws-ap-northeast-2-red-hat-linux-7-4-01",
          "sshKey: aws-ap-northeast-2-awswindowstest",
          "sshKey: aws-ap-northeast-2-aws-ec2-basmati-ko-test",
          "sshKey: aws-ap-northeast-2-etri-csb-shson-key",
          "sshKey: aws-ap-northeast-2-vm-example",
          "sshKey: aws-ap-northeast-2-hw",
          "sshKey: aws-ap-northeast-2-aws-shson-k8s-test",
          "sshKey: aws-ap-northeast-2-aws-shson-key",
          "sshKey: aws-ap-northeast-2-etri-jhseo-key",
          "sshKey: aws-ap-northeast-2-etri-sean-oh-key",
          "sshKey: aws-ap-northeast-2-powerkimkeypair",
          "sshKey: aws-ap-northeast-2-shson-priv",
          "sshKey: aws-ap-northeast-2-etri-sean-oh-2-key",
          "sshKey: aws-ap-northeast-2-mcb-keypair-powerkim",
          "sshKey: aws-ap-northeast-2-powerkimkey",
          "sshKey: aws-ap-northeast-2-shson-ssh-test1",
          "sshKey: aws-ap-northeast-2-asw-key-for-k8s",
          "sshKey: aws-ap-northeast-2-aws-key-for-oh",
          "sshKey: aws-ap-northeast-2-aws-key-oh",
          "sshKey: aws-ap-northeast-2-powerkim-cloud-twin",
          "sshKey: aws-ap-northeast-2-powerkim-seoul",
          "sshKey: aws-ap-northeast-2-hiscall-server",
          "sshKey: aws-ap-northeast-2-kimy-mqtt-broker-vm",
          "sshKey: aws-ap-northeast-2-kimy-open-vm",
          "sshKey: aws-ap-northeast-2-jhseo-cb-on-mc",
          "sshKey: aws-ap-northeast-2-sean-oh-vm-21-0124",
          "sshKey: aws-ap-northeast-2-etcd-host-aws",
          "sshKey: aws-ap-northeast-2-etri-shson-gpu-test",
          "sshKey: aws-ap-northeast-2-aws-key-pair-cb-cicd",
          "sshKey: aws-ap-northeast-2-sykim-aws",
          "sshKey: aws-ap-northeast-2-aws-key-pair-cb-ess",
          "sshKey: aws-ap-northeast-2-aws-ap-northeast-2",
          "sshKey: aws-ap-northeast-2-e1-aws-ap-c5psbv543424jhjo3a80",
          "sshKey: aws-ap-northeast-2-tb01-defa-c5t0l8e7p30mdhm9v0tg",
          "sshKey: aws-ap-northeast-2-aws-ap-no-c5vqhqft5mjga178qja0",
          "sshKey: aws-ap-northeast-2-k-aws-ap-c5vsb8vt5mjhe0gmfeb0",
          "sshKey: aws-ap-northeast-2-lb-ns-k-a-c62g9knt5mjrqv44j3rg",
          "sshKey: aws-ap-northeast-2-kimy-aws",
          "sshKey: aws-ap-northeast-2-e1-aws-ap-c6au98d434207t772k70",
          "sshKey: aws-ap-northeast-2-barista-a-c6benk8vn0pblsmh8vfg",
          "sshKey: aws-ap-northeast-2-barista-a-c6bk6p8vn0pblsmh90b0",
          "sshKey: aws-ap-northeast-2-eksctl-my-cluster-nodegroup-ng-82857a41-c2-bb-8e-22-cb-89-d7-6b-04-c2-80-c4-82-e2-35-a3",
          "sshKey: aws-ap-northeast-2-eksctl-nextcloud-nodegroup-ng-9eae9c88-c2-bb-8e-22-cb-89-d7-6b-04-c2-80-c4-82-e2-35-a3",
          "sshKey: aws-ap-northeast-2-powerkim-c6s4927t5mjqn1s381j0",
          "sshKey: aws-ap-northeast-2-ns01-ns01-c8ld1rm7p30glp7uujr0",
          "sshKey: aws-ap-northeast-2-ns01-ns01-c8onvl59ncde585iub1g",
          "sshKey: aws-ap-northeast-2-ns01-ns01-c8oo6jl9ncd2hakvk4m0",
          "sshKey: aws-ap-northeast-2-cb-mcks-n-c8phi98s2hsaglan2pug",
          "sshKey: aws-ap-northeast-2-sykim-aws-kubespray",
          "sshKey: aws-ap-northeast-2-sykim-x1c8th",
          "sshKey: aws-ap-northeast-2-ns01-ns01-c92mb3qphfa9uae9d6sg"
        ]
      }
    },
    {
      "connectionName": "aws-ap-northeast-3",
      "systemMessage": "",
      "elapsedTime": 892,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 20,
        "sshKey": 4,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-northeast-3-vpc-9d7f14f4",
          "vNet: aws-ap-northeast-3-vpc-06b71bccf9224bb0f",
          "vNet: aws-ap-northeast-3-vpc-0b15eee2c820949b0",
          "vNet: aws-ap-northeast-3-vpc-0104bd7f04be20781",
          "vNet: aws-ap-northeast-3-vpc-0d66b039f8eea6944",
          "vNet: aws-ap-northeast-3-vpc-0127d30a8dfb200e9",
          "vNet: aws-ap-northeast-3-vpc-0bef2b0096ca17b34",
          "vNet: aws-ap-northeast-3-vpc-050e8ba28fc7adffb",
          "vNet: aws-ap-northeast-3-vpc-014d0421ec1941ab0",
          "vNet: aws-ap-northeast-3-vpc-0a3003cd8e2855139",
          "vNet: aws-ap-northeast-3-vpc-051df35b0924ac848",
          "vNet: aws-ap-northeast-3-vpc-0ad2a3b51053b1b9e",
          "securityGroup: aws-ap-northeast-3-sg-019ca7dcdf8ea2cb1",
          "securityGroup: aws-ap-northeast-3-sg-022fd1ee9e60ba2e4",
          "securityGroup: aws-ap-northeast-3-sg-02b704b50a0850f8e",
          "securityGroup: aws-ap-northeast-3-sg-03654c23943be4b4f",
          "securityGroup: aws-ap-northeast-3-sg-03d6eb323b653761c",
          "securityGroup: aws-ap-northeast-3-sg-0490002c82498d366",
          "securityGroup: aws-ap-northeast-3-sg-0529d61959831fa49",
          "securityGroup: aws-ap-northeast-3-sg-07a5c15a2700d0201",
          "securityGroup: aws-ap-northeast-3-sg-07f0e4eaf65da2898",
          "securityGroup: aws-ap-northeast-3-sg-087c8beeb0c507e93",
          "securityGroup: aws-ap-northeast-3-sg-09a23dda0fcfb7ff1",
          "securityGroup: aws-ap-northeast-3-sg-0b8e6c2ca78471f03",
          "securityGroup: aws-ap-northeast-3-sg-0bb90eb92927b4579",
          "securityGroup: aws-ap-northeast-3-sg-0cbe52c37b71d359d",
          "securityGroup: aws-ap-northeast-3-sg-0cc0046ee87e9b585",
          "securityGroup: aws-ap-northeast-3-sg-0d2dd53abfb471b9b",
          "securityGroup: aws-ap-northeast-3-sg-0d767124d304db23c",
          "securityGroup: aws-ap-northeast-3-sg-0e8656d3040ed5ffa",
          "securityGroup: aws-ap-northeast-3-sg-0fc43a2d982d40fea",
          "securityGroup: aws-ap-northeast-3-sg-e3db2c8e",
          "sshKey: aws-ap-northeast-3-aws-ap-ne-3-game04",
          "sshKey: aws-ap-northeast-3-aws-ap-northeast-3",
          "sshKey: aws-ap-northeast-3-e1-aws-ap-c5psbl543424jhjo39s0",
          "sshKey: aws-ap-northeast-3-e1-aws-ap-c6au8ul434207t772jr0"
        ]
      }
    },
    {
      "connectionName": "aws-ap-south-1",
      "systemMessage": "",
      "elapsedTime": 1008,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 6,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-south-1-vpc-08aa59286ec8a2e14",
          "vNet: aws-ap-south-1-vpc-056b88dcb156a99ae",
          "vNet: aws-ap-south-1-vpc-091314877113d5241",
          "vNet: aws-ap-south-1-vpc-013f9340e12d83df4",
          "vNet: aws-ap-south-1-vpc-03c33ab81cc2f5b75",
          "vNet: aws-ap-south-1-vpc-00380b63192395b59",
          "vNet: aws-ap-south-1-vpc-0f0332cfcf271e272",
          "vNet: aws-ap-south-1-vpc-012e028a7554fffd3",
          "vNet: aws-ap-south-1-vpc-04dd6efad93e23c5f",
          "vNet: aws-ap-south-1-vpc-0fa475bbada93761c",
          "vNet: aws-ap-south-1-vpc-0c170475a7f5c4b96",
          "vNet: aws-ap-south-1-vpc-f90e2e91",
          "securityGroup: aws-ap-south-1-sg-002bf812caddad853",
          "securityGroup: aws-ap-south-1-sg-0175960ea27c10ecc",
          "securityGroup: aws-ap-south-1-sg-01d2d17032f77f8cb",
          "securityGroup: aws-ap-south-1-sg-02293929a97fe5150",
          "securityGroup: aws-ap-south-1-sg-03c82e324ba3eef36",
          "securityGroup: aws-ap-south-1-sg-046120fdcc6539e8f",
          "securityGroup: aws-ap-south-1-sg-04996377226d0fc62",
          "securityGroup: aws-ap-south-1-sg-04e10aaa0a5be0dab",
          "securityGroup: aws-ap-south-1-sg-0601ad0f288ce64c2",
          "securityGroup: aws-ap-south-1-sg-06d269a86a6dbe01c",
          "securityGroup: aws-ap-south-1-sg-077b50dfcd29576c1",
          "securityGroup: aws-ap-south-1-sg-081120e1633fc2bc5",
          "securityGroup: aws-ap-south-1-sg-0904e78f555a11500",
          "securityGroup: aws-ap-south-1-sg-0a0b41bb153c10d92",
          "securityGroup: aws-ap-south-1-sg-0c88e6b3995ba8fbd",
          "securityGroup: aws-ap-south-1-sg-0d1f569b45833a25c",
          "securityGroup: aws-ap-south-1-sg-0d3529c78469663e5",
          "securityGroup: aws-ap-south-1-sg-0d8f8ad0ac6829ecd",
          "securityGroup: aws-ap-south-1-sg-9d0bd0f0",
          "sshKey: aws-ap-south-1-aws-ap-south-1-ssh-key1",
          "sshKey: aws-ap-south-1-aws-ap-south-1",
          "sshKey: aws-ap-south-1-aws-ap-south-1-game04",
          "sshKey: aws-ap-south-1-e1-aws-ap-c5psbf543424jhjo39i0",
          "sshKey: aws-ap-south-1-e1-aws-ap-c6au8od434207t772jh0",
          "sshKey: aws-ap-south-1-powerkim-mumbai"
        ]
      }
    },
    {
      "connectionName": "aws-ap-southeast-1",
      "systemMessage": "",
      "elapsedTime": 902,
      "registerationOverview": {
        "vNet": 21,
        "securityGroup": 40,
        "sshKey": 17,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-southeast-1-vpc-0d66c5d1321877a3b",
          "vNet: aws-ap-southeast-1-vpc-0757c665436c8f276",
          "vNet: aws-ap-southeast-1-vpc-0c5ac338023c4108d",
          "vNet: aws-ap-southeast-1-vpc-0f0d8caa95dd7a620",
          "vNet: aws-ap-southeast-1-vpc-01898d54949ed51eb",
          "vNet: aws-ap-southeast-1-vpc-03e4610d8a4e151e7",
          "vNet: aws-ap-southeast-1-vpc-0dc98cae471133af0",
          "vNet: aws-ap-southeast-1-vpc-049b5e7485c8eefd7",
          "vNet: aws-ap-southeast-1-vpc-068ba0241619a6552",
          "vNet: aws-ap-southeast-1-vpc-028e341099ab9615b",
          "vNet: aws-ap-southeast-1-vpc-00d004a5af80cb911",
          "vNet: aws-ap-southeast-1-vpc-06b128ab63f920907",
          "vNet: aws-ap-southeast-1-vpc-0a3f50515e12e5ea7",
          "vNet: aws-ap-southeast-1-vpc-0d176bed02b54c4a4",
          "vNet: aws-ap-southeast-1-vpc-0499252e04cc361d5",
          "vNet: aws-ap-southeast-1-vpc-049e173cfe142322e",
          "vNet: aws-ap-southeast-1-vpc-031f3b02839cfdcaf",
          "vNet: aws-ap-southeast-1-vpc-e4f4d483",
          "vNet: aws-ap-southeast-1-vpc-0adb418b3b621b080",
          "vNet: aws-ap-southeast-1-vpc-0f5c4a299ef3e63ee",
          "vNet: aws-ap-southeast-1-vpc-0dbc2796370f73912",
          "securityGroup: aws-ap-southeast-1-sg-00a7a86a694c84f67",
          "securityGroup: aws-ap-southeast-1-sg-0133a3f9272db6ccf",
          "securityGroup: aws-ap-southeast-1-sg-0240cf26a5f9fdf4a",
          "securityGroup: aws-ap-southeast-1-sg-02a85f75655e96494",
          "securityGroup: aws-ap-southeast-1-sg-034618cf40232dee6",
          "securityGroup: aws-ap-southeast-1-sg-03d318e3ef10a9e68",
          "securityGroup: aws-ap-southeast-1-sg-0412cf2738ddae9f4",
          "securityGroup: aws-ap-southeast-1-sg-0416a83e7f95f423a",
          "securityGroup: aws-ap-southeast-1-sg-0442ac0f6ef8f523a",
          "securityGroup: aws-ap-southeast-1-sg-0444f62b12008e73b",
          "securityGroup: aws-ap-southeast-1-sg-047a9cc8bbc8b99d3",
          "securityGroup: aws-ap-southeast-1-sg-047c1d1892ac793e1",
          "securityGroup: aws-ap-southeast-1-sg-0487c0d85ed0c2046",
          "securityGroup: aws-ap-southeast-1-sg-04b6eb9d7671f6eae",
          "securityGroup: aws-ap-southeast-1-sg-05101dae8cbd1ea9a",
          "securityGroup: aws-ap-southeast-1-sg-05d08d319497c092d",
          "securityGroup: aws-ap-southeast-1-sg-0611c0e4a54e986f8",
          "securityGroup: aws-ap-southeast-1-sg-061b04294592ce8a2",
          "securityGroup: aws-ap-southeast-1-sg-06bbb9140d82b2c48",
          "securityGroup: aws-ap-southeast-1-sg-06bcd64773b5e9d9a",
          "securityGroup: aws-ap-southeast-1-sg-06dd8d3372c00ada2",
          "securityGroup: aws-ap-southeast-1-sg-07ecb635feddc3fc2",
          "securityGroup: aws-ap-southeast-1-sg-0897d3539ae59ebdd",
          "securityGroup: aws-ap-southeast-1-sg-08d70e351cd3c22dd",
          "securityGroup: aws-ap-southeast-1-sg-091258ba8927d10af",
          "securityGroup: aws-ap-southeast-1-sg-0a4a63bfd377b380a",
          "securityGroup: aws-ap-southeast-1-sg-0a4c3a4b41b201b18",
          "securityGroup: aws-ap-southeast-1-sg-0acab92723a9d7c0b",
          "securityGroup: aws-ap-southeast-1-sg-0c2f47a5c0a858c62",
          "securityGroup: aws-ap-southeast-1-sg-0c6b7d02fb0c63ba0",
          "securityGroup: aws-ap-southeast-1-sg-0d025dcc942a6f211",
          "securityGroup: aws-ap-southeast-1-sg-0d320bce454968075",
          "securityGroup: aws-ap-southeast-1-sg-0db3302ce8cafa2aa",
          "securityGroup: aws-ap-southeast-1-sg-0e07636d460f0bd8d",
          "securityGroup: aws-ap-southeast-1-sg-0e19241691cf14440",
          "securityGroup: aws-ap-southeast-1-sg-0ee7ae20fa0a6f573",
          "securityGroup: aws-ap-southeast-1-sg-0f536f3cb6acb4e34",
          "securityGroup: aws-ap-southeast-1-sg-0f5fb44e63da68a2f",
          "securityGroup: aws-ap-southeast-1-sg-0feffc5f6d0254c6e",
          "securityGroup: aws-ap-southeast-1-sg-b0c220cb",
          "sshKey: aws-ap-southeast-1-etcd-host-aws",
          "sshKey: aws-ap-southeast-1-k8s-test-kimy-aws",
          "sshKey: aws-ap-southeast-1-aws-ap-southeast-1",
          "sshKey: aws-ap-southeast-1-e1-aws-ap-c5psb8t43424jhjo3980",
          "sshKey: aws-ap-southeast-1-aws-ap-se-1-pcyk03",
          "sshKey: aws-ap-southeast-1-e1-aws-ap-c6au8i5434207t772j70",
          "sshKey: aws-ap-southeast-1-barista-a-c6benp0vn0pblsmh8vg0",
          "sshKey: aws-ap-southeast-1-ns01-aws-c6d37c67p30lpq4g91r0",
          "sshKey: aws-ap-southeast-1-ns01-aws-c6ff8u0vn0pcottrchpg",
          "sshKey: aws-ap-southeast-1-ns01-aws-c6g1ao0vn0pcottrcjng",
          "sshKey: aws-ap-southeast-1-kimy-aws",
          "sshKey: aws-ap-southeast-1-kimy-aws-agent",
          "sshKey: aws-ap-southeast-1-kimy-agent-aws",
          "sshKey: aws-ap-southeast-1-ns01-aws-c8t767g9ih7nmfkhoctg",
          "sshKey: aws-ap-southeast-1-ns01-aws-ap-southeast-1-yk0-c91rqbatiahu4g621ju0",
          "sshKey: aws-ap-southeast-1-ns01-aws-c9fsnmcdss6vnm1747s0",
          "sshKey: aws-ap-southeast-1-ns01-aws-ap-southeast-1-yk1net-c9kiqgkb8khu9chfogn0"
        ]
      }
    },
    {
      "connectionName": "aws-ap-southeast-2",
      "systemMessage": "",
      "elapsedTime": 919,
      "registerationOverview": {
        "vNet": 11,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ap-southeast-2-vpc-0eb4f4b51792c998c",
          "vNet: aws-ap-southeast-2-vpc-03dfa0e3f440b77f7",
          "vNet: aws-ap-southeast-2-vpc-0aa9801300ed13e95",
          "vNet: aws-ap-southeast-2-vpc-0058ba8dbae7e72d4",
          "vNet: aws-ap-southeast-2-vpc-0703a98fafe2778de",
          "vNet: aws-ap-southeast-2-vpc-068d64732ee070945",
          "vNet: aws-ap-southeast-2-vpc-01e94b7219269a836",
          "vNet: aws-ap-southeast-2-vpc-0e309796c5561165d",
          "vNet: aws-ap-southeast-2-vpc-02ef603394b1847bc",
          "vNet: aws-ap-southeast-2-vpc-00282d38610580444",
          "vNet: aws-ap-southeast-2-vpc-08efb0c890d869f95",
          "securityGroup: aws-ap-southeast-2-sg-0068c4cc2bd654fc1",
          "securityGroup: aws-ap-southeast-2-sg-012f96b68173d366f",
          "securityGroup: aws-ap-southeast-2-sg-01b6d4f3184b23a03",
          "securityGroup: aws-ap-southeast-2-sg-02b8de688c532c0af",
          "securityGroup: aws-ap-southeast-2-sg-032a5468e95e8b27f",
          "securityGroup: aws-ap-southeast-2-sg-04ac0c706190232fb",
          "securityGroup: aws-ap-southeast-2-sg-04d3ebc0125323e2b",
          "securityGroup: aws-ap-southeast-2-sg-058a4b17a9455e6b1",
          "securityGroup: aws-ap-southeast-2-sg-060c3db24b3b9fe1d",
          "securityGroup: aws-ap-southeast-2-sg-09433b4644939becc",
          "securityGroup: aws-ap-southeast-2-sg-09a37d4e067b555a0",
          "securityGroup: aws-ap-southeast-2-sg-09c0564f506465098",
          "securityGroup: aws-ap-southeast-2-sg-0c83cbe1181f89977",
          "securityGroup: aws-ap-southeast-2-sg-0cebb96b105cf0e95",
          "securityGroup: aws-ap-southeast-2-sg-0d307ecf77e5c3d46",
          "securityGroup: aws-ap-southeast-2-sg-0e29f931bfca278f4",
          "securityGroup: aws-ap-southeast-2-sg-0eeca8fbf6f010a10",
          "securityGroup: aws-ap-southeast-2-sg-0f481f0199765d440",
          "securityGroup: aws-ap-southeast-2-sg-0ff88f9b862df9d77",
          "sshKey: aws-ap-southeast-2-aws-ap-southeast-2",
          "sshKey: aws-ap-southeast-2-barista-a-c6bentovn0pblsmh8vgg",
          "sshKey: aws-ap-southeast-2-e1-aws-ap-c5psbg543424jhjo39k0",
          "sshKey: aws-ap-southeast-2-e1-aws-ap-c6au8pl434207t772jj0",
          "sshKey: aws-ap-southeast-2-powerkim-sydney"
        ]
      }
    },
    {
      "connectionName": "aws-ca-central-1",
      "systemMessage": "",
      "elapsedTime": 876,
      "registerationOverview": {
        "vNet": 14,
        "securityGroup": 26,
        "sshKey": 6,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-ca-central-1-vpc-03fbf51eac5847164",
          "vNet: aws-ca-central-1-vpc-07b97330d8ff094e3",
          "vNet: aws-ca-central-1-vpc-051f767d811f3019b",
          "vNet: aws-ca-central-1-vpc-0d93adf6c69275f46",
          "vNet: aws-ca-central-1-vpc-0ba76e7ac1c6637b1",
          "vNet: aws-ca-central-1-vpc-0997756e246f141bd",
          "vNet: aws-ca-central-1-vpc-022d4e56554f6de2a",
          "vNet: aws-ca-central-1-vpc-01fbc6295aba70dae",
          "vNet: aws-ca-central-1-vpc-0fd37602585c3f357",
          "vNet: aws-ca-central-1-vpc-0d45f81451c57cbe5",
          "vNet: aws-ca-central-1-vpc-0f777dfbb32e9d3b0",
          "vNet: aws-ca-central-1-vpc-06ee896d4822d89fb",
          "vNet: aws-ca-central-1-vpc-0d2cdc2e267e2de6a",
          "vNet: aws-ca-central-1-vpc-d97304b1",
          "securityGroup: aws-ca-central-1-sg-0085cd549f3ea23eb",
          "securityGroup: aws-ca-central-1-sg-008aa0fe590ee2962",
          "securityGroup: aws-ca-central-1-sg-014cd2f7e1c51255c",
          "securityGroup: aws-ca-central-1-sg-0195eb2f5ef9ed12d",
          "securityGroup: aws-ca-central-1-sg-027b91f464f6aa41d",
          "securityGroup: aws-ca-central-1-sg-03cfc8963334cddb5",
          "securityGroup: aws-ca-central-1-sg-044ca5877f8d1635f",
          "securityGroup: aws-ca-central-1-sg-044d0f75009cea049",
          "securityGroup: aws-ca-central-1-sg-04707f747266213f3",
          "securityGroup: aws-ca-central-1-sg-04a41770599b9c953",
          "securityGroup: aws-ca-central-1-sg-060839bee3aba7f74",
          "securityGroup: aws-ca-central-1-sg-07a2cea52dabbc56d",
          "securityGroup: aws-ca-central-1-sg-08434e6b56786a412",
          "securityGroup: aws-ca-central-1-sg-0871b710d807f6cd5",
          "securityGroup: aws-ca-central-1-sg-08fcbef1b3c517f72",
          "securityGroup: aws-ca-central-1-sg-09d936ad314091f22",
          "securityGroup: aws-ca-central-1-sg-09de2e57ef6d25e76",
          "securityGroup: aws-ca-central-1-sg-0a1fecb4584213584",
          "securityGroup: aws-ca-central-1-sg-0bc492d59b2023e9e",
          "securityGroup: aws-ca-central-1-sg-0c2b3aa79d8344013",
          "securityGroup: aws-ca-central-1-sg-0c977ea43b9903fb4",
          "securityGroup: aws-ca-central-1-sg-0d0fcbbf59f2eacc9",
          "securityGroup: aws-ca-central-1-sg-0e8afdf104819cb1f",
          "securityGroup: aws-ca-central-1-sg-0e9be3ad6207d2be2",
          "securityGroup: aws-ca-central-1-sg-0fcad0fb4b341d19e",
          "securityGroup: aws-ca-central-1-sg-ec267080",
          "sshKey: aws-ca-central-1-aws-ca-ct-1-game04",
          "sshKey: aws-ca-central-1-aws-ca-central-1",
          "sshKey: aws-ca-central-1-e1-aws-ca-c5psba543424jhjo39a0",
          "sshKey: aws-ca-central-1-e1-aws-ca-c6au8jd434207t772j90",
          "sshKey: aws-ca-central-1-ns01-aws-c9fsndkdss6vnm1747p0",
          "sshKey: aws-ca-central-1-ns01-aws-ca-central-1-yk1net-c9kiqhsb8khu9chfogng"
        ]
      }
    },
    {
      "connectionName": "aws-eu-central-1",
      "systemMessage": "",
      "elapsedTime": 897,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-central-1-vpc-053ccfb275c97d6e6",
          "vNet: aws-eu-central-1-vpc-0cac065746b693ef9",
          "vNet: aws-eu-central-1-vpc-03810f258156bb099",
          "vNet: aws-eu-central-1-vpc-079e10d25decc3fa2",
          "vNet: aws-eu-central-1-vpc-0ecc657f4f569b35d",
          "vNet: aws-eu-central-1-vpc-20b8594a",
          "vNet: aws-eu-central-1-vpc-0d67e4ac902dafede",
          "vNet: aws-eu-central-1-vpc-0edec5f27ce092b5a",
          "vNet: aws-eu-central-1-vpc-028bf39924a38fe39",
          "vNet: aws-eu-central-1-vpc-08ee123e98458acb3",
          "vNet: aws-eu-central-1-vpc-07a7e0c3c248456e0",
          "vNet: aws-eu-central-1-vpc-0121a7471d4a223ad",
          "securityGroup: aws-eu-central-1-sg-00bb69ef24d2f30c0",
          "securityGroup: aws-eu-central-1-sg-00d9aea216a7bd247",
          "securityGroup: aws-eu-central-1-sg-0177d0e989124dccb",
          "securityGroup: aws-eu-central-1-sg-01dda39ccd8bb867f",
          "securityGroup: aws-eu-central-1-sg-03915379c6c56a99b",
          "securityGroup: aws-eu-central-1-sg-0404ac84412c481ab",
          "securityGroup: aws-eu-central-1-sg-046ad79fdd50192eb",
          "securityGroup: aws-eu-central-1-sg-06d2bb75f11ecd5f8",
          "securityGroup: aws-eu-central-1-sg-07e2176759c5d894b",
          "securityGroup: aws-eu-central-1-sg-0a003e4a2db8c4c57",
          "securityGroup: aws-eu-central-1-sg-0ac36f0ace6d7a6e3",
          "securityGroup: aws-eu-central-1-sg-0ae0cc6d30fe023cf",
          "securityGroup: aws-eu-central-1-sg-0b449cd6f492c3f94",
          "securityGroup: aws-eu-central-1-sg-0b4568681a2017e30",
          "securityGroup: aws-eu-central-1-sg-0b48e138bc3da12fe",
          "securityGroup: aws-eu-central-1-sg-0b8c095b2082bec5a",
          "securityGroup: aws-eu-central-1-sg-0c0a0a03d1aded415",
          "securityGroup: aws-eu-central-1-sg-0efc5ca9bfe518458",
          "securityGroup: aws-eu-central-1-sg-b044b9d3",
          "sshKey: aws-eu-central-1-aws-eu-central-1",
          "sshKey: aws-eu-central-1-aws-eu-central-1-game04",
          "sshKey: aws-eu-central-1-e1-aws-eu-c5psbmt43424jhjo39u0",
          "sshKey: aws-eu-central-1-e1-aws-eu-c6au905434207t772jt0",
          "sshKey: aws-eu-central-1-kimy-frankfurt"
        ]
      }
    },
    {
      "connectionName": "aws-eu-north-1",
      "systemMessage": "",
      "elapsedTime": 986,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 4,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-north-1-vpc-03842989d89b33a50",
          "vNet: aws-eu-north-1-vpc-0ec238c260eabdbc6",
          "vNet: aws-eu-north-1-vpc-00664d6bb09b6f3dc",
          "vNet: aws-eu-north-1-vpc-09570e241ff99e5ce",
          "vNet: aws-eu-north-1-vpc-0b4698a500dce993f",
          "vNet: aws-eu-north-1-vpc-04a567b44afe23cf7",
          "vNet: aws-eu-north-1-vpc-0fd02fbe3a421047a",
          "vNet: aws-eu-north-1-vpc-0857be174ff46a4cd",
          "vNet: aws-eu-north-1-vpc-0b618864984f72f87",
          "vNet: aws-eu-north-1-vpc-0f9060915d665d874",
          "vNet: aws-eu-north-1-vpc-5d32f234",
          "vNet: aws-eu-north-1-vpc-07f43a33b936456dd",
          "securityGroup: aws-eu-north-1-sg-00279adc628828e3b",
          "securityGroup: aws-eu-north-1-sg-0293a421a1b54c6c3",
          "securityGroup: aws-eu-north-1-sg-0385109657c0a4d58",
          "securityGroup: aws-eu-north-1-sg-03b5ca409ed6d2432",
          "securityGroup: aws-eu-north-1-sg-03da3096b47b3c5c5",
          "securityGroup: aws-eu-north-1-sg-040e3b5581c04a69d",
          "securityGroup: aws-eu-north-1-sg-068351b866f39ab24",
          "securityGroup: aws-eu-north-1-sg-08139845c022ad9e7",
          "securityGroup: aws-eu-north-1-sg-096131f4b37483fbb",
          "securityGroup: aws-eu-north-1-sg-0aff3344cad69e68a",
          "securityGroup: aws-eu-north-1-sg-0ba9eca769ea3ca8d",
          "securityGroup: aws-eu-north-1-sg-0bc9fdf4921d871ba",
          "securityGroup: aws-eu-north-1-sg-0cb70c39f079f8e74",
          "securityGroup: aws-eu-north-1-sg-0d514b0e2e9330664",
          "securityGroup: aws-eu-north-1-sg-0d581d271f59daf3e",
          "securityGroup: aws-eu-north-1-sg-0d5ca89a6b04738da",
          "securityGroup: aws-eu-north-1-sg-0d7c2249304181610",
          "securityGroup: aws-eu-north-1-sg-0f3abbc70fc2cb28b",
          "securityGroup: aws-eu-north-1-sg-4feb8627",
          "sshKey: aws-eu-north-1-aws-eu-north-1",
          "sshKey: aws-eu-north-1-e1-aws-eu-c5psbs543424jhjo3a40",
          "sshKey: aws-eu-north-1-e1-aws-eu-c6au95l434207t772k30",
          "sshKey: aws-eu-north-1-powerkim-stockholm"
        ]
      }
    },
    {
      "connectionName": "aws-eu-south-1",
      "systemMessage": "",
      "elapsedTime": 948,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 18,
        "sshKey": 3,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-south-1-vpc-05fd63dc5dca4aae1",
          "vNet: aws-eu-south-1-vpc-0998031131f31d682",
          "vNet: aws-eu-south-1-vpc-01ee3d069699fe0d7",
          "vNet: aws-eu-south-1-vpc-1bec0172",
          "vNet: aws-eu-south-1-vpc-06e407ee1cdc74b35",
          "vNet: aws-eu-south-1-vpc-0e90cfea0f0964edd",
          "vNet: aws-eu-south-1-vpc-07cd9e106c9067e15",
          "vNet: aws-eu-south-1-vpc-0bce033efd653d616",
          "vNet: aws-eu-south-1-vpc-088e72c2d22bf1e71",
          "vNet: aws-eu-south-1-vpc-093d313007ac30d44",
          "vNet: aws-eu-south-1-vpc-0cb6e3561248121ff",
          "vNet: aws-eu-south-1-vpc-0c0dda2d861964b2d",
          "securityGroup: aws-eu-south-1-sg-003dd3b6d1fa3b0e0",
          "securityGroup: aws-eu-south-1-sg-005341f05f8abb3ff",
          "securityGroup: aws-eu-south-1-sg-03b3117932300dd10",
          "securityGroup: aws-eu-south-1-sg-0457c9f81a28fc5f5",
          "securityGroup: aws-eu-south-1-sg-046ae14a5b05efb2a",
          "securityGroup: aws-eu-south-1-sg-05051d0a93bcb12c3",
          "securityGroup: aws-eu-south-1-sg-054f2af62fab9ab43",
          "securityGroup: aws-eu-south-1-sg-059af02b4e0efcf9d",
          "securityGroup: aws-eu-south-1-sg-0813ae6d983cbeeba",
          "securityGroup: aws-eu-south-1-sg-08b64460f68aff353",
          "securityGroup: aws-eu-south-1-sg-09792433ad614039d",
          "securityGroup: aws-eu-south-1-sg-0acff5fe4734786b0",
          "securityGroup: aws-eu-south-1-sg-0c720894ae5374ee4",
          "securityGroup: aws-eu-south-1-sg-0d1dc78086f72084f",
          "securityGroup: aws-eu-south-1-sg-0de81c5ad2258bf9f",
          "securityGroup: aws-eu-south-1-sg-0e8e942ae9c2ff13d",
          "securityGroup: aws-eu-south-1-sg-0f6b1e0ecd97b3275",
          "securityGroup: aws-eu-south-1-sg-56077e3c",
          "sshKey: aws-eu-south-1-aws-eu-south-1",
          "sshKey: aws-eu-south-1-e1-aws-eu-c5psc4l43424jhjo3ag0",
          "sshKey: aws-eu-south-1-e1-aws-eu-c6au9e5434207t772kf0"
        ]
      }
    },
    {
      "connectionName": "aws-eu-west-1",
      "systemMessage": "",
      "elapsedTime": 997,
      "registerationOverview": {
        "vNet": 14,
        "securityGroup": 22,
        "sshKey": 4,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-west-1-vpc-01af900bc0e7990a8",
          "vNet: aws-eu-west-1-vpc-006a1a978e49ba72a",
          "vNet: aws-eu-west-1-vpc-0f2afeed19d1ac1ee",
          "vNet: aws-eu-west-1-vpc-0eace78dbf9c6bae1",
          "vNet: aws-eu-west-1-vpc-0241bc73c5f8195ca",
          "vNet: aws-eu-west-1-vpc-0eb432131467a7d70",
          "vNet: aws-eu-west-1-vpc-22b0be44",
          "vNet: aws-eu-west-1-vpc-07eb59d90146bbf79",
          "vNet: aws-eu-west-1-vpc-050adb17ebe90284e",
          "vNet: aws-eu-west-1-vpc-061090aa7ded0f8b7",
          "vNet: aws-eu-west-1-vpc-0ab6969d3e0f3df67",
          "vNet: aws-eu-west-1-vpc-022e60f94c2441357",
          "vNet: aws-eu-west-1-vpc-0cb3be991f2a92192",
          "vNet: aws-eu-west-1-vpc-0742f3b5169bfcbf1",
          "securityGroup: aws-eu-west-1-sg-0056afad6a626181d",
          "securityGroup: aws-eu-west-1-sg-014a27c2e530fc1ab",
          "securityGroup: aws-eu-west-1-sg-015e85d93690473f3",
          "securityGroup: aws-eu-west-1-sg-01ceada41c988df46",
          "securityGroup: aws-eu-west-1-sg-040cd5c8387e380b3",
          "securityGroup: aws-eu-west-1-sg-044247172460201dd",
          "securityGroup: aws-eu-west-1-sg-04601f3fb6158115b",
          "securityGroup: aws-eu-west-1-sg-06af71c9d826eda64",
          "securityGroup: aws-eu-west-1-sg-082df7d992522670b",
          "securityGroup: aws-eu-west-1-sg-09ab4adcb8951799b",
          "securityGroup: aws-eu-west-1-sg-09da4e493405585e1",
          "securityGroup: aws-eu-west-1-sg-0a66fec4161585aae",
          "securityGroup: aws-eu-west-1-sg-0b7f3a229697857a3",
          "securityGroup: aws-eu-west-1-sg-0c883b5b11f86b083",
          "securityGroup: aws-eu-west-1-sg-0cf40193e0d9ddc50",
          "securityGroup: aws-eu-west-1-sg-0d862dfed5808b679",
          "securityGroup: aws-eu-west-1-sg-0dae0e5c51617262c",
          "securityGroup: aws-eu-west-1-sg-0e59618e5219a809a",
          "securityGroup: aws-eu-west-1-sg-0e7bc66ad14ffd19c",
          "securityGroup: aws-eu-west-1-sg-0e835e901996545c8",
          "securityGroup: aws-eu-west-1-sg-0ebacb451fc3042e4",
          "securityGroup: aws-eu-west-1-sg-49bcf93d",
          "sshKey: aws-eu-west-1-aws-eu-west-1",
          "sshKey: aws-eu-west-1-e1-aws-eu-c5psbol43424jhjo3a00",
          "sshKey: aws-eu-west-1-e1-aws-eu-c6au91t434207t772jv0",
          "sshKey: aws-eu-west-1-ns01-ns01-c6di33m7p30snk74qikg"
        ]
      }
    },
    {
      "connectionName": "aws-eu-west-2",
      "systemMessage": "",
      "elapsedTime": 929,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 22,
        "sshKey": 5,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-west-2-vpc-0bd9d1730661639e5",
          "vNet: aws-eu-west-2-vpc-0f317f55e62d3a000",
          "vNet: aws-eu-west-2-vpc-033aefdd35ef1b155",
          "vNet: aws-eu-west-2-vpc-01965dc8403be3574",
          "vNet: aws-eu-west-2-vpc-0e46d7f35401aa603",
          "vNet: aws-eu-west-2-vpc-0deb54ffd573b5618",
          "vNet: aws-eu-west-2-vpc-76452a1e",
          "vNet: aws-eu-west-2-vpc-0a83b221ea934901a",
          "vNet: aws-eu-west-2-vpc-02e76425d18d55c4e",
          "vNet: aws-eu-west-2-vpc-0243690896e04c410",
          "vNet: aws-eu-west-2-vpc-0f50320e6aecbf4b3",
          "vNet: aws-eu-west-2-vpc-0e02337a91617a873",
          "securityGroup: aws-eu-west-2-sg-01472b24cc6f25c0d",
          "securityGroup: aws-eu-west-2-sg-01d7fac87a3e7760c",
          "securityGroup: aws-eu-west-2-sg-02334fdb1411f60aa",
          "securityGroup: aws-eu-west-2-sg-0296a2c95ef675ea3",
          "securityGroup: aws-eu-west-2-sg-029d0620654906a4c",
          "securityGroup: aws-eu-west-2-sg-0316163768245a666",
          "securityGroup: aws-eu-west-2-sg-03e1e1ec6852f2514",
          "securityGroup: aws-eu-west-2-sg-03e7254cd11cbb5be",
          "securityGroup: aws-eu-west-2-sg-041b45a93a5ba8af9",
          "securityGroup: aws-eu-west-2-sg-0423240bd9a704303",
          "securityGroup: aws-eu-west-2-sg-044e1beb9654d9b40",
          "securityGroup: aws-eu-west-2-sg-049742b7b9074b74b",
          "securityGroup: aws-eu-west-2-sg-056151b2535784391",
          "securityGroup: aws-eu-west-2-sg-05de6054f770bb3b5",
          "securityGroup: aws-eu-west-2-sg-05f8fe16911736fdb",
          "securityGroup: aws-eu-west-2-sg-0680fe05f30804997",
          "securityGroup: aws-eu-west-2-sg-07e75ddc7a775b5d1",
          "securityGroup: aws-eu-west-2-sg-0a1703095f5f48bd8",
          "securityGroup: aws-eu-west-2-sg-0e7458f4f0aeeef19",
          "securityGroup: aws-eu-west-2-sg-0f53a641b62f7b82c",
          "securityGroup: aws-eu-west-2-sg-0f6bfd129817e0120",
          "securityGroup: aws-eu-west-2-sg-b09a21df",
          "sshKey: aws-eu-west-2-aws-eu-west-2",
          "sshKey: aws-eu-west-2-aws-eu-west-2-game04",
          "sshKey: aws-eu-west-2-e1-aws-eu-c5psbht43424jhjo39m0",
          "sshKey: aws-eu-west-2-e1-aws-eu-c6au8rd434207t772jl0",
          "sshKey: aws-eu-west-2-powerkim-london"
        ]
      }
    },
    {
      "connectionName": "aws-eu-west-3",
      "systemMessage": "",
      "elapsedTime": 929,
      "registerationOverview": {
        "vNet": 14,
        "securityGroup": 23,
        "sshKey": 6,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-eu-west-3-vpc-0d3e31a06d279c88d",
          "vNet: aws-eu-west-3-vpc-018a4f8cd656b0191",
          "vNet: aws-eu-west-3-vpc-09d10f48e07a3703d",
          "vNet: aws-eu-west-3-vpc-037ae8ddf8121e522",
          "vNet: aws-eu-west-3-vpc-091b67ca94e2c70bf",
          "vNet: aws-eu-west-3-vpc-071e4349f041c55d3",
          "vNet: aws-eu-west-3-vpc-0659c0dfc1a2b05d2",
          "vNet: aws-eu-west-3-vpc-0983e9516152cee2d",
          "vNet: aws-eu-west-3-vpc-083d11dc54ef94137",
          "vNet: aws-eu-west-3-vpc-049fad8ded9ae4aae",
          "vNet: aws-eu-west-3-vpc-0f42fa2808bf3bd31",
          "vNet: aws-eu-west-3-vpc-71a79a18",
          "vNet: aws-eu-west-3-vpc-04d571735be4ce907",
          "vNet: aws-eu-west-3-vpc-0fb5c11bf31e05a21",
          "securityGroup: aws-eu-west-3-sg-0132cfec545d8fb5e",
          "securityGroup: aws-eu-west-3-sg-018a4c3e1960675a3",
          "securityGroup: aws-eu-west-3-sg-01d83bdc51a92a0fd",
          "securityGroup: aws-eu-west-3-sg-025107751622bbcf5",
          "securityGroup: aws-eu-west-3-sg-02fffb922d791c751",
          "securityGroup: aws-eu-west-3-sg-0415b2f900ff59961",
          "securityGroup: aws-eu-west-3-sg-0435dd933edaa6a44",
          "securityGroup: aws-eu-west-3-sg-047108a3735268cb1",
          "securityGroup: aws-eu-west-3-sg-0606bc1f8f81e3a0f",
          "securityGroup: aws-eu-west-3-sg-069dae4339eb659eb",
          "securityGroup: aws-eu-west-3-sg-07bbcfb618e9d3ff0",
          "securityGroup: aws-eu-west-3-sg-081b5f2f0b233a8ba",
          "securityGroup: aws-eu-west-3-sg-08f82c3b1fa708da8",
          "securityGroup: aws-eu-west-3-sg-09130ca2ee2c83e2f",
          "securityGroup: aws-eu-west-3-sg-0ae6ef1ff5c342316",
          "securityGroup: aws-eu-west-3-sg-0c3b0a04734a7a14a",
          "securityGroup: aws-eu-west-3-sg-0c7b13fc1cea9183c",
          "securityGroup: aws-eu-west-3-sg-0ddddc6e04b780492",
          "securityGroup: aws-eu-west-3-sg-0debff0e3b6c9e8cb",
          "securityGroup: aws-eu-west-3-sg-0f4254bb57a36a5fb",
          "securityGroup: aws-eu-west-3-sg-0f6bf5d4806e5af95",
          "securityGroup: aws-eu-west-3-sg-0fd811a8a0dc35c8d",
          "securityGroup: aws-eu-west-3-sg-89c29ce3",
          "sshKey: aws-eu-west-3-aws-eu-west-3",
          "sshKey: aws-eu-west-3-aws-eu-west-3-game04",
          "sshKey: aws-eu-west-3-barista-a-c6benagvn0pblsmh8veg",
          "sshKey: aws-eu-west-3-barista-a-c6e74b0vn0pblsmh91rg",
          "sshKey: aws-eu-west-3-e1-aws-eu-c5psbqd43424jhjo3a20",
          "sshKey: aws-eu-west-3-e1-aws-eu-c6au93l434207t772k10"
        ]
      }
    },
    {
      "connectionName": "aws-me-south-1",
      "systemMessage": "",
      "elapsedTime": 910,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 18,
        "sshKey": 3,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-me-south-1-vpc-0e23b42b1cfb910b0",
          "vNet: aws-me-south-1-vpc-0b8d5ebc8bc3082f8",
          "vNet: aws-me-south-1-vpc-037fbd5ea74a601f5",
          "vNet: aws-me-south-1-vpc-08c53440b38a9365d",
          "vNet: aws-me-south-1-vpc-08f35bd18157dc473",
          "vNet: aws-me-south-1-vpc-099692fb8ac7b701d",
          "vNet: aws-me-south-1-vpc-08fa8eae4c836d068",
          "vNet: aws-me-south-1-vpc-0a5a2bec83c8878fc",
          "vNet: aws-me-south-1-vpc-0b3d623078c34f82b",
          "vNet: aws-me-south-1-vpc-79eb1a10",
          "vNet: aws-me-south-1-vpc-064befce943d72998",
          "vNet: aws-me-south-1-vpc-026173171eec57843",
          "securityGroup: aws-me-south-1-sg-01476a3ab2f48662c",
          "securityGroup: aws-me-south-1-sg-021c264247d38be9b",
          "securityGroup: aws-me-south-1-sg-04a476f9c3fbc6be9",
          "securityGroup: aws-me-south-1-sg-051ceee2aa6574413",
          "securityGroup: aws-me-south-1-sg-08463b5aa1b0c9c5c",
          "securityGroup: aws-me-south-1-sg-08845ec2c765439a5",
          "securityGroup: aws-me-south-1-sg-08f74f3acf5763961",
          "securityGroup: aws-me-south-1-sg-0a009dabf4507a025",
          "securityGroup: aws-me-south-1-sg-0a00b92d1310d04e4",
          "securityGroup: aws-me-south-1-sg-0a20d8ce4115f96fd",
          "securityGroup: aws-me-south-1-sg-0baae301e079c82a0",
          "securityGroup: aws-me-south-1-sg-0d0a6ad425f329bd3",
          "securityGroup: aws-me-south-1-sg-0d90caa380e5a2d42",
          "securityGroup: aws-me-south-1-sg-0e7ecd7bf3f548485",
          "securityGroup: aws-me-south-1-sg-0f1c1bdc3e7795cd2",
          "securityGroup: aws-me-south-1-sg-0f312497c57e6e875",
          "securityGroup: aws-me-south-1-sg-0f341cb23e8974552",
          "securityGroup: aws-me-south-1-sg-bc38d0d2",
          "sshKey: aws-me-south-1-aws-me-south-1",
          "sshKey: aws-me-south-1-e1-aws-me-c5psc0l43424jhjo3ac0",
          "sshKey: aws-me-south-1-e1-aws-me-c6au9a5434207t772kb0"
        ]
      }
    },
    {
      "connectionName": "aws-sa-east-1",
      "systemMessage": "",
      "elapsedTime": 924,
      "registerationOverview": {
        "vNet": 15,
        "securityGroup": 27,
        "sshKey": 7,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-sa-east-1-vpc-0ce3a22dcf8b84ca2",
          "vNet: aws-sa-east-1-vpc-0e9050ff54fc500af",
          "vNet: aws-sa-east-1-vpc-0402947682b287c3c",
          "vNet: aws-sa-east-1-vpc-07f10625eff149efc",
          "vNet: aws-sa-east-1-vpc-0c0cc22bef85dd924",
          "vNet: aws-sa-east-1-vpc-0be73eeead4d2e675",
          "vNet: aws-sa-east-1-vpc-0f6270f6268dac52a",
          "vNet: aws-sa-east-1-vpc-0e53b03b1be78629a",
          "vNet: aws-sa-east-1-vpc-0c754336a51f11b53",
          "vNet: aws-sa-east-1-vpc-095130372d45bca28",
          "vNet: aws-sa-east-1-vpc-09bfb2e57ff708677",
          "vNet: aws-sa-east-1-vpc-2ecae649",
          "vNet: aws-sa-east-1-vpc-016aaa9c90fe9f828",
          "vNet: aws-sa-east-1-vpc-0c3272f27edb16200",
          "vNet: aws-sa-east-1-vpc-04cec847bead7df41",
          "securityGroup: aws-sa-east-1-sg-025e879a1ae9bde39",
          "securityGroup: aws-sa-east-1-sg-03133bf7931cb9007",
          "securityGroup: aws-sa-east-1-sg-0472ed49d55fa1f20",
          "securityGroup: aws-sa-east-1-sg-048bfd8661621f426",
          "securityGroup: aws-sa-east-1-sg-04909e139da94c38e",
          "securityGroup: aws-sa-east-1-sg-056791747a8425438",
          "securityGroup: aws-sa-east-1-sg-05699b96035004ad4",
          "securityGroup: aws-sa-east-1-sg-06207299dae43c9fc",
          "securityGroup: aws-sa-east-1-sg-066f1ab6a7eb219b6",
          "securityGroup: aws-sa-east-1-sg-071031db36d45f8f6",
          "securityGroup: aws-sa-east-1-sg-07d503c067493fc4d",
          "securityGroup: aws-sa-east-1-sg-080cc5990fc02b8a6",
          "securityGroup: aws-sa-east-1-sg-081a071c1f92753ff",
          "securityGroup: aws-sa-east-1-sg-08abf1b662bc4ed0a",
          "securityGroup: aws-sa-east-1-sg-08b1f7377d9740c3b",
          "securityGroup: aws-sa-east-1-sg-09b0a8cce7129e3be",
          "securityGroup: aws-sa-east-1-sg-09cc0c963521b2d26",
          "securityGroup: aws-sa-east-1-sg-0a2dec18d3cd680e1",
          "securityGroup: aws-sa-east-1-sg-0b21dcacfc5e977a3",
          "securityGroup: aws-sa-east-1-sg-0b52a050b86e42dc4",
          "securityGroup: aws-sa-east-1-sg-0b724a09401cf4a82",
          "securityGroup: aws-sa-east-1-sg-0bc70e4425bbaeeff",
          "securityGroup: aws-sa-east-1-sg-0ca8e25edc25432f8",
          "securityGroup: aws-sa-east-1-sg-0d4bc684bc09910eb",
          "securityGroup: aws-sa-east-1-sg-0f122ea58e792ea2b",
          "securityGroup: aws-sa-east-1-sg-0f7f497190776617f",
          "securityGroup: aws-sa-east-1-sg-c4b5aabf",
          "sshKey: aws-sa-east-1-aws-sa-east-1",
          "sshKey: aws-sa-east-1-barista-a-c6benf0vn0pblsmh8vf0",
          "sshKey: aws-sa-east-1-barista-a-c6bn23gvn0pblsmh90ig",
          "sshKey: aws-sa-east-1-e1-aws-sa-c5psbud43424jhjo3a60",
          "sshKey: aws-sa-east-1-e1-aws-sa-c6au97l434207t772k50",
          "sshKey: aws-sa-east-1-ns01-ns01-c68ntg0i9tq3oi1ulm5g",
          "sshKey: aws-sa-east-1-powerkim-saopaulo"
        ]
      }
    },
    {
      "connectionName": "aws-us-east-1",
      "systemMessage": "",
      "elapsedTime": 918,
      "registerationOverview": {
        "vNet": 12,
        "securityGroup": 19,
        "sshKey": 6,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-us-east-1-vpc-0460e1e041a6cfeaa",
          "vNet: aws-us-east-1-vpc-02421c0a8d6ad36ab",
          "vNet: aws-us-east-1-vpc-06b14e870f3e34c39",
          "vNet: aws-us-east-1-vpc-0f5f185b6cfde2e9d",
          "vNet: aws-us-east-1-vpc-07fed58cd5129f325",
          "vNet: aws-us-east-1-vpc-0ef1eec1faef2308e",
          "vNet: aws-us-east-1-vpc-05d5e8401580dc3d1",
          "vNet: aws-us-east-1-vpc-00adf079",
          "vNet: aws-us-east-1-vpc-0d6ef734fc1d4b2d3",
          "vNet: aws-us-east-1-vpc-0b35c6dff6c480915",
          "vNet: aws-us-east-1-vpc-0caefe21503a25d20",
          "vNet: aws-us-east-1-vpc-02e5c0e303a29b82f",
          "securityGroup: aws-us-east-1-sg-0d196f38fd7e9147c",
          "securityGroup: aws-us-east-1-sg-0798e6df72c446da1",
          "securityGroup: aws-us-east-1-sg-0cb441b0b8fdf758b",
          "securityGroup: aws-us-east-1-sg-0b824e58fa544b324",
          "securityGroup: aws-us-east-1-sg-086979864ed6a03e2",
          "securityGroup: aws-us-east-1-sg-0a914984201aebcf4",
          "securityGroup: aws-us-east-1-sg-0a37a0d489c7665a2",
          "securityGroup: aws-us-east-1-sg-0a42e55a422133f24",
          "securityGroup: aws-us-east-1-sg-03a809d6fd158b9a0",
          "securityGroup: aws-us-east-1-sg-07f99fbb054e9a755",
          "securityGroup: aws-us-east-1-sg-0427d64be9227cd00",
          "securityGroup: aws-us-east-1-sg-09aea7731c23fd64b",
          "securityGroup: aws-us-east-1-sg-0a333686cedca5361",
          "securityGroup: aws-us-east-1-sg-0f4f108b8f82dc027",
          "securityGroup: aws-us-east-1-sg-0b6363268fdc6dfdd",
          "securityGroup: aws-us-east-1-sg-0e7123e5c9c53dece",
          "securityGroup: aws-us-east-1-sg-0c37e2d17d8759211",
          "securityGroup: aws-us-east-1-sg-6fad191f",
          "securityGroup: aws-us-east-1-sg-09dfbc850bbea4eb5",
          "sshKey: aws-us-east-1-jhseo-200828",
          "sshKey: aws-us-east-1-aws-us-east-1-jhseo-sshkey",
          "sshKey: aws-us-east-1-k8s-sykim-sshkey",
          "sshKey: aws-us-east-1-aws-us-east-1",
          "sshKey: aws-us-east-1-e1-aws-us-c5psbd543424jhjo39e0",
          "sshKey: aws-us-east-1-e1-aws-us-c6au8md434207t772jd0"
        ]
      }
    },
    {
      "connectionName": "aws-us-east-2",
      "systemMessage": "",
      "elapsedTime": 1011,
      "registerationOverview": {
        "vNet": 13,
        "securityGroup": 84,
        "sshKey": 9,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-us-east-2-vpc-0677e8ffec01e53d2",
          "vNet: aws-us-east-2-vpc-06f819c3ac1f04f89",
          "vNet: aws-us-east-2-vpc-0a1657b1860221c51",
          "vNet: aws-us-east-2-vpc-836f39ea",
          "vNet: aws-us-east-2-vpc-032fae3e26852f877",
          "vNet: aws-us-east-2-vpc-04efd5ab789c3f04f",
          "vNet: aws-us-east-2-vpc-08211e1f54a702f99",
          "vNet: aws-us-east-2-vpc-043c42840fe268ad4",
          "vNet: aws-us-east-2-vpc-0a7b90049658368d2",
          "vNet: aws-us-east-2-vpc-04cdc8e58ac408479",
          "vNet: aws-us-east-2-vpc-0f76e342f13ac384a",
          "vNet: aws-us-east-2-vpc-0bdba1fd8540567ad",
          "vNet: aws-us-east-2-vpc-0ce8f12cd4b6b47b2",
          "securityGroup: aws-us-east-2-sg-0044fd7130495d84f",
          "securityGroup: aws-us-east-2-sg-0067570f557818e64",
          "securityGroup: aws-us-east-2-sg-00b29a1c03b2d1570",
          "securityGroup: aws-us-east-2-sg-00d28d18d934d4546",
          "securityGroup: aws-us-east-2-sg-012c8badc143f64ff",
          "securityGroup: aws-us-east-2-sg-013be1134301b254e",
          "securityGroup: aws-us-east-2-sg-013e455c8f410b12e",
          "securityGroup: aws-us-east-2-sg-0195d64f96b4c6969",
          "securityGroup: aws-us-east-2-sg-019ff3cee72241a0e",
          "securityGroup: aws-us-east-2-sg-0214f11d8d78c4fd2",
          "securityGroup: aws-us-east-2-sg-02a3ade0dc5b40cbe",
          "securityGroup: aws-us-east-2-sg-02f8813511468f8f0",
          "securityGroup: aws-us-east-2-sg-031497c8d0ad2ff32",
          "securityGroup: aws-us-east-2-sg-03219ea24dab48f1c",
          "securityGroup: aws-us-east-2-sg-03682b8c913c42d4a",
          "securityGroup: aws-us-east-2-sg-0372091f201526f64",
          "securityGroup: aws-us-east-2-sg-03b8da64cafd8e87f",
          "securityGroup: aws-us-east-2-sg-03d90af932bf15da4",
          "securityGroup: aws-us-east-2-sg-041dcf30ef86d6373",
          "securityGroup: aws-us-east-2-sg-046e0b5e57895ff54",
          "securityGroup: aws-us-east-2-sg-048d2eca7ced5b535",
          "securityGroup: aws-us-east-2-sg-04f1fe489f1c388a6",
          "securityGroup: aws-us-east-2-sg-04f4807c57d842b7d",
          "securityGroup: aws-us-east-2-sg-04fb8cff26803f6d6",
          "securityGroup: aws-us-east-2-sg-0500baa9b2b51cc3a",
          "securityGroup: aws-us-east-2-sg-05205c4378bc070af",
          "securityGroup: aws-us-east-2-sg-053970222b66e3268",
          "securityGroup: aws-us-east-2-sg-055cf915a05a34cfe",
          "securityGroup: aws-us-east-2-sg-056c700b1032af98d",
          "securityGroup: aws-us-east-2-sg-05aa959c44f70fad4",
          "securityGroup: aws-us-east-2-sg-05f9aa4764bbf6896",
          "securityGroup: aws-us-east-2-sg-05fb99cbb67a168c7",
          "securityGroup: aws-us-east-2-sg-0601ad50fe0ee5788",
          "securityGroup: aws-us-east-2-sg-0603e3a6b16732150",
          "securityGroup: aws-us-east-2-sg-061bce9f47b8d996f",
          "securityGroup: aws-us-east-2-sg-061f696315b1ebdd4",
          "securityGroup: aws-us-east-2-sg-06894dcf7c612ae19",
          "securityGroup: aws-us-east-2-sg-069e1cb7eb4b6d284",
          "securityGroup: aws-us-east-2-sg-07977a2489b1be125",
          "securityGroup: aws-us-east-2-sg-07e133572bd1ac5d0",
          "securityGroup: aws-us-east-2-sg-082eeafa1937a9b33",
          "securityGroup: aws-us-east-2-sg-08377231dfcb08ee4",
          "securityGroup: aws-us-east-2-sg-08ae3db84f1d5e9c8",
          "securityGroup: aws-us-east-2-sg-08dbbf6a6e64652e2",
          "securityGroup: aws-us-east-2-sg-0916d4c5c66890944",
          "securityGroup: aws-us-east-2-sg-094585ef75debf25b",
          "securityGroup: aws-us-east-2-sg-094b453b38971beec",
          "securityGroup: aws-us-east-2-sg-09605a1251fb264e0",
          "securityGroup: aws-us-east-2-sg-09686d38e15f7bcf9",
          "securityGroup: aws-us-east-2-sg-09696bec4de47ea4d",
          "securityGroup: aws-us-east-2-sg-097c907a46d01f929",
          "securityGroup: aws-us-east-2-sg-09a22b08257339c5e",
          "securityGroup: aws-us-east-2-sg-09a3b53feb0a8aa09",
          "securityGroup: aws-us-east-2-sg-0a28dbd079c7fe800",
          "securityGroup: aws-us-east-2-sg-0a610f1024f4e2616",
          "securityGroup: aws-us-east-2-sg-0abfe1dd83fc5d813",
          "securityGroup: aws-us-east-2-sg-0af5e6f748c9f7ef4",
          "securityGroup: aws-us-east-2-sg-0b48db8ac842008b7",
          "securityGroup: aws-us-east-2-sg-0b4f8da4fc0b706a2",
          "securityGroup: aws-us-east-2-sg-0b7d9ecfcd8ad5ed5",
          "securityGroup: aws-us-east-2-sg-0c169b8a1fd30932f",
          "securityGroup: aws-us-east-2-sg-0c480c21f9c2f5841",
          "securityGroup: aws-us-east-2-sg-0c6250c2bf539dcd9",
          "securityGroup: aws-us-east-2-sg-0c73774b8ee8208d6",
          "securityGroup: aws-us-east-2-sg-0c79e0eac9cf4a8e3",
          "securityGroup: aws-us-east-2-sg-0c811ae3bf9da0708",
          "securityGroup: aws-us-east-2-sg-0c919e46ccc640b05",
          "securityGroup: aws-us-east-2-sg-0c993ea48be66847b",
          "securityGroup: aws-us-east-2-sg-0cce84d1085cfe336",
          "securityGroup: aws-us-east-2-sg-0cdb5e3ada6da1de2",
          "securityGroup: aws-us-east-2-sg-0d14d2328c66cd3be",
          "securityGroup: aws-us-east-2-sg-0d36388c394b55e82",
          "securityGroup: aws-us-east-2-sg-0d5e7e5ee2b9dd64b",
          "securityGroup: aws-us-east-2-sg-0d6744795199572b9",
          "securityGroup: aws-us-east-2-sg-0de18118c07413e5a",
          "securityGroup: aws-us-east-2-sg-0e493691fe079d07e",
          "securityGroup: aws-us-east-2-sg-0e4a8b384c0f3235f",
          "securityGroup: aws-us-east-2-sg-0eacc968fdc081bdb",
          "securityGroup: aws-us-east-2-sg-0edf38542fb18ebb6",
          "securityGroup: aws-us-east-2-sg-0ee96ec80549a5723",
          "securityGroup: aws-us-east-2-sg-0f16f4a5438edf06c",
          "securityGroup: aws-us-east-2-sg-0f9de9a9182befbc9",
          "securityGroup: aws-us-east-2-sg-0f9f34665fea69982",
          "securityGroup: aws-us-east-2-sg-5c519634",
          "sshKey: aws-us-east-2-mac",
          "sshKey: aws-us-east-2-second-key",
          "sshKey: aws-us-east-2-notebookkey",
          "sshKey: aws-us-east-2-powerkim-ohio",
          "sshKey: aws-us-east-2-aws-us-east-2-game04",
          "sshKey: aws-us-east-2-aws-us-east-2",
          "sshKey: aws-us-east-2-e1-aws-us-c5psbjd43424jhjo39o0",
          "sshKey: aws-us-east-2-e1-aws-us-c6au8sl434207t772jn0",
          "sshKey: aws-us-east-2-keypair-01-c9svj32ba5o2ussaahig"
        ]
      }
    },
    {
      "connectionName": "aws-us-west-1",
      "systemMessage": "",
      "elapsedTime": 895,
      "registerationOverview": {
        "vNet": 11,
        "securityGroup": 20,
        "sshKey": 6,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-us-west-1-vpc-0800f3bfe1a887915",
          "vNet: aws-us-west-1-vpc-0e9cd2b4fa9758a82",
          "vNet: aws-us-west-1-vpc-0d90d88cad5dd55ef",
          "vNet: aws-us-west-1-vpc-07fd97a6db6daecac",
          "vNet: aws-us-west-1-vpc-0ad666f4822ba79a4",
          "vNet: aws-us-west-1-vpc-0d54462f78afd3fdc",
          "vNet: aws-us-west-1-vpc-0d692c15bb937fc3a",
          "vNet: aws-us-west-1-vpc-04e871bc0d9e99cd4",
          "vNet: aws-us-west-1-vpc-00007945721b6f596",
          "vNet: aws-us-west-1-vpc-0fb364a29caf6625e",
          "vNet: aws-us-west-1-vpc-9662e5f1",
          "securityGroup: aws-us-west-1-sg-07b25570c3a6f72ff",
          "securityGroup: aws-us-west-1-sg-01388680070e84302",
          "securityGroup: aws-us-west-1-sg-0a43e0cb22f2d8863",
          "securityGroup: aws-us-west-1-sg-0f70a44c8a03a3b24",
          "securityGroup: aws-us-west-1-sg-4353043a",
          "securityGroup: aws-us-west-1-sg-0ecbaadadc30213a6",
          "securityGroup: aws-us-west-1-sg-0c2e2f03e5336c8e6",
          "securityGroup: aws-us-west-1-sg-0949d88521f60ffad",
          "securityGroup: aws-us-west-1-sg-020a7d7b5dc1cb381",
          "securityGroup: aws-us-west-1-sg-0fa5b942266eb8a86",
          "securityGroup: aws-us-west-1-sg-0f28c4e8494c5a35a",
          "securityGroup: aws-us-west-1-sg-03cd753d0fe56c05c",
          "securityGroup: aws-us-west-1-sg-04f40f54fc6f96d74",
          "securityGroup: aws-us-west-1-sg-00ed830a26e390b7e",
          "securityGroup: aws-us-west-1-sg-02c7eacd0b46b1370",
          "securityGroup: aws-us-west-1-sg-00e8d55d4dfbcdea8",
          "securityGroup: aws-us-west-1-sg-086d596f0391d070b",
          "securityGroup: aws-us-west-1-sg-045c216e67cc2fec2",
          "securityGroup: aws-us-west-1-sg-0fd67cf091a9fe050",
          "securityGroup: aws-us-west-1-sg-030014ece03df9808",
          "sshKey: aws-us-west-1-asw-key2-for-k8s",
          "sshKey: aws-us-west-1-aws-us-west-1",
          "sshKey: aws-us-west-1-aws-us-west-1-game04",
          "sshKey: aws-us-west-1-e1-aws-us-c5psbbl43424jhjo39c0",
          "sshKey: aws-us-west-1-e1-aws-us-c6au8kt434207t772jb0",
          "sshKey: aws-us-west-1-kimy-california"
        ]
      }
    },
    {
      "connectionName": "aws-us-west-2",
      "systemMessage": "",
      "elapsedTime": 990,
      "registerationOverview": {
        "vNet": 13,
        "securityGroup": 19,
        "sshKey": 5,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: aws-us-west-2-vpc-060749780116a13f2",
          "vNet: aws-us-west-2-vpc-0b0353ab11d175095",
          "vNet: aws-us-west-2-vpc-08be3b2ff7b0aeaeb",
          "vNet: aws-us-west-2-vpc-0cd07d0f7929cb3e5",
          "vNet: aws-us-west-2-vpc-07b13f04424e4083e",
          "vNet: aws-us-west-2-vpc-0b1f9e7ff69dd9e66",
          "vNet: aws-us-west-2-vpc-0dd38f6f4e55e8f32",
          "vNet: aws-us-west-2-vpc-0ca580f04c82267d9",
          "vNet: aws-us-west-2-vpc-e2afa684",
          "vNet: aws-us-west-2-vpc-070359a4e1f00e709",
          "vNet: aws-us-west-2-vpc-01fb40f3c29e0310b",
          "vNet: aws-us-west-2-vpc-0e8ac14650870b6e9",
          "vNet: aws-us-west-2-vpc-0d746447f4d7f23fe",
          "securityGroup: aws-us-west-2-sg-00e6fea59a01260f2",
          "securityGroup: aws-us-west-2-sg-0108bcf8b774b1fbc",
          "securityGroup: aws-us-west-2-sg-010f15ec06546cf0f",
          "securityGroup: aws-us-west-2-sg-01d825c3561cf9964",
          "securityGroup: aws-us-west-2-sg-031be3e676d622ee1",
          "securityGroup: aws-us-west-2-sg-033d49c21c818108b",
          "securityGroup: aws-us-west-2-sg-04189f4b13fb28d4b",
          "securityGroup: aws-us-west-2-sg-054b4e4fe7111ce9b",
          "securityGroup: aws-us-west-2-sg-07e04993a422ad784",
          "securityGroup: aws-us-west-2-sg-07f94316713346958",
          "securityGroup: aws-us-west-2-sg-08587369c7d754bf8",
          "securityGroup: aws-us-west-2-sg-086abfe5f9d194646",
          "securityGroup: aws-us-west-2-sg-09e00c1bbee2dec47",
          "securityGroup: aws-us-west-2-sg-0b7e597ef2bc4bf4d",
          "securityGroup: aws-us-west-2-sg-0dc1b04cb5751f30c",
          "securityGroup: aws-us-west-2-sg-0de963384f56289ee",
          "securityGroup: aws-us-west-2-sg-0edecd01094521676",
          "securityGroup: aws-us-west-2-sg-0ef53168450d6edd8",
          "securityGroup: aws-us-west-2-sg-7df80d01",
          "sshKey: aws-us-west-2-cloud-twin",
          "sshKey: aws-us-west-2-aws-us-west-2-game04",
          "sshKey: aws-us-west-2-aws-us-west-2",
          "sshKey: aws-us-west-2-e1-aws-us-c5psbkl43424jhjo39q0",
          "sshKey: aws-us-west-2-e1-aws-us-c6au8tt434207t772jp0"
        ]
      }
    },
    {
      "connectionName": "azure-australiacentral",
      "systemMessage": "",
      "elapsedTime": 5,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-australiacentral2",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-australiaeast",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-australiasoutheast",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-brazilsouth",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-canadacentral",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-canadaeast",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-centralindia",
      "systemMessage": "",
      "elapsedTime": 4,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-centralus",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-eastasia",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-eastus",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-eastus2",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-francecentral",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-francesouth",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'francesouth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-germanynorth",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'germanynorth' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-germanywestcentral",
      "systemMessage": "",
      "elapsedTime": 4,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-japaneast",
      "systemMessage": "",
      "elapsedTime": 4,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-japanwest",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-koreacentral",
      "systemMessage": "",
      "elapsedTime": 6,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-koreasouth",
      "systemMessage": "",
      "elapsedTime": 15,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-northcentralus",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-northeurope",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-norwayeast",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-norwaywest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'norwaywest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-southafricanorth",
      "systemMessage": "",
      "elapsedTime": 5,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-southafricawest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'southafricawest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-southcentralus",
      "systemMessage": "",
      "elapsedTime": 16,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-southeastasia",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-southindia",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-switzerlandnorth",
      "systemMessage": "",
      "elapsedTime": 4,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-switzerlandwest",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'switzerlandwest' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-uaecentral",
      "systemMessage": "{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n//{\"message\":\"resources.GroupsClient#CreateOrUpdate: Failure responding to request: StatusCode=400 -- Original Error: autorest/azure: Service returned an error. Status=400 Code=\\\"LocationNotAvailableForResourceGroup\\\" Message=\\\"The provided location 'uaecentral' is not available for resource group. List of available regions is 'centralus,eastasia,southeastasia,eastus,eastus2,westus,westus2,northcentralus,southcentralus,westcentralus,northeurope,westeurope,japaneast,japanwest,brazilsouth,australiasoutheast,australiaeast,westindia,southindia,centralindia,canadacentral,canadaeast,uksouth,ukwest,koreacentral,koreasouth,francecentral,southafricanorth,uaenorth,australiacentral,switzerlandnorth,germanywestcentral,norwayeast,jioindiawest,westus3,swedencentral,australiacentral2'.\\\"\"}\n",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-uaenorth",
      "systemMessage": "",
      "elapsedTime": 7,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-uksouth",
      "systemMessage": "",
      "elapsedTime": 11,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-ukwest",
      "systemMessage": "",
      "elapsedTime": 6,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-westcentralus",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-westeurope",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "azure-westindia",
      "systemMessage": "",
      "elapsedTime": 100,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 6
      },
      "registerationOutputs": {
        "output": [
          "vNet: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-network-virtualnetworks-barista-a-c6begngvn0pblsmh8utg  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westindia-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-network-virtualnetworks-barista-a-c6bk6pgvn0pblsmh90bg  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westindia-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "securityGroup: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-network-networksecuritygroups-azr-conn-c6bk6sovn0pblsmh90cg  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-network-networksecuritygroups-azr-mum-s-c6dls90vn0pblsmh913g  [Failed] Failed to get the TbVNetInfo not defined.",
          "sshKey: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-compute-sshpublickeys-barista-a-c6beo1ovn0pblsmh8vh0  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westindia-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westindia-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westindia-tb-providers-microsoft-compute-sshpublickeys-barista-a-c6bk6ugvn0pblsmh90d0  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westindia-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n"
        ]
      }
    },
    {
      "connectionName": "azure-westus",
      "systemMessage": "",
      "elapsedTime": 19,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 20
      },
      "registerationOutputs": {
        "output": [
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c6fe5fk87f43a5j1vo8g  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c6gc9r2ea7jr44dkavm0  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c8512dp3lp38j3l877h0  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c8nucg073dso2ifii3bg  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c8onvld9ncde585iub2g  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c8oo6k59ncd2hakvk4n0  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "vNet: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-virtualnetworks-ns01-ns01-c92mb4aphfa9uae9d6tg  [Failed] {\"message\":\"network.VirtualNetworksClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Network/virtualNetworks/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-ns01-c92mb8qphfa9uae9d6v0  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c6fe5ks87f43a5j1voa0  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c6gc9vaea7jr44dkavng  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c8512ip3lp38j3l877ig  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c8nuck873dso2ifii3d0  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c8onvqt9ncde585iub40  [Failed] Failed to get the TbVNetInfo not defined.",
          "securityGroup: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-network-networksecuritygroups-ns01-syst-c8oo6pd9ncd2hakvk4og  [Failed] Failed to get the TbVNetInfo not defined.",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c6fe5j487f43a5j1vo9g  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c6gc9uaea7jr44dkavn0  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c8nucj873dso2ifii3cg  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c8onvpd9ncde585iub3g  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c8oo6nl9ncd2hakvk4o0  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n",
          "sshKey: azure-westus-subscriptions-a20fed83-96bd-4480-92a9-140b8e3b7c3a-resourcegroups-cb-tumblebug-azure-westus-tb-providers-microsoft-compute-sshpublickeys-ns01-ns01-c92mb7iphfa9uae9d6ug  [Failed] {\"message\":\"Failed to Get Key. err = compute.SSHPublicKeysClient#Get: Failure responding to request: StatusCode=404 -- Original Error: autorest/azure: Service returned an error. Status=404 Code=\\\"ResourceNotFound\\\" Message=\\\"The Resource 'Microsoft.Compute/sshPublicKeys/subscriptions' under resource group 'cb-tumblebug-azure-westus-tb' was not found. For more details please go to https://aka.ms/ARMResourceNotFoundFix\\\"\"}\n"
        ]
      }
    },
    {
      "connectionName": "azure-westus2",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "gcp-asia-east1",
      "systemMessage": "",
      "elapsedTime": 336,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-east1-default",
          "securityGroup: gcp-asia-east1-default-allow-icmp",
          "securityGroup: gcp-asia-east1-default-allow-internal",
          "securityGroup: gcp-asia-east1-default-allow-rdp",
          "securityGroup: gcp-asia-east1-default-allow-ssh",
          "securityGroup: gcp-asia-east1-http-port",
          "securityGroup: gcp-asia-east1-open-all-sean-oh",
          "securityGroup: gcp-asia-east1-tcp-2019",
          "securityGroup: gcp-asia-east1-tcp-443",
          "securityGroup: gcp-asia-east1-tcp-4789",
          "securityGroup: gcp-asia-east1-tcp-5000",
          "securityGroup: gcp-asia-east1-tcp-5044",
          "securityGroup: gcp-asia-east1-tcp-80",
          "securityGroup: gcp-asia-east1-tcp-8080",
          "securityGroup: gcp-asia-east1-tcp-8192",
          "securityGroup: gcp-asia-east1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-east2",
      "systemMessage": "",
      "elapsedTime": 374,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-east2-default",
          "securityGroup: gcp-asia-east2-default-allow-icmp",
          "securityGroup: gcp-asia-east2-default-allow-internal",
          "securityGroup: gcp-asia-east2-default-allow-rdp",
          "securityGroup: gcp-asia-east2-default-allow-ssh",
          "securityGroup: gcp-asia-east2-http-port",
          "securityGroup: gcp-asia-east2-open-all-sean-oh",
          "securityGroup: gcp-asia-east2-tcp-2019",
          "securityGroup: gcp-asia-east2-tcp-443",
          "securityGroup: gcp-asia-east2-tcp-4789",
          "securityGroup: gcp-asia-east2-tcp-5000",
          "securityGroup: gcp-asia-east2-tcp-5044",
          "securityGroup: gcp-asia-east2-tcp-80",
          "securityGroup: gcp-asia-east2-tcp-8080",
          "securityGroup: gcp-asia-east2-tcp-8192",
          "securityGroup: gcp-asia-east2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-northeast1",
      "systemMessage": "",
      "elapsedTime": 319,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-northeast1-default",
          "securityGroup: gcp-asia-northeast1-default-allow-icmp",
          "securityGroup: gcp-asia-northeast1-default-allow-internal",
          "securityGroup: gcp-asia-northeast1-default-allow-rdp",
          "securityGroup: gcp-asia-northeast1-default-allow-ssh",
          "securityGroup: gcp-asia-northeast1-http-port",
          "securityGroup: gcp-asia-northeast1-open-all-sean-oh",
          "securityGroup: gcp-asia-northeast1-tcp-2019",
          "securityGroup: gcp-asia-northeast1-tcp-443",
          "securityGroup: gcp-asia-northeast1-tcp-4789",
          "securityGroup: gcp-asia-northeast1-tcp-5000",
          "securityGroup: gcp-asia-northeast1-tcp-5044",
          "securityGroup: gcp-asia-northeast1-tcp-80",
          "securityGroup: gcp-asia-northeast1-tcp-8080",
          "securityGroup: gcp-asia-northeast1-tcp-8192",
          "securityGroup: gcp-asia-northeast1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-northeast2",
      "systemMessage": "",
      "elapsedTime": 418,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-northeast2-default",
          "securityGroup: gcp-asia-northeast2-default-allow-icmp",
          "securityGroup: gcp-asia-northeast2-default-allow-internal",
          "securityGroup: gcp-asia-northeast2-default-allow-rdp",
          "securityGroup: gcp-asia-northeast2-default-allow-ssh",
          "securityGroup: gcp-asia-northeast2-http-port",
          "securityGroup: gcp-asia-northeast2-open-all-sean-oh",
          "securityGroup: gcp-asia-northeast2-tcp-2019",
          "securityGroup: gcp-asia-northeast2-tcp-443",
          "securityGroup: gcp-asia-northeast2-tcp-4789",
          "securityGroup: gcp-asia-northeast2-tcp-5000",
          "securityGroup: gcp-asia-northeast2-tcp-5044",
          "securityGroup: gcp-asia-northeast2-tcp-80",
          "securityGroup: gcp-asia-northeast2-tcp-8080",
          "securityGroup: gcp-asia-northeast2-tcp-8192",
          "securityGroup: gcp-asia-northeast2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-northeast3",
      "systemMessage": "",
      "elapsedTime": 438,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-northeast3-default",
          "securityGroup: gcp-asia-northeast3-default-allow-icmp",
          "securityGroup: gcp-asia-northeast3-default-allow-internal",
          "securityGroup: gcp-asia-northeast3-default-allow-rdp",
          "securityGroup: gcp-asia-northeast3-default-allow-ssh",
          "securityGroup: gcp-asia-northeast3-http-port",
          "securityGroup: gcp-asia-northeast3-open-all-sean-oh",
          "securityGroup: gcp-asia-northeast3-tcp-2019",
          "securityGroup: gcp-asia-northeast3-tcp-443",
          "securityGroup: gcp-asia-northeast3-tcp-4789",
          "securityGroup: gcp-asia-northeast3-tcp-5000",
          "securityGroup: gcp-asia-northeast3-tcp-5044",
          "securityGroup: gcp-asia-northeast3-tcp-80",
          "securityGroup: gcp-asia-northeast3-tcp-8080",
          "securityGroup: gcp-asia-northeast3-tcp-8192",
          "securityGroup: gcp-asia-northeast3-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-south1",
      "systemMessage": "",
      "elapsedTime": 250,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-south1-default",
          "securityGroup: gcp-asia-south1-default-allow-icmp",
          "securityGroup: gcp-asia-south1-default-allow-internal",
          "securityGroup: gcp-asia-south1-default-allow-rdp",
          "securityGroup: gcp-asia-south1-default-allow-ssh",
          "securityGroup: gcp-asia-south1-http-port",
          "securityGroup: gcp-asia-south1-open-all-sean-oh",
          "securityGroup: gcp-asia-south1-tcp-2019",
          "securityGroup: gcp-asia-south1-tcp-443",
          "securityGroup: gcp-asia-south1-tcp-4789",
          "securityGroup: gcp-asia-south1-tcp-5000",
          "securityGroup: gcp-asia-south1-tcp-5044",
          "securityGroup: gcp-asia-south1-tcp-80",
          "securityGroup: gcp-asia-south1-tcp-8080",
          "securityGroup: gcp-asia-south1-tcp-8192",
          "securityGroup: gcp-asia-south1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-southeast1",
      "systemMessage": "",
      "elapsedTime": 86,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-southeast1-default",
          "securityGroup: gcp-asia-southeast1-default-allow-icmp",
          "securityGroup: gcp-asia-southeast1-default-allow-internal",
          "securityGroup: gcp-asia-southeast1-default-allow-rdp",
          "securityGroup: gcp-asia-southeast1-default-allow-ssh",
          "securityGroup: gcp-asia-southeast1-http-port",
          "securityGroup: gcp-asia-southeast1-open-all-sean-oh",
          "securityGroup: gcp-asia-southeast1-tcp-2019",
          "securityGroup: gcp-asia-southeast1-tcp-443",
          "securityGroup: gcp-asia-southeast1-tcp-4789",
          "securityGroup: gcp-asia-southeast1-tcp-5000",
          "securityGroup: gcp-asia-southeast1-tcp-5044",
          "securityGroup: gcp-asia-southeast1-tcp-80",
          "securityGroup: gcp-asia-southeast1-tcp-8080",
          "securityGroup: gcp-asia-southeast1-tcp-8192",
          "securityGroup: gcp-asia-southeast1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-asia-southeast2",
      "systemMessage": "",
      "elapsedTime": 381,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-asia-southeast2-default",
          "securityGroup: gcp-asia-southeast2-default-allow-icmp",
          "securityGroup: gcp-asia-southeast2-default-allow-internal",
          "securityGroup: gcp-asia-southeast2-default-allow-rdp",
          "securityGroup: gcp-asia-southeast2-default-allow-ssh",
          "securityGroup: gcp-asia-southeast2-http-port",
          "securityGroup: gcp-asia-southeast2-open-all-sean-oh",
          "securityGroup: gcp-asia-southeast2-tcp-2019",
          "securityGroup: gcp-asia-southeast2-tcp-443",
          "securityGroup: gcp-asia-southeast2-tcp-4789",
          "securityGroup: gcp-asia-southeast2-tcp-5000",
          "securityGroup: gcp-asia-southeast2-tcp-5044",
          "securityGroup: gcp-asia-southeast2-tcp-80",
          "securityGroup: gcp-asia-southeast2-tcp-8080",
          "securityGroup: gcp-asia-southeast2-tcp-8192",
          "securityGroup: gcp-asia-southeast2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-australia-southeast1",
      "systemMessage": "",
      "elapsedTime": 341,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-australia-southeast1-default",
          "securityGroup: gcp-australia-southeast1-default-allow-icmp",
          "securityGroup: gcp-australia-southeast1-default-allow-internal",
          "securityGroup: gcp-australia-southeast1-default-allow-rdp",
          "securityGroup: gcp-australia-southeast1-default-allow-ssh",
          "securityGroup: gcp-australia-southeast1-http-port",
          "securityGroup: gcp-australia-southeast1-open-all-sean-oh",
          "securityGroup: gcp-australia-southeast1-tcp-2019",
          "securityGroup: gcp-australia-southeast1-tcp-443",
          "securityGroup: gcp-australia-southeast1-tcp-4789",
          "securityGroup: gcp-australia-southeast1-tcp-5000",
          "securityGroup: gcp-australia-southeast1-tcp-5044",
          "securityGroup: gcp-australia-southeast1-tcp-80",
          "securityGroup: gcp-australia-southeast1-tcp-8080",
          "securityGroup: gcp-australia-southeast1-tcp-8192",
          "securityGroup: gcp-australia-southeast1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-central2",
      "systemMessage": "",
      "elapsedTime": 189,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-central2-default",
          "securityGroup: gcp-europe-central2-default-allow-icmp",
          "securityGroup: gcp-europe-central2-default-allow-internal",
          "securityGroup: gcp-europe-central2-default-allow-rdp",
          "securityGroup: gcp-europe-central2-default-allow-ssh",
          "securityGroup: gcp-europe-central2-http-port",
          "securityGroup: gcp-europe-central2-open-all-sean-oh",
          "securityGroup: gcp-europe-central2-tcp-2019",
          "securityGroup: gcp-europe-central2-tcp-443",
          "securityGroup: gcp-europe-central2-tcp-4789",
          "securityGroup: gcp-europe-central2-tcp-5000",
          "securityGroup: gcp-europe-central2-tcp-5044",
          "securityGroup: gcp-europe-central2-tcp-80",
          "securityGroup: gcp-europe-central2-tcp-8080",
          "securityGroup: gcp-europe-central2-tcp-8192",
          "securityGroup: gcp-europe-central2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-north1",
      "systemMessage": "",
      "elapsedTime": 410,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-north1-default",
          "securityGroup: gcp-europe-north1-default-allow-icmp",
          "securityGroup: gcp-europe-north1-default-allow-internal",
          "securityGroup: gcp-europe-north1-default-allow-rdp",
          "securityGroup: gcp-europe-north1-default-allow-ssh",
          "securityGroup: gcp-europe-north1-http-port",
          "securityGroup: gcp-europe-north1-open-all-sean-oh",
          "securityGroup: gcp-europe-north1-tcp-2019",
          "securityGroup: gcp-europe-north1-tcp-443",
          "securityGroup: gcp-europe-north1-tcp-4789",
          "securityGroup: gcp-europe-north1-tcp-5000",
          "securityGroup: gcp-europe-north1-tcp-5044",
          "securityGroup: gcp-europe-north1-tcp-80",
          "securityGroup: gcp-europe-north1-tcp-8080",
          "securityGroup: gcp-europe-north1-tcp-8192",
          "securityGroup: gcp-europe-north1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-west1",
      "systemMessage": "",
      "elapsedTime": 321,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-west1-default",
          "securityGroup: gcp-europe-west1-default-allow-icmp",
          "securityGroup: gcp-europe-west1-default-allow-internal",
          "securityGroup: gcp-europe-west1-default-allow-rdp",
          "securityGroup: gcp-europe-west1-default-allow-ssh",
          "securityGroup: gcp-europe-west1-http-port",
          "securityGroup: gcp-europe-west1-open-all-sean-oh",
          "securityGroup: gcp-europe-west1-tcp-2019",
          "securityGroup: gcp-europe-west1-tcp-443",
          "securityGroup: gcp-europe-west1-tcp-4789",
          "securityGroup: gcp-europe-west1-tcp-5000",
          "securityGroup: gcp-europe-west1-tcp-5044",
          "securityGroup: gcp-europe-west1-tcp-80",
          "securityGroup: gcp-europe-west1-tcp-8080",
          "securityGroup: gcp-europe-west1-tcp-8192",
          "securityGroup: gcp-europe-west1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-west2",
      "systemMessage": "",
      "elapsedTime": 399,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-west2-default",
          "securityGroup: gcp-europe-west2-default-allow-icmp",
          "securityGroup: gcp-europe-west2-default-allow-internal",
          "securityGroup: gcp-europe-west2-default-allow-rdp",
          "securityGroup: gcp-europe-west2-default-allow-ssh",
          "securityGroup: gcp-europe-west2-http-port",
          "securityGroup: gcp-europe-west2-open-all-sean-oh",
          "securityGroup: gcp-europe-west2-tcp-2019",
          "securityGroup: gcp-europe-west2-tcp-443",
          "securityGroup: gcp-europe-west2-tcp-4789",
          "securityGroup: gcp-europe-west2-tcp-5000",
          "securityGroup: gcp-europe-west2-tcp-5044",
          "securityGroup: gcp-europe-west2-tcp-80",
          "securityGroup: gcp-europe-west2-tcp-8080",
          "securityGroup: gcp-europe-west2-tcp-8192",
          "securityGroup: gcp-europe-west2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-west3",
      "systemMessage": "",
      "elapsedTime": 402,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-west3-default",
          "securityGroup: gcp-europe-west3-default-allow-icmp",
          "securityGroup: gcp-europe-west3-default-allow-internal",
          "securityGroup: gcp-europe-west3-default-allow-rdp",
          "securityGroup: gcp-europe-west3-default-allow-ssh",
          "securityGroup: gcp-europe-west3-http-port",
          "securityGroup: gcp-europe-west3-open-all-sean-oh",
          "securityGroup: gcp-europe-west3-tcp-2019",
          "securityGroup: gcp-europe-west3-tcp-443",
          "securityGroup: gcp-europe-west3-tcp-4789",
          "securityGroup: gcp-europe-west3-tcp-5000",
          "securityGroup: gcp-europe-west3-tcp-5044",
          "securityGroup: gcp-europe-west3-tcp-80",
          "securityGroup: gcp-europe-west3-tcp-8080",
          "securityGroup: gcp-europe-west3-tcp-8192",
          "securityGroup: gcp-europe-west3-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-west4",
      "systemMessage": "",
      "elapsedTime": 398,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-west4-default",
          "securityGroup: gcp-europe-west4-default-allow-icmp",
          "securityGroup: gcp-europe-west4-default-allow-internal",
          "securityGroup: gcp-europe-west4-default-allow-rdp",
          "securityGroup: gcp-europe-west4-default-allow-ssh",
          "securityGroup: gcp-europe-west4-http-port",
          "securityGroup: gcp-europe-west4-open-all-sean-oh",
          "securityGroup: gcp-europe-west4-tcp-2019",
          "securityGroup: gcp-europe-west4-tcp-443",
          "securityGroup: gcp-europe-west4-tcp-4789",
          "securityGroup: gcp-europe-west4-tcp-5000",
          "securityGroup: gcp-europe-west4-tcp-5044",
          "securityGroup: gcp-europe-west4-tcp-80",
          "securityGroup: gcp-europe-west4-tcp-8080",
          "securityGroup: gcp-europe-west4-tcp-8192",
          "securityGroup: gcp-europe-west4-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-europe-west6",
      "systemMessage": "",
      "elapsedTime": 370,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-europe-west6-default",
          "securityGroup: gcp-europe-west6-default-allow-icmp",
          "securityGroup: gcp-europe-west6-default-allow-internal",
          "securityGroup: gcp-europe-west6-default-allow-rdp",
          "securityGroup: gcp-europe-west6-default-allow-ssh",
          "securityGroup: gcp-europe-west6-http-port",
          "securityGroup: gcp-europe-west6-open-all-sean-oh",
          "securityGroup: gcp-europe-west6-tcp-2019",
          "securityGroup: gcp-europe-west6-tcp-443",
          "securityGroup: gcp-europe-west6-tcp-4789",
          "securityGroup: gcp-europe-west6-tcp-5000",
          "securityGroup: gcp-europe-west6-tcp-5044",
          "securityGroup: gcp-europe-west6-tcp-80",
          "securityGroup: gcp-europe-west6-tcp-8080",
          "securityGroup: gcp-europe-west6-tcp-8192",
          "securityGroup: gcp-europe-west6-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-northamerica-northeast1",
      "systemMessage": "",
      "elapsedTime": 302,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-northamerica-northeast1-default",
          "securityGroup: gcp-northamerica-northeast1-default-allow-icmp",
          "securityGroup: gcp-northamerica-northeast1-default-allow-internal",
          "securityGroup: gcp-northamerica-northeast1-default-allow-rdp",
          "securityGroup: gcp-northamerica-northeast1-default-allow-ssh",
          "securityGroup: gcp-northamerica-northeast1-http-port",
          "securityGroup: gcp-northamerica-northeast1-open-all-sean-oh",
          "securityGroup: gcp-northamerica-northeast1-tcp-2019",
          "securityGroup: gcp-northamerica-northeast1-tcp-443",
          "securityGroup: gcp-northamerica-northeast1-tcp-4789",
          "securityGroup: gcp-northamerica-northeast1-tcp-5000",
          "securityGroup: gcp-northamerica-northeast1-tcp-5044",
          "securityGroup: gcp-northamerica-northeast1-tcp-80",
          "securityGroup: gcp-northamerica-northeast1-tcp-8080",
          "securityGroup: gcp-northamerica-northeast1-tcp-8192",
          "securityGroup: gcp-northamerica-northeast1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-southamerica-east1",
      "systemMessage": "",
      "elapsedTime": 432,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-southamerica-east1-default",
          "securityGroup: gcp-southamerica-east1-default-allow-icmp",
          "securityGroup: gcp-southamerica-east1-default-allow-internal",
          "securityGroup: gcp-southamerica-east1-default-allow-rdp",
          "securityGroup: gcp-southamerica-east1-default-allow-ssh",
          "securityGroup: gcp-southamerica-east1-http-port",
          "securityGroup: gcp-southamerica-east1-open-all-sean-oh",
          "securityGroup: gcp-southamerica-east1-tcp-2019",
          "securityGroup: gcp-southamerica-east1-tcp-443",
          "securityGroup: gcp-southamerica-east1-tcp-4789",
          "securityGroup: gcp-southamerica-east1-tcp-5000",
          "securityGroup: gcp-southamerica-east1-tcp-5044",
          "securityGroup: gcp-southamerica-east1-tcp-80",
          "securityGroup: gcp-southamerica-east1-tcp-8080",
          "securityGroup: gcp-southamerica-east1-tcp-8192",
          "securityGroup: gcp-southamerica-east1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-central1",
      "systemMessage": "",
      "elapsedTime": 290,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-central1-default",
          "securityGroup: gcp-us-central1-default-allow-icmp",
          "securityGroup: gcp-us-central1-default-allow-internal",
          "securityGroup: gcp-us-central1-default-allow-rdp",
          "securityGroup: gcp-us-central1-default-allow-ssh",
          "securityGroup: gcp-us-central1-http-port",
          "securityGroup: gcp-us-central1-open-all-sean-oh",
          "securityGroup: gcp-us-central1-tcp-2019",
          "securityGroup: gcp-us-central1-tcp-443",
          "securityGroup: gcp-us-central1-tcp-4789",
          "securityGroup: gcp-us-central1-tcp-5000",
          "securityGroup: gcp-us-central1-tcp-5044",
          "securityGroup: gcp-us-central1-tcp-80",
          "securityGroup: gcp-us-central1-tcp-8080",
          "securityGroup: gcp-us-central1-tcp-8192",
          "securityGroup: gcp-us-central1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-east1",
      "systemMessage": "",
      "elapsedTime": 267,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-east1-default",
          "securityGroup: gcp-us-east1-default-allow-icmp",
          "securityGroup: gcp-us-east1-default-allow-internal",
          "securityGroup: gcp-us-east1-default-allow-rdp",
          "securityGroup: gcp-us-east1-default-allow-ssh",
          "securityGroup: gcp-us-east1-http-port",
          "securityGroup: gcp-us-east1-open-all-sean-oh",
          "securityGroup: gcp-us-east1-tcp-2019",
          "securityGroup: gcp-us-east1-tcp-443",
          "securityGroup: gcp-us-east1-tcp-4789",
          "securityGroup: gcp-us-east1-tcp-5000",
          "securityGroup: gcp-us-east1-tcp-5044",
          "securityGroup: gcp-us-east1-tcp-80",
          "securityGroup: gcp-us-east1-tcp-8080",
          "securityGroup: gcp-us-east1-tcp-8192",
          "securityGroup: gcp-us-east1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-east4",
      "systemMessage": "",
      "elapsedTime": 224,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-east4-default",
          "securityGroup: gcp-us-east4-default-allow-icmp",
          "securityGroup: gcp-us-east4-default-allow-internal",
          "securityGroup: gcp-us-east4-default-allow-rdp",
          "securityGroup: gcp-us-east4-default-allow-ssh",
          "securityGroup: gcp-us-east4-http-port",
          "securityGroup: gcp-us-east4-open-all-sean-oh",
          "securityGroup: gcp-us-east4-tcp-2019",
          "securityGroup: gcp-us-east4-tcp-443",
          "securityGroup: gcp-us-east4-tcp-4789",
          "securityGroup: gcp-us-east4-tcp-5000",
          "securityGroup: gcp-us-east4-tcp-5044",
          "securityGroup: gcp-us-east4-tcp-80",
          "securityGroup: gcp-us-east4-tcp-8080",
          "securityGroup: gcp-us-east4-tcp-8192",
          "securityGroup: gcp-us-east4-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-west1",
      "systemMessage": "",
      "elapsedTime": 443,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-west1-default",
          "securityGroup: gcp-us-west1-default-allow-icmp",
          "securityGroup: gcp-us-west1-default-allow-internal",
          "securityGroup: gcp-us-west1-default-allow-rdp",
          "securityGroup: gcp-us-west1-default-allow-ssh",
          "securityGroup: gcp-us-west1-http-port",
          "securityGroup: gcp-us-west1-open-all-sean-oh",
          "securityGroup: gcp-us-west1-tcp-2019",
          "securityGroup: gcp-us-west1-tcp-443",
          "securityGroup: gcp-us-west1-tcp-4789",
          "securityGroup: gcp-us-west1-tcp-5000",
          "securityGroup: gcp-us-west1-tcp-5044",
          "securityGroup: gcp-us-west1-tcp-80",
          "securityGroup: gcp-us-west1-tcp-8080",
          "securityGroup: gcp-us-west1-tcp-8192",
          "securityGroup: gcp-us-west1-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-west2",
      "systemMessage": "",
      "elapsedTime": 472,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-west2-default",
          "securityGroup: gcp-us-west2-default-allow-icmp",
          "securityGroup: gcp-us-west2-default-allow-internal",
          "securityGroup: gcp-us-west2-default-allow-rdp",
          "securityGroup: gcp-us-west2-default-allow-ssh",
          "securityGroup: gcp-us-west2-http-port",
          "securityGroup: gcp-us-west2-open-all-sean-oh",
          "securityGroup: gcp-us-west2-tcp-2019",
          "securityGroup: gcp-us-west2-tcp-443",
          "securityGroup: gcp-us-west2-tcp-4789",
          "securityGroup: gcp-us-west2-tcp-5000",
          "securityGroup: gcp-us-west2-tcp-5044",
          "securityGroup: gcp-us-west2-tcp-80",
          "securityGroup: gcp-us-west2-tcp-8080",
          "securityGroup: gcp-us-west2-tcp-8192",
          "securityGroup: gcp-us-west2-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-west3",
      "systemMessage": "",
      "elapsedTime": 344,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-west3-default",
          "securityGroup: gcp-us-west3-default-allow-icmp",
          "securityGroup: gcp-us-west3-default-allow-internal",
          "securityGroup: gcp-us-west3-default-allow-rdp",
          "securityGroup: gcp-us-west3-default-allow-ssh",
          "securityGroup: gcp-us-west3-http-port",
          "securityGroup: gcp-us-west3-open-all-sean-oh",
          "securityGroup: gcp-us-west3-tcp-2019",
          "securityGroup: gcp-us-west3-tcp-443",
          "securityGroup: gcp-us-west3-tcp-4789",
          "securityGroup: gcp-us-west3-tcp-5000",
          "securityGroup: gcp-us-west3-tcp-5044",
          "securityGroup: gcp-us-west3-tcp-80",
          "securityGroup: gcp-us-west3-tcp-8080",
          "securityGroup: gcp-us-west3-tcp-8192",
          "securityGroup: gcp-us-west3-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "gcp-us-west4",
      "systemMessage": "",
      "elapsedTime": 470,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 15,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: gcp-us-west4-default",
          "securityGroup: gcp-us-west4-default-allow-icmp",
          "securityGroup: gcp-us-west4-default-allow-internal",
          "securityGroup: gcp-us-west4-default-allow-rdp",
          "securityGroup: gcp-us-west4-default-allow-ssh",
          "securityGroup: gcp-us-west4-http-port",
          "securityGroup: gcp-us-west4-open-all-sean-oh",
          "securityGroup: gcp-us-west4-tcp-2019",
          "securityGroup: gcp-us-west4-tcp-443",
          "securityGroup: gcp-us-west4-tcp-4789",
          "securityGroup: gcp-us-west4-tcp-5000",
          "securityGroup: gcp-us-west4-tcp-5044",
          "securityGroup: gcp-us-west4-tcp-80",
          "securityGroup: gcp-us-west4-tcp-8080",
          "securityGroup: gcp-us-west4-tcp-8192",
          "securityGroup: gcp-us-west4-tcp-9200"
        ]
      }
    },
    {
      "connectionName": "ibm-au-syd",
      "systemMessage": "",
      "elapsedTime": 11,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-br-sao",
      "systemMessage": "",
      "elapsedTime": 36,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 2,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: ibm-br-sao-r042-a18ec8bb-9139-44b9-8c5e-d2ff99ee1f4e",
          "securityGroup: ibm-br-sao-r042-0873669c-6ba6-4434-96f1-837cddf1b19a",
          "securityGroup: ibm-br-sao-r042-e883d2b6-f53b-4f83-a235-eb9fa41de395"
        ]
      }
    },
    {
      "connectionName": "ibm-ca-tor",
      "systemMessage": "",
      "elapsedTime": 13,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-eu-de",
      "systemMessage": "",
      "elapsedTime": 11,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-eu-gb",
      "systemMessage": "",
      "elapsedTime": 15,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-jp-osa",
      "systemMessage": "",
      "elapsedTime": 11,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-jp-tok",
      "systemMessage": "",
      "elapsedTime": 12,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-us-east",
      "systemMessage": "",
      "elapsedTime": 9,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ibm-us-south",
      "systemMessage": "",
      "elapsedTime": 52,
      "registerationOverview": {
        "vNet": 1,
        "securityGroup": 2,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": [
          "vNet: ibm-us-south-r006-242368c3-f2b2-40ea-bad9-33134ebfa770",
          "securityGroup: ibm-us-south-r006-d4abdb30-902c-4ddd-a1ae-203fa106001a",
          "securityGroup: ibm-us-south-r006-e6314178-861a-4f30-9835-3172bb9443ef"
        ]
      }
    },
    {
      "connectionName": "mock-seoul",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ncp-germany",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ncp-japan",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ncp-korea1",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ncp-singapore",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "ncp-us-western",
      "systemMessage": "{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n//{\"message\":\"NCP is not supported static Cloud Driver!!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "openstack-region01",
      "systemMessage": "{\"message\":\"cloudtwin-credential01: does not exist!\"}\n//{\"message\":\"cloudtwin-credential01: does not exist!\"}\n//{\"message\":\"cloudtwin-credential01: does not exist!\"}\n",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-bangkok",
      "systemMessage": "",
      "elapsedTime": 5,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-beijing",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-chengdu",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-chongqing",
      "systemMessage": "",
      "elapsedTime": 11,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-guangzhou",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-hongkong",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-jakarta",
      "systemMessage": "",
      "elapsedTime": 1,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-mumbai",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-nanjing",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-seoul",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-shanghai",
      "systemMessage": "",
      "elapsedTime": 5,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-singapore",
      "systemMessage": "",
      "elapsedTime": 5,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-ap-tokyo",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-eu-frankfurt",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-eu-moscow",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-na-ashburn",
      "systemMessage": "",
      "elapsedTime": 2,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-na-siliconvalley",
      "systemMessage": "",
      "elapsedTime": 10,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "tencent-na-toronto",
      "systemMessage": "",
      "elapsedTime": 4,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "testcloud01-seoul",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "testcloud02-canada",
      "systemMessage": "",
      "elapsedTime": 3,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    },
    {
      "connectionName": "testcloud03-frankfurt",
      "systemMessage": "",
      "elapsedTime": 0,
      "registerationOverview": {
        "vNet": 0,
        "securityGroup": 0,
        "sshKey": 0,
        "vm": 0,
        "failed": 0
      },
      "registerationOutputs": {
        "output": null
      }
    }
  ]
}
```

</p></details>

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
