## Installation Tencent Kona

Get Tencent Kona binary from [Releases](https://github.com/Tencent/TencentKona-8/releases), E.g. TencentKona-8.0.0-8u232.ga.x86_64.tar.gz
```
cd <Install_Path>
tar -xvf KonaJDK-8.0.0-8u232.ga.x86_64.tar.gz
export JAVA_HOME=<Install_Path>/KonaJDK-8.0.0-8u232.ga
export PATH=${JAVA_HOME}/bin:$PATH
export CLASSPATH=.:${JAVA_HOME}/lib
```

### Verify Tencent Kona Version
The output of java -version should like:
```
bash#> java -version
openjdk version "1.8.0_232"
OpenJDK Runtime Environment (Tencent Kona 8.0.0) (build 1.8.0_232-18)
OpenJDK 64-Bit Server VM (Tencent Kona 8.0.0) (build 25.232-b18, mixed mode, sharing)
```