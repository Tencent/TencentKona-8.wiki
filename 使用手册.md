## 简介
TencentKona-8 支持以下特性:
- Default CDS Archive 提高启动速度.
- Java Flight Recorder 采集java应用程序的诊断信息.

### Default CDS Archive
Tencent Kona 默认打开 Default CDS Archive 功能， 用户可以通过以下启动标志关闭该功能:
```
java -Xshare:off 
```

### Java Flight Recorder (JFR)
Tencent Kona 默认关闭 JFR功能， 用户可通过以下步骤使用"
#### JFR 使用步骤
- 使用以下标志启动java 
```
java -XX:+FlightRecorder
```
- 当应用程序运行时，使用以下命令采集JFR数据
``` 
  jcmd <your_pid> JFR.start name=<record_name> filename=<dump_file_name>.jfr 
```
- 使用以下命令停止JFR采集:
```
  jcmd <your_pid> JFR.stop
```
#### JFR 数据处理
请使用 java mission control (jmc) 7.0以上版本打开*.jfr文件

#### 了解更多
请参考Oracle的JFR官方文档。