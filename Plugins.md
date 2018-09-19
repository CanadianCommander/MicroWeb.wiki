# Intro 
Plugins can be written for microweb to perform custom resource serving or to implement custom web APIs. When writing a plugin it is important to note Go's behaviour when it comes to plugins that use packages that the loading binary is using. In this case Go will merge the packages. This means that globals will not be duplicated as they would in C. Rather they take on the values set in the importing binary and are shared between the plugin and the loading binary. 

Due to the aforementioned package merging the packages under `<project root>/pkg` directory should be used to get maximum benefit. for example the `pluginUtil` packages `ReadFileToBuffer` takes advantage of the `cache` package which provides caching for the core web server and all plugins. So if the file your trying to read has already been opened by another plugin or the web server you will get the cached version instead. Another key benefit is the `logger` package. You can use this package to produce log messages from your plugin and these messages will show up in the web servers logs. See those shared globals sure come in handy! 

# Writing Plugin 
a plugin is simple and requires only one function (for now I think I might remove that requirement)

### Required function 
`
func HandleRequest(req *http.Request, res http.ResponseWriter, fileContent *[]byte) bool {...}
`

this function is called to handle a http request that maps to a real file. This function is provided with:
- `*http.Request` the http request object see: [go http package](https://golang.org/pkg/net/http/)
- `http.ResponseWriter` the http response writer object see: [go http package](https://golang.org/pkg/net/http/)
- `*[]byte` the binary content of the file to which the request maps 

**return** true on success and false on failure 

### Optional function 
`
func HandleVirtualRequest(req *http.Request, res http.ResponseWriter) bool {...}
`

This function is called to handle virtual requests. That is to say, a request that does not map to a file. For example an API function. This function has the same arguments as `HandleRequest` save the byte buffer containing the file contents for obvious reasons.


### Example 
```
package main

import (
  "fmt"
  "net/http"
)

func HandleRequest(req *http.Request, res http.ResponseWriter, fileContent *[]byte) bool {
  return true
}

func HandleVirtualRequest(req *http.Request, res http.ResponseWriter) bool {
  return true
}
```

**build with** `go build --buildmode=plugin <plugin dir path>`
