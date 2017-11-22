## <a name="l119"></a> :red_circle: *Type* Logging.Logger

Provides methods for logging into console and text file with additional informations


***
### <a name="l120"></a> :small_orange_diamond: *Property* Logging.Logger.LogFile

Path to a log file


***
### <a name="l121"></a> :small_blue_diamond: *Method* Logging.Logger.Error(System.Exception,System.String,System.String,System.Int32)

Writes Error into console and file [LogFile](#l120)
 with additional information about caller method, class and line



Param | Description
--- | ---
ex |
callerName |
callerFilePath |
callerLine |

***
### <a name="l122"></a> :small_blue_diamond: *Method* Logging.Logger.Info(System.String,System.String,System.String,System.Int32)

Writes Info into console and file [LogFile](#l120)
 with additional information about caller method, class and line



Param | Description
--- | ---
text |
callerName |
callerFilePath |
callerLine |

***
### <a name="l123"></a> :small_blue_diamond: *Method* Logging.Logger.Info(System.String,System.ConsoleColor,System.String,System.String,System.Int32)

Writes Info into console and file [LogFile](#l120)



Param | Description
--- | ---
text |
color |
callerName |
callerFilePath |
callerLine |

***
### <a name="l124"></a> :small_blue_diamond: *Method* Logging.Logger.Info(System.Object,System.String,System.String,System.Int32)

Writes Info into console and file [LogFile](#l120)
 with additional information about caller method, class and line



Param | Description
--- | ---
text |
callerName |
callerFilePath |
callerLine |

***
### <a name="l125"></a> :small_blue_diamond: *Method* Logging.Logger.Warning(System.String,System.String,System.String,System.Int32)

Writes Warning into console and file [LogFile](#l120)
 with additional information about caller method, class and line



Param | Description
--- | ---
text |
callerName |
callerFilePath |
callerLine |

***
## <a name="l126"></a> :red_circle: *Type* Logging.ThreadSafeLogger

Thread safe logger


***
### <a name="l127"></a> :small_orange_diamond: *Property* Logging.ThreadSafeLogger.LogFilePath

Gets logger file path


***
### <a name="l128"></a> :small_orange_diamond: *Property* Logging.ThreadSafeLogger.Instance

Returns instance of logger


***
### <a name="l129"></a> :small_blue_diamond: *Method* Logging.ThreadSafeLogger.SetLogFile(System.String)

Sets log file location
Note: Default location is application base directory



Param | Description
--- | ---
pathToFile |

***
### <a name="l130"></a> :small_blue_diamond: *Method* Logging.ThreadSafeLogger.AddMessage(System.String)

Adds message to queue



Param | Description
--- | ---
message |

***
### <a name="l131"></a> :small_blue_diamond: *Method* Logging.ThreadSafeLogger.DispatchMesages

Log all messages in queue


***
### <a name="l132"></a> :small_blue_diamond: *Method* Logging.ThreadSafeLogger.Dispose

Disposes queue


***

