# Intro 
support packages for writing plugins. This doc is really just a copy N past of godoc output. No doubt this page will change a lot.

### `pkg/database`
```
package database
    import "./pkg/database/"


FUNCTIONS

func AddDatabaseSettingDecoder()
    AddDatabaseSettingDecoder adds a decoder for the database setting format
    in the config file.

func CloseAllDatabaseHandles()
    CloseAllDatabaseHandles closes all database handles. call at end of
    program to clean up.

func GetDatabaseHandle(dsn string) *sql.DB
    GetDatabaseHandle returns the database handle for the specified dsn Or
    nil if no database handle for the specified dsn exists.

func OpenDatabaseHandles(conList []ConnectionSettings)
    OpenDatabaseHandles works much like OpenNewDatabaseHandle() but takes an
    entire list of database connections to open

func OpenNewDatabaseHandle(driver string, dsn string) (*sql.DB, error)
    OpenNewDatabaseHandle opens and returns a new database handle
    constructed by the driver denoted by "driver" and targeting the DSN
    denoted by "dsn"

TYPES

type ConnectionSettings struct {
    Driver,
    DSN string
}
    ConnectionSettings represents the settings for a database connection
```

### `pkg/pluginUtil`
```
package pluginUtil
    import "./pkg/pluginUtil/"


FUNCTIONS

func ProcessTemplateHTML(templateFileBuffer *[]byte, out io.Writer, tStruct interface{}) error
    ProcessTemplateHTML takes the template described by templateFileBuffer
    and uses the html/template package to parse and execute the template,
    pushing output on the, out io.Writer. The big difference between this
    and ProcessTemplateText, is that this function performs HTML escaping of
    text.

func ProcessTemplateText(templateFileBuffer *[]byte, out io.Writer, tStruct interface{}) error
    ProcessTemplateText takes the template described by templateFileBuffer
    and uses the text/template package to parse and execute the template,
    pushing output on the, out io.Writer.

func ReadFileLine(file *os.File) (string, error)
    ReadFileLine reads one line from the given file and returns it, not
    including the "\n" character

func ReadFileToBuff(fsPath string) *[]byte
    ReadFileToBuff reads the enter file found at fsPath in to a []byte
    buffer and returns it. If any thing goes wrong nil is returned.

    Note. This function uses the global cache provided by the,
    "github.com/CanadianCommander/MicroWeb/pkg/cache" package.
```

### `pkg/mwsettings`
```
package mwsettings
    import "./pkg/mwSettings/"


FUNCTIONS

func AddSetting(path string, val interface{})
    AddSetting adds a new setting to the settings map.

func AddSettingDecoder(dec SettingDecoder)
    AddSettingDecoder adds new setting decoder to the decoder list These
    decoders will be used to interpret the JSON configuration file when
    ParseSettings() is called

func AddSettingListener(callback func()) int64
    AddSettingListener adds a callback function to be called on setting
    change. An integer value is returned this is the key / handle you will
    use to latter delete the listener

func ClearSettings()
    ClearSettings clears all settings. call this before re-parsing

func GetSetting(path string) interface{}
    GetSetting return the requested setting or nil + error if key is not
    found.

func HasSetting(path string) bool
    HasSetting checks for the existence of the setting denoted by path

func LoadSettingsFromFile(path string) error
    LoadSettingsFromFile loads a new setting structure form a JSON
    configuration file. After calling this said structure must be
    interpreted by calling ParseSettings().

func ParseSettings() error
    ParseSettings parse the setting structure loaded with
    LoadSettingsFromFile() by using the decoders specified with
    AddSettingDecoder().

func RemoveAllSettingDecoders()
    RemoveAllSettingDecoders removes all setting decoders

func RemoveSettingDecoder(dec SettingDecoder)
    RemoveSettingDecoder remove a setting decoder from the list of setting
    decoders by pointer

func RemoveSettingListener(callbackKey int64)
    RemoveSettingListener removes a callback by provided key / handle.

func WaitForReload(reloadFifoFile string) chan bool
    WaitForReload waits for the reload command on the configured fifo file.
    most often this would be invoked with "systemctl reload microweb"
    return: a channel close this channel to stop waiting for reload

func WatchConfigurationFile(configFilePath string) chan bool
    WatchConfigurationFile starts watching the configuration file for
    changes. if it does change, realod the settings. returns a done channel,
    close this channel to stop watching the configuration file

TYPES

type BasicSettingDecoder struct {
    // contains filtered or unexported fields
}
    BasicSettingDecoder is a dumb decoder that simpily decodes things by
    returning them. It will only decode if path matches.

func (dec *BasicSettingDecoder) CanDecodeSetting(path string) bool
    CanDecodeSetting returns true if the objects internal path param matches
    path

func (dec *BasicSettingDecoder) DecodeSetting(s interface{}) (string, interface{})
    DecodeSetting decodes a setting by simpily returning it. return:

	setting name as dictated by path name,
	the interface that was passed in.

type FunctionalSettingDecoder struct {
    // contains filtered or unexported fields
}
    FunctionalSettingDecoder a setting decoder that takes user provided
    functions for both decode and canDecode operations.

func (dec *FunctionalSettingDecoder) CanDecodeSetting(path string) bool
    CanDecodeSetting decide if this object can handle this setting path
    based on user provided function

func (dec *FunctionalSettingDecoder) DecodeSetting(s interface{}) (string, interface{})
    DecodeSetting decode the setting item based on user provided function

type SettingDecoder interface {
    DecodeSetting(s interface{}) (string, interface{})
    CanDecodeSetting(path string) bool
}
    SettingDecoder is the interface to which all setting decoders comply. A
    setting decoder is a struct with methods for decoding JSON setting
    information.

func NewBasicDecoder(path string) SettingDecoder
    NewBasicDecoder returns a decoder that performs dumb decoding on any
    setting matching path. An example path would be: "general/TCPProtocol".

func NewFunctionalSettingDecoder(decodeFunc func(s interface{}) (string, interface{}),
    canDecodeFunc func(path string) bool) SettingDecoder
    NewFunctionalSettingDecoder constructs a new functional decoder with the
    provided user decode and canDecode functions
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
