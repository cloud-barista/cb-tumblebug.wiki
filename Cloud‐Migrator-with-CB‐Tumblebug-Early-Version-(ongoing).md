# Cloud‐Migrator with CB‐Tumblebug Early Version

### [Name/Development Approach]
- #### Official Name: Sub-framework for Target Cloud Infrastructure Deployment and Control
- #### Codename: CB-Tumblebug
- #### Development Approach: CB-Tumblebug enhancement and support for Migration feature expansion
- #### Development Repository: CB-Tumblebug (https://github.com/cloud-barista/cb-tumblebug) and CB-Beetle (https://github.com/cloud-barista/cm-beetle)

<br>

### [Cloud-Migrator Platform Overview]
- #### Cloud-Barista provides common functions necessary for multi-cloud services as a multi-cloud common platform
- #### Cloud-Migrator is being developed as a specialized platform for cloud migration, a use case of Cloud-Barista
- #### Cloud-Migrator supports migrating service environments (source environments) from on-premises or clouds to public cloud environments (target environments)
- #### Migration Targets
  - #### [Source Environment Targets]
    - #### (1) Computing Infrastructure: Physical infrastructure, VM infrastructure, Container infrastructure
    - #### (2) SW: Legacy SW, Container SW
    - #### (3) Data: File data, DB data
  - #### [Target Environment Targets]
    - #### (1) Computing Infrastructure: VM infrastructure, Container infrastructure, Managed middleware
    - #### (2) SW: Legacy SW, Container SW
    - #### (3) Data: File data, DB data

<br>

### [Relationship among Cloud-Migrator, Cloud-Barista & CB-Tumblebug]
- #### Cloud-Migrator is being developed by extending and utilizing the common features of Cloud-Barista
- #### The 'Target Computing Environment Configuration Deployment and Management Framework' consists of the following main sub-frameworks
  - #### (1) 'Target Computing Infrastructure Deployment and Control Sub-framework'
  - #### (2) 'Target Cloud Infrastructure Connection and Control Sub-framework'
- #### (1) 'Target Computing Infrastructure Deployment and Control Sub-framework': CB-Tumblebug is expected to be developed with feature extension and utilization

<br>

![image](https://github.com/cloud-barista/cb-tumblebug/assets/5966944/48117865-ac19-477b-8fea-72f0bf6b859c)


# Support for the Cloud-Migrator Platform through the CB-Tumblebug Framework

### [Overview]
- #### Provides a unified deployment of multi-cloud resources and services to establish an appropriate target computing environment.
- #### Supports accessibility to deployed target computing environment.
- #### Supports controls to deployed target computing environment. (suspend, resume, terminate, and so on. for migration progress)

<br>

### [Features]
- #### Provides various user interfaces
  - #### REST API, CLI, Web
- #### Offers integrated registration and management of multi-cloud connection information
  - #### Information on cloud drivers, credential information, etc.

<br>

<p align="center">
<img width=400 src="https://github.com/cloud-barista/cb-tumblebug/assets/46367962/ad57cdea-73c9-4153-b9ac-7382bed0ffe2">
<br>
<b> < Overview of Information and Infrastructure Provided by CB-Tumblebug Framework > </b>
</p>


- #### Provides multi-cloud catalog information
  - #### Catalog information of resources and services provided by the framework
  - #### VPC, VM, MariaDB, and other available service information
- #### Offers multi-cloud meta information
  - #### Information required for resource and service requests
  - #### Public image information, VM Spec information, price information, etc.
- #### Provides multi-cloud operational support information
  - #### Information required for resource and service operation
  - #### Cost information, monitoring information, event information, etc.
- #### Deployment and control of multi-cloud virtual machine infrastructure
- #### Deployment and control of multi-cloud container infrastructure (Kubernetes)
- #### Deployment and control of multi-cloud managed middleware
- #### Provides a Mock driver for quick development and convenient testing environment

<br>

### [Candidate Clouds]

- List
  | CSP
  -- | --
  1 | AWS
  2 | GCP
  3 | Alibaba
  4 | Tencent
  5 | Azure
  6 | VMWare or Kakao
  7 | OpenStack
  8 | NCP Classic, NCP VPC
  9 | NHN
  10 | KT Classic, KT VPC
  11 | IBM-VPC (to be determined later)

<br>

### [Candidate Resources/Services]

- List

  Category | Resources and Services
  -- | --
  Catalog Information | CB-Tumblebug Service Catalog
  Meta Information | Public Image, VM Spec, Price, etc.
  Operational Support Information | Monitoring, Event/Alarm, Cost, etc.
  Network | VPC/Subnet, Security Group, Public IP, Gateway, VPN, NLB, ALB, etc.
  VM Infrastructure | VM, Keypair, Disk, Snapshot, etc.
  Container Infrastructure | Kubernetes
  Managed Middleware | FS, DBMS, MQ, etc.
  
  &nbsp;&nbsp;※ Notice: The classification of resources and services can be redefined

<br>

---

## Early Release Information
