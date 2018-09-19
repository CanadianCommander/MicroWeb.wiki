# Intro 
support packages for writing plugins. This doc is really just a copy N past of godoc output. No doubt this page will change a lot.

### `pkg/pluginUtil`
**Note,** some database connections may be pre-created based on settings in the [configuration file](https://github.com/CanadianCommander/MicroWeb/wiki/Configuration)
```
FUNCTIONS

func CloseAllDatabaseHandles()
    CloseAllDatabaseHandles closes all database handles. call at end of
    program to clean up.

func GetDatabaseHandle(dsn string) *sql.DB
    GetDatabaseHandle returns the database handle for the specified dsn Or
    nil if no database handle for the specified dsn exists.

func OpenNewDatabaseHandle(driver string, dsn string) (*sql.DB, error)
    OpenNewDatabaseHandle opens and returns a new database handle
    constructed by the driver denoted by "driver" and targeting the DSN
    denoted by "dsn"

func ProcessTemplate(templateFileBuffer *[]byte, out io.Writer, tStruct interface{}) error
    ProcessTemplate takes the template described by templateFileBuffer and
    uses the html/template package to parse and execute the template,
    pushing output on the, out io.Writer.

func ReadFileToBuff(fsPath string) *[]byte
    ReadFileToBuff reads the enter file found at fsPath in to a []byte
    buffer and returns it. If any thing goes wrong nil is returned.

    Note. This function uses the global cache provided by the,
    "github.com/CanadianCommander/MicroWeb/pkg/cache" package.

```

### `pkg/logger` 

```
CONSTANTS

const (
    VDebug = iota
    VVerbose
    VInfo
    VWarn
    VError
)
    logging verbosity level enum

FUNCTIONS

func GetDebugLogger() *log.Logger
    GetDebugLogger returns the log.Logger object used to output debug
    messages

func GetErrorLogger() *log.Logger
    GetErrorLogger returns the log.Logger object used to output error
    messages

func GetInfoLogger() *log.Logger
    GetInfoLogger returns the log.Logger object used to output info messages

func GetVerboseLogger() *log.Logger
    GetVerboseLogger returns the log.Logger object used to output verbose
    messages

func GetWarningLogger() *log.Logger
    GetWarningLogger returns the log.Logger object used to output warning
    messages

func LogDebug(format string, a ...interface{})
    LogDebug outputs the given message to the debug log. It's arguments are
    the same as fmt.Printf()

func LogError(format string, a ...interface{})
    LogError outputs the given message to the error log. It's arguments are
    the same as fmt.Printf()

func LogInfo(format string, a ...interface{})
    LogInfo outputs the given message to the info log. It's arguments are
    the same as fmt.Printf()

func LogToFile(verbosity int, logFilePath string)
    LogToFile configures the loggers to output to the given log file. If the
    file exists, output is appended.

func LogToStd(verbosity int)
    LogToStd configures the loggers to direct log output to stdout

func LogToStdAndFile(verbosity int, logFilePath string)
    LogToStdAndFile configures the loggers to output both to stdout and the
    given log file.

func LogVerbose(format string, a ...interface{})
    LogVerbose outputs the given message to the verbose log. It's arguments
    are the same as fmt.Printf()

func LogWarning(format string, a ...interface{})
    LogWarning outputs the given message to the warning log. It's arguments
    are the same as fmt.Printf()

func VerbosityStringToEnum(verbosity string) int
    VerbosityStringToEnum converts a verbosity string in to its enumerator
    equivalent
```

### `pkg/cache`
**Note,** when writing a plugin there is no need to call `StartCache` as the webserver has already done this for you. (remember the cache is shared between the web server and all plugins)
```
package cache

    Package cache is a simple global cache implementation call StartCache()
    to start the cache thread. then use

	AddToCache, FlushCache, RemoveFromCache and FetchFromCache as necessary

CONSTANTS

const (
    CacheTypeResource = "static:"
    CacheTypePlugin   = "Plugin:"
    CacheTypeDatabase = "Database:"
)
    cache object "types"

const MaxTTL = time.Duration(^(uint64(1) << 63))
    MaxTTL is the max possible TTL value (aprox 290 years)

FUNCTIONS

func AddToCache(cacheType string, name string, object interface{})
    AddToCache caches a object under the given cacheType + name combination.

func AddToCacheTTLOverride(cacheType string, name string, ttl time.Duration, object interface{})
    AddToCacheTTLOverride is like AddToCache but allows overriding of global
    ttl value.

func FetchAllOfType(cacheType string) []interface{}
    FetchAllOfType returns every object in the cache of the given type

func FetchFromCache(cacheType string, name string) interface{}
    FetchFromCache attempts to fetch the object denoted by cacheType + name
    from the cache. If such an object does not exist in the cache nil is
    returned.

func FlushCache()
    FlushCache removes all objects from the cache

func FlushCacheByType(cacheType string)
    FlushCacheByType removes all objects in the cache that have the given
    type

func RemoveFromCache(cacheType string, name string)
    RemoveFromCache removes the object denoted by cacheType + name from the
    cache.

func StartCache()
    StartCache starts cache management thread. CALL THIS FIRST

func UpdateCacheTTL(newTTL time.Duration)
    UpdateCacheTTL set a new ttl for cache objects (objects already in cache
    uneffected)

```
