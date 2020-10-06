https://github.com/cloud-barista/cb-tumblebug/blob/master/src/core/mcis/control.go

| REST / gRPC function | Wrapper function | Core function |
|---|---|---|
|   | CoreDelAllMcis  | ListMcisId, DelMcis  |
|   | CoreGetAllBenchmark  | BenchmarkAction  |
|   | CoreGetAllMcis  | ListMcisId, (GetMcisStatus), ListVmId, (GetVmStatus)  |
|   | CoreGetBenchmark  | BenchmarkAction  |
|   | CoreGetMcisAction  | ControlMcisAsync  |
|   | CoreGetMcisInfo  | GetMcisStatus, ListVmId, GetVmStatus  |
|   | CoreGetMcisStatus  | ListVmId, GetMcisStatus  |
|   | CoreGetMcisVmAction  | ControlVm  |
|   | CoreGetMcisVmInfo  | GetVmStatus  |
|   | CoreGetMcisVmStatus  | GetVmStatus  |
|   | CorePostCmdMcis  | ListVmId, GetVmIp, GetVmSshKey, VerifySshUserName, RunSSHAsync  |
|   | CorePostCmdMcisVm  | GetVmIp, GetVmSshKey, VerifySshUserName, RunSSH  |
|   | CorePostMcis  | CreateMcis, ListVmId  |
|   | CorePostMcisRecommand  | GetRecommendList  |
|   | CorePostMcisVm  | AddVmToMcis, GetVmStatus  |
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
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |