[Download Swag for Go] (Do only once)
(FYI: [Swag](https://github.com/swaggo/swag) converts Go annotations to Swagger Documentation 2.0.)

```
$ go get github.com/swaggo/swag/cmd/swag
```

---

[Add `~/go/bin` to your `$PATH`]

Add lines like these in your `.bashrc` or `.zshrc`:
```Shell
export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
```

---

[Convert Go annotations to Swagger Documentation 2.0]

In `cb-tumblebug/`, run the following commend:
- `make swag`

→ These files will be updated:
- `cb-tumblebug/src/docs/docs.go`
- `cb-tumblebug/src/docs/swagger.json`
- `cb-tumblebug/src/docs/swagger.yaml`

---

[Build CB-Tumblebug binary]

Run `make && make run` and test.

