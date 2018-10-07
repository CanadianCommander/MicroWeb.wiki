# Intro 
Plugins can be written for microweb to perform custom resource serving or to implement custom web APIs. When writing a plugin it is important to note Go's behaviour when it comes to plugins that use packages that the loading binary is using. In this case Go will merge the packages. This means that globals will not be duplicated as they would in C. Rather they take on the values set in the importing binary and are shared between the plugin and the loading binary. 

Due to the aforementioned package merging the packages under `<project root>/pkg` directory should be used to get maximum benefit. for example the `pluginUtil` packages `ReadFileToBuffer` takes advantage of the `cache` package which provides caching for the core web server and all plugins. So if the file your trying to read has already been opened by another plugin or the web server you will get the cached version instead. Another key benefit is the `logger` package. You can use this package to produce log messages from your plugin and these messages will show up in the web servers logs. See those shared globals sure come in handy! 

# Writing Plugin 
To write a plugin there are two things you must do. One, configure its binding path in the [webserver plugin configuration](https://github.com/CanadianCommander/MicroWeb/wiki/Configuration). Two, write one or both of the optional functions.

### Functions
`
func HandleRequest(req *http.Request, res http.ResponseWriter, fsPath string) bool {...}
`

this function is called to handle a http request that maps to a real file. This function is provided with:
- `*http.Request` the http request object see: [go http package](https://golang.org/pkg/net/http/)
- `http.ResponseWriter` the http response writer object see: [go http package](https://golang.org/pkg/net/http/)
- `string` the resolved file system path to the requested resource.

**return** true on success and false on failure. 

---
`
func HandleVirtualRequest(req *http.Request, res http.ResponseWriter) bool {...}
`

This function is called to handle virtual requests. That is to say, a request that does not map to a file. For example an API function. 
- `*http.Request` the http request object see: [go http package](https://golang.org/pkg/net/http/)
- `http.ResponseWriter` the http response writer object see: [go http package](https://golang.org/pkg/net/http/)

---

### Example 
```
package main

import (
  "fmt"
  "net/http"
)

func HandleRequest(req *http.Request, res http.ResponseWriter, fsPath string) bool {
  return true
}

func HandleVirtualRequest(req *http.Request, res http.ResponseWriter) bool {
  return true
}
```

**build with** `go build --buildmode=plugin <plugin dir path>`
