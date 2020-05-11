### 1. checkNs

Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/checkNs/:nsId`
2. func RestCheckNs (in [namespace.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/common/namespace.go)
3. func checkNs (in [namespace.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/common/namespace.go)

### 2. checkMcis

Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/checkMcis/:mcisId`
2. func RestCheckMcis (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))
3. func checkMcis (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))

### 3. checkVm
Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/mcis/:mcisId/checkVm/:vmId`
2. func RestCheckVm (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))
2. func checkVm (in [mcis/utility.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcis/utility.go))

### 4. checkResource
Call chain:
1. GET `http://tb_ip:tb_port/tumblebug/:nsId/checkResource/:resourceType/:resourceId`
2. func RestCheckResource (in [mcir/common.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/common.go))
3. func checkResource (in [mcir/common.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/common.go))