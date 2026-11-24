# Logging system

We implemented a robust logging system which records and stores host and guest actions. We were able to log guest app loading, module loading, hook registration, hook execution, dynamic code loading, service component usage and some sensitive framework interactions.

## Code structure

### Log client  
The logging framework is structured using a logging server and logging clients, wherein the guest apps send messages to the server service using IPC. The clients send structured (parcelable) [LogMessage](https://github.com/virtuandroid/VirtualXposed/blob/master/shared-helper/src/main/java/com/virtualxposed/log/client/LogMessage.kt) instances to the server, using a binder. These log messages are a list of pre-defined log events and parameters corresponding to each log event. For example, when a guest app uses a permission the corresponding event is [UsePermission](https://github.com/virtuandroid/VirtualXposed/blob/d4f1c80f2c2edb30069a4aed9884b3e996ed56f1/shared-helper/src/main/java/com/virtualxposed/log/client/LogMessage.kt#L350-L352), which has a parameter to specify which permission was used.

The client (running within the guest app) only consists of an AIDL [wrapper](https://github.com/virtuandroid/VirtualXposed/blob/master/shared-helper/src/main/java/com/virtualxposed/log/client/VLoggingClient.kt). There is no special logging logic on the client-side.

### Log server   
The log server consists of a [VLoggingManagerService](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/log/VLoggingManagerService.kt) and instances of [LogMessageHolder](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/remote/logging/LogMessageHolder.kt). The server receives LogMessage objects over IPC (via AIDL) from the guest apps. It wraps these log events within holders, which generates additional generic log information about each log event, such as timestamps and the package name of the IPC sender. This extra information is appended to every log event. A new log file within the app cache is [created](https://github.com/virtuandroid/VirtualXposed/blob/master/virtual-core/src/main/java/com/lody/virtual/server/log/VLoggingManagerService.kt#L31-L61) on every host app launch. This log collects and saves log events from all processes, it also prints them to the Logcat.

This server-client design was chosen for two reasons: security and the ability to create one exhaustive log (as opposed to app-specific logs). Guest app instances are inherently untrusted (since they run arbitrary guest code), while the host app process is trusted. Therefore, to prevent log spoofing by malicious guest apps, the host generates as much logging information as possible. Additionally, the threat of cross-app interference and dangerous compositions requires a shared log, wherein it is possible to correlate events between guest apps. 

## Analysis model

### Detected events

The analysis model focuses on only identifying and logging important system and app events. Whereas it would be possible to log every specific Android API call, it would be difficult to analyze and understand. Instead, we provide high-level logs to detect anomalous or dangerous app behavior or framework interactions. 

The logging is configured to detect events on as low a level as possible, this ensures that events are captured, even if they originate from Java code or native code. For instance, AppKill hooks the kill syscall, which captures both Java’s Process.killProcess() and the C kill() function. 

The full list of events can be found in the [LogType](https://github.com/virtuandroid/VirtualXposed/blob/master/shared-helper/src/main/java/com/virtualxposed/log/client/LogType.kt) enum class, these include:

| Log type | Description |
| :---- | :---- |
| HookAttach | Whenever a module creates a new hook. Includes hook target name, type and full classname. |
| HookExecution | Whenever a hook is executed, it includes the hook target name. |
| AppLoad | Whenever any app is loaded. This includes both explicit app openings and implicit app launches by for example provider usage. |
| AppKill | Whenever any process is explicitly killed using the kill system call. It includes the pid and process name of the process getting killed. |
| AppDeath | Whenever any app dies for any reason, including both killing and crashes. |
| ModuleLoad | Whenever a module is loaded into an app, it includes the full path of the module executable.  |
| BroadcastReceived | Whenever a broadcast is received, it includes the recipient and broadcast action. |
| CodeLoad | Whenever an app executes dynamic code, it includes the executable path and the method of loading the code (APK or Native). |
| BindService | Whenever an app binds to a service. This includes the target package name and component name and if the target is exported or not. |
| GetService | Whenever an app queries an existing service. This includes the target package name and component name and if the target is exported or not. |
| GetProvider | Whenever an app queries an existing provider. This includes the target package name and component name and if the target is exported or not. |
| Exec | Whenever an app performs the execve system call (such as shell commands). It includes the path to the executable.  |
| SocketConnect | Whenever an app connects to a socket from another process. |
| AppInstall | Whenever an app is installed or updated in VirtuAndroid. It includes the package name. |
| AppUninstall | Whenever an app is uninstalled in VirtuAndroid. It includes the package name. |
| UsePermission | Whenever any app uses an Android permission in VirtuAndroid. It includes the specific permission used. |
| FingerprintChange | Whenever a common device identifier is altered. It includes which device identifiers were altered compared to the last check.  |
| FileIdentical | Whenever a cloned app contains identical private files compared to other apps. It contains the paths to the identical files. |
| FileAccess | Whenever a file is accessed within a marked directory. This includes most native IO file access methods such as listing files in a directory, reading files or executing files from the directory. Contains the file which was accessed and if it is forbidden to access (sandboxed). |

### Danger assessment

All events are automatically categorized to determine if they are dangerous. This analysis is based on the specific log type and the state of the Virtualization environment. For instance, a kill log is determined to be dangerous if the package name of the caller does not match the process name of the killed process (i.e. a cross-app kill command). Other types of logs are inherently marked as dangerous, such as a fingerprint change, since the presence of such an event is anomalous or suspicious in of itself.

The automatic danger assessment is not fully conclusive and *can* be triggered by benign behavior. However, it can be useful to quickly find anomalous or suspicious behavior.   

## Event schema

The main log file is created as a JSONL file (i.e. a file consisting of newline separated JSON objects). Each JSON object is a log event. A log event consists of generic data-points (such as a timestamp) and log message which contains specific data-points depending on the type of log message. The JSON format was chosen because it is common, human-readable and supported by almost all programming languages. 

This is an example of a log event:

```json
{  
 "logMessage": {  
   "logType": "ModuleLoad",  
   "path":  
"/data/user/0/io.va.exposed64/virtual/data/app/com.virtualxposed.codeloader/base.apk"  
 },  
 "pid": 4777,  
 "packageName": "com.virtualxposed.victim",  
 "timestamp": 1789777927308,  
 "dangerous": false  
}
```

The logType describes the type of log message, while the other parameters within the log message describe the information about the log event. The pid and packageName describe the origin of the log message. The dangerous parameter is an evaluation of the log action to determine if it is harmful or anomalous. In this instance the APK com.virtualxposed.codeloader was loaded as a module into the guest app process com.virtualxposed.victim with the PID 4777\. 

### Exporting the log

All log files exist within the internal cache directory. To export the log go to Settings and click "Export latest session log". It will save a [JSONL](https://jsonlines.org/) file containing all log events from the current VirtuAndroid session to the Downloads directory.
   
<img width="200" alt="image" src="https://github.com/user-attachments/assets/0d619e6e-457e-473e-80a0-ae795f2ec587" />

> [!TIP]
> All logs are also sent to the logcat for immediate viewing when conducting research.

### Limitations

Some of the logging logic resides within the guest apps themselves, such as dynamic code loading detection, as those logging events happen exclusively within the guest app. This presents an inherent limitation to guest app logging: it is not possible to guarantee log integrity. A sophisticated (albeit unlikely) attacker targeting VirtuAndroid could feasibly send erroneous log messages, or kill guest app logging, as the guest process cannot be trusted. To mitigate such attacks the logger generates additional logging metadata outside of the host process, such as log message source and timestamp. Additionally, the central log is created and written to by the engine process.

The timestamp of the log corresponds to when the log message was received, rather than originally created, which can be a non-negligible amount of time (milliseconds) after the log event. This is primarily because log events are transferred over IPC to the engine process which introduces message latency.

