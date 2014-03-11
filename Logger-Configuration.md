* Currently used logger: slf4j-simple (default logger level: INFO)
* In oder to activate DEBUG-logger level: In VM Parameters add:  -Dorg.slf4j.simpleLogger.defaultLogLevel=DEBUG


***
Message Priorities/Levels
It is important to ensure that log message are appropriate in content and severity. The following guidelines are suggested:

_FATAL_ - Severe errors that cause premature termination. Expect these to be immediately visible on a status console. 

_ERROR_ - Other runtime errors or unexpected conditions. Expect these to be immediately visible on a status console. 

_WARN_ - Use of deprecated APIs, poor use of API, 'almost' errors, other runtime situations that are undesirable or unexpected, but not necessarily "wrong". Expect these to be immediately visible on a status console. 

_INFO_ - Interesting runtime events (startup/shutdown). Expect these to be immediately visible on a console, so be conservative and keep to a minimum. 

_DEBUG_ - detailed information on the flow through the system. Expect these to be written to logs only.

_TRACE_ - more detailed information. Expect these to be written to logs only.