the microweb configuration file lets you configure the behaviour of the web server. If you installed microweb with the install.sh script the configuration file is located at `/etc/microweb/microweb.cfg.json`. A good example / reference configuration file is `<project root>/testEnvironment/test.cfg.json`

## Configuration file sections 
- **general:** basic web server settings 
- **tls:** TLS related settings 
- **tune:** performance tuning settings 
- **plugin:** plugin settings and plugin mappings 
- **database:** database connection settings (these connections are used by plugins)

### General 
- `TCPProtocol: [tcp4 | tcp6]` select ipv4 or ipv6 networking
- `TCPPort: <port>` the port on which to server http/https 
- `staticDirectory: <path>` the web root directory
- `logFile: <log file path>` the file to which logs should be output (note logs also available through `journalctl -u microweb` if you are using systemd to run the server)
- `logVerbosity: [debug | verbose | info | warn | error]` log verbosity 
- `autoReloadSettings: [false | true]` Whether or not to automatically reload settings when the configuration file is modified. 

### TLS 
- `enableTLS: [true | false]` enable / disable TLS. **If enabled the bellow two options must also be set**
- `certFile: <path to certificate>` the path to your servers .crt file 
- `keyFile: <path to secret key>` the path to your servers secret .key file 

### Tune 
- `httpReadTimeout: <go time value Ex: 100ms>` the amount of time before the server gives up on parsing and http request
- `httpResponseTimeout: <go time value>` the amount of time before aborting response creation.
- `cacheTTL: <go time value>` when a cache item has not been accessed for more than this period of time it is removed from the cache 

### Plugin 
- `plugins: <json list of objects with the following attributes>`
  - `binding: <request path>` any request that matches this path will trigger the plugin. note the request need not be a full match. Ex: a binding of `/api/` will trigger for any request path starting with `/api/`  like `/api/foobar`. Additionally when matching, if more than one plugin match the plugin with the longest match will be selected. Ex: two plugins one bound to `/api/` and another bound to `/api/foo/` if a request comes in for `/api/foo/bar.txt` the second plugin will be invoked.
  - `plugin: <path to plugin .so>` path to plugin binary 

### Database 
- `connections: <list of connections objects with the following attributes>`
  - `driver: <driver name>` the driver that should be used to connect to the database 
  - `dsn: <data source name>` driver specific data source name 

### Example, test.cfg.json 
```
{
  "general": {
    "TCPProtocol":      "tcp4",
    "TCPPort":          ":8080",
    "staticDirectory":  "/tmp/testEnvironment/web/",
    "logFile":          "/tmp/microWeb.log",
    "logVerbosity":     "verbose",
    "autoReloadSettings": false
  },

  "tls": {
    "enableTLS": false,
    "certFile": "",
    "keyFile":  ""
  },

  "tune": {
    "httpReadTimout":       "100ms",
    "httpResponseTimeout":  "100ms",
    "cacheTTL":             "60s"
  },

  "plugin": {
    "plugins":
      [
        {
          "binding": "/api/",
          "plugin":"/tmp/testEnvironment/plugins/testAPIPlugin/testAPIPlugin.so"
        }
      ]
  },

  "database": {
    "connections": [
      {
        "driver": "sqlite3",
        "dsn":    "/tmp/test.db"
      }
    ]
  }
}

```
