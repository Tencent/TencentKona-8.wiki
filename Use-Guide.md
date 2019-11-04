## Introduction
TencentKona-8 supports following features
- Default CDS Archive for launch time speedup.
- Java Flight Recorder for collecting diagnostic and profiling data of java application.

### Default CDS Archive
Default CDS Archive is enabled by default. User can disable it by following flag
```
java -Xshare:off 
```

### Java Flight Recorder (JFR)
JFR is disabled by default. To use it, please refer to following steps
#### Steps to Use Java Flight Recorder:
- start up application with flag 
```
java -XX:+FlightRecorder
```
- when application is running, use following command to start recording:
``` 
  jcmd <your_pid> JFR.start name=<record_name> filename=<dump_file_name>.jfr 
```
- use following command to stop recording:
```
  jcmd <your_pid> JFR.stop
```
#### JFR Data Handlding
Please use java mission control (jmc version > 7.0) for data analyze.

#### More Information
Please refer to Oracle's document for more detailed usage of JFR.