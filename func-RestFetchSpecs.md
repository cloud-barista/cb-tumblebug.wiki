---

Code file: https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/spec.go

---

Call chain:
1. POST `http://tb_ip:tb_port/tumblebug/ns/:nsId/resources/fetchSpecs`
    1. in [apiserver.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/apiserver/apiserver.go)
2. `func RestFetchSpecs(c echo.Context) error`
    1. in [spec.go](https://github.com/cloud-barista/cb-tumblebug/blob/master/src/mcir/spec.go)

---

Usage:
Please refer to [fetch-specs.sh](https://github.com/cloud-barista/cb-tumblebug/blob/master/test/2020-04-29/5.spec/fetch-specs.sh)
```Shell
curl -sX POST http://localhost:1323/tumblebug/ns/$NS_ID/resources/fetchSpecs
```