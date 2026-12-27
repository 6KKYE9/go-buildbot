# go-buildbot

改完代码要跑一堆构建检查，盯着终端一条条敲命令太累。

## 用法

```
go-buildbot -run "{\"repo_url\":\"test\",\"command\":\"go build ./...\"}"
go-buildbot -list
go-buildbot -watch 60 -f config.json
```
