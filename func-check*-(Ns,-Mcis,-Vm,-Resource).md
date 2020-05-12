### 1. checkNs

Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/checkNs/:nsId` (in [apiserver.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go))
2. `func RestCheckNs(c echo.Context) error` (in [namespace.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/common/namespace.go))
3. `func checkNs(Id string) (bool, error)` (in [namespace.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/common/namespace.go))

### 2. checkMcis

Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/checkMcis/:mcisId` (in [apiserver.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go))
2. `func RestCheckMcis(c echo.Context) error` (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))
3. `func checkMcis(nsId string, mcisId string) (bool, error)` (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))

### 3. checkVm
Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/mcis/:mcisId/checkVm/:vmId` (in [apiserver.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go))
2. `func RestCheckVm(c echo.Context) error` (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))
2. `func checkVm(nsId string, mcisId string, vmId string) (bool, error)` (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))

### 4. checkResource
Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/checkResource/:resourceType/:resourceId` (in [apiserver.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go))
2. `func RestCheckResource(c echo.Context) error` (in [mcir/common.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/common.go))
3. `func checkResource(nsId string, resourceType string, resourceId string) (bool, error)` (in [mcir/common.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/common.go))