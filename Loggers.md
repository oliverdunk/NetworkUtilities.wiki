# **How to use Loggers**
First of all you need to setup the loggers.

In your main class put this at the top `public static NULogger logger;`

And then in your onEnable() you can put `logger = new NULogger(true);` to initialize the Logger.

And there you are you can now start to use your logger you simply just do `Main.logger.log("NameOfLogEvent", "MessageToLog");`