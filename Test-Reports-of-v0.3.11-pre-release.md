- #### [Tested version] https://github.com/cloud-barista/cb-tumblebug/releases/tag/v0.3.11

- #### [Env var] https://github.com/cloud-barista/cb-tumblebug/blob/master/conf/setup.env

- #### [Target CSP] AWS, GCP, Azure, Alibaba, CloudIt

- #### [Target Resources] Image, Spec, VPC/Subnet, SecurityGroup, KeyPair, MCIS (VM)

- #### [Test Tools] [Test Scripts](https://github.com/cloud-barista/cb-tumblebug/tree/master/src/testclient/scripts)
  - ##### [1.configureSpider/register-cloud.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/1.configureSpider/register-cloud.sh)
  - ##### [2.configureTumblebug/create-ns.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/2.configureTumblebug/create-ns.sh)
  - ##### [3.vNet/create-vNet.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/3.vNet/create-vNet.sh)
  - ##### [4.securityGroup/create-securityGroup.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/4.securityGroup/create-securityGroup.sh)
  - ##### [5.sshKey/create-sshKey.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/5.sshKey/create-sshKey.sh)
  - ##### [6.image/registerImageWithId.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/6.image/registerImageWithId.sh)
  - ##### [7.spec/register-spec.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/7.spec/register-spec.sh)
  - ##### [8.mcis/create-mcis.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/testclient/scripts/8.mcis/create-mcis.sh)

- #### [Tester/Date] @seokho-son, @jihoon-seo / Jun. 22. 2021.

- #### [Test Results] 

  | Provider(CloudOS) | vNet | SG | sshKey | image | spec | MCIS (VM) | Install monitoring agent | Get monitoring data |
  |:-------------:|:-------------:|:-------------|:-------------|:-------------|:-------------|:-------------|:-------------|:-------------|
  | AWS           | PASS          | PASS          | PASS          | PASS          | PASS          | PASS          |  |  |
  | GCP         | PASS          | PASS          | PASS          | PASS          | PASS          | PASS          |  |  |
  | Azure           | PASS          | PASS          | PASS          | PASS          | PASS          | PASS          |  |  |
  | Alibaba       | PASS          | PASS          | PASS          | PASS          | PASS          | PASS          |  |  |
  | CloudIt     | PASS          | PASS          | PASS          | PASS          | PASS          | PASS          | PASS |  |
