### Note
- Below contents are partially outdated; `LowerizeAndCheck*` functions are separated into two functions - `ToLower` and `Check*`.
- 2021-04-19: Below contents are partially outdated by PR [#468 (Cleanup duplicated codes in control.go)](https://github.com/cloud-barista/cb-tumblebug/pull/468). 

---

https://github.com/cloud-barista/cb-tumblebug/blob/master/src/core/mcis/control.go

| REST / gRPC function | Wrapper function | Core function |
|---|---|---|
| (Exist)  | CoreDelAllMcis  | ListMcisId, DelMcis  |
| (Exist)  | CoreGetAllBenchmark  | BenchmarkAction (→ CallMilkyway)  |
| (Exist)  | CoreGetAllMcis  | ListMcisId, (GetMcisStatus), ListVmId, (GetVmStatus)  |
| (Exist)  | CoreGetBenchmark  | BenchmarkAction  |
| (Exist)  | CoreGetMcisAction  | ControlMcisAsync (→ CheckAllowedTransition, ControlVmAsync)  |
| RestGetMcis <br> GetMcisInfo  | CoreGetMcisInfo  | GetMcisStatus, ListVmId, GetVmStatus  |
| (Exist)  | CoreGetMcisStatus  | ListVmId, GetMcisStatus  |
| (Exist)  | CoreGetMcisVmAction  | ControlVm  |
| RestGetMcisVm <br> GetMcisVMInfo  | CoreGetMcisVmInfo  | GetVmStatus  |
| (Exist)  | CoreGetMcisVmStatus  | GetVmStatus  |
| (Exist)  | CorePostCmdMcis  | ListVmId, GetVmIp, GetVmSshKey, VerifySshUserName, RunSSHAsync  |
| (Exist)  | CorePostCmdMcisVm  | GetVmIp, GetVmSshKey, VerifySshUserName, RunSSH  |
| (Exist)  | CorePostMcis  | CreateMcis (→ AddVmToMcis → CreateVm), ListVmId  |
| (Exist)  | CorePostMcisRecommand  | GetRecommendList  |
| (Exist)  | CorePostMcisVm  | AddVmToMcis (→ CreateVm), GetVmStatus  |
| ■■■  | ■■■  | ■■■  |
| (Exist)  | CorePostMcisVm  | AddVmToMcis (→ CreateVm), GetVmStatus  |
| (Exist)  | CoreGetBenchmark  | BenchmarkAction  |
| -  | -  | (BenchmarkAction →) CallMilkyway  |
| -  | -  | (ControlMcisAsync →) CheckAllowedTransition  |
| -  | -  | (DelMcis →) ControlMcis  |
| (Exist)  | CoreGetMcisAction  | ControlMcisAsync  |
| (Exist)  | CoreGetMcisVmAction  | ControlVm  |
| -  | -  | (ControlMcisAsync →) ControlVmAsync  |
| (Exist)  | CorePostMcis  | CreateMcis (→ AddVmToMcis → CreateVm), ListVmId  |
| (Exist)  | CorePostMcisVm  | (AddVmToMcis →) CreateVm  |
| RestDelMcis <br> DeleteMcis  | -  | DelMcis (→ ControlMcis → ControlVm)  |
| RestDelMcisVm <br> DeleteMcisVM  | -  | DelMcisVm  |
| -  | -  | (CreateVm →) GetCloudLocation  |
| -  | -  | GetMcisStatus  |
| -  | -  | (ControlVmAsync → UpdateVmPublicIp →) GetVmCurrentPublicIp  |
| -  | -  | GetVmIp  |
| -  | -  | GetVmSpecId  |
| -  | -  | GetVmSshKey  |
| -  | -  | GetVmStatus  |
| RestPostInstallAgentToMcis <br> InstallAgentToMcis  | -  | InstallAgentToMcis  |
| -  | -  | (CoreGetAllMcis, CoreDelAllMcis →) ListMcisId  |
| -  | -  | ListVmId  |
| -  | -  | (CreateMcis, CheckAllowedTransition, ControlMcisAsync, GetMcisStatus →) UpdateMcisInfo  |
| -  | -  | UpdateVmInfo  |
| -  | -  | (ControlVmAsync, GetVmStatus →) UpdateVmPublicIp  |
| main.go <br> Ticker for MCIS status validation  | -  | ValidateStatus  |
| -  | -  | (InstallAgentToMcis, CorePostCmdMcisVm, CorePostCmdMcis →) VerifySshUserName  |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

---

https://github.com/cloud-barista/cb-tumblebug/blob/master/src/core/mcis/monitor.go

| REST / gRPC function | Wrapper function | Core function |
|---|---|---|
| -  | -  | (GetMonitoringData →) CallGetMonitoringAsync  |
| -  | -  | (InstallMonitorAgentToMcis →) CallMonitoringAsync  |
| RestGetMonitorData <br> GetMonitorData  | -  | GetMonitoringData  |
| RestPostInstallMonitorAgentToMcis <br> InstallMonitorAgentToMcis  | -  | InstallMonitorAgentToMcis  |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

---

https://github.com/cloud-barista/cb-tumblebug/blob/master/src/core/mcis/sshrun.go

| REST / gRPC function | Wrapper function | Core function |
|---|---|---|
| -  | -  | Close  |
| -  | -  | (SSHRun, SSHCopy →) Connect  |
| -  | -  | (SSHRunByKeyPath, SSHCopyByKeyPath →) ConnectKeyPath  |
| -  | -  | (SSHCopy, SSHCopyByKeyPath →) Copy  |
| -  | -  | (Connect →) getClientConfig  |
| -  | -  | (SSHRun, SSHRunByKeyPath →) RunCommand  |
| -  | -  | SSHCopy  |
| -  | -  | SSHCopyByKeyPath  |
| -  | -  | (utility.go RunSSH, RunSSHAsync →) SSHRun  |
| -  | -  | SSHRunByKeyPath  |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |

---

https://github.com/cloud-barista/cb-tumblebug/blob/master/src/core/mcis/utility.go

| REST / gRPC function | Wrapper function | Core function |
|---|---|---|
| RestCheckMcis <br> CheckMcis  | -  | LowerizeAndCheckMcis  |
| RestCheckVm <br> CheckVm  | -  | LowerizeAndCheckVm  |
| -  | -  | (VerifySshUserName, CorePostCmdMcisVm →) RunSSH  |
| -  | -  | (InstallAgentToMcis, CorePostCmdMcis →) RunSSHAsync  |
|   |   |   |