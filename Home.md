# Welcome to the nodejs-stack wiki!
## Agenda
- .npmrc 代理配置

## .npmrc 代理配置
```
registry=http://registry.npm.taobao.org
unsafe-perm=true
proxy=http://hostname:port/
https_proxy=http://hostname:port/
# 用于处理 SQLITE3 无法下载时，可以指向特定的代理
SQLITE3_BINARY_SITE=http://npm.taobao.org/mirrors/sqlite3  
```