## Installation Tencent Kona

Get Tencent Kona binary from [Releases](https://github.com/Tencent/TencentKona-8/releases), e.g. TencentKona-8.0.0-232.x86_64.tar.gz
```
cd <Install_Path>
tar -xvf TencentKona-8.0.0-232.x86_64.tar.gz
export JAVA_HOME=<Install_Path>/TencentKona-8.0.0-232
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

## Use Docker
### 1. Get docker image

`~# docker pull ccr.ccs.tencentyun.com/konajdk_repo/tencentkona_8`

### 2. check local images, get `IMAGE ID`

`~# docker images`

Output
```
EPOSITORY                                          TAG                 IMAGE ID            CREATED             SIZE
ccr.ccs.tencentyun.com/konajdk_repo/tencentkona_8   latest            2c919957ca03        About an hour ago   313MB
```

### 3. Verify Java version

`~# docker run -it [IMAGE ID] java -version`

Output should contain "Tencent Kona"
```
  openjdk version "1.8.0_272"
  OpenJDK Runtime Environment (Tencent Kona 8.0.4) (build 1.8.0_272-b11)
  OpenJDK 64-Bit Server VM (Tencent Kona 8.0.4) (build 25.272-b11, mixed mode, sharing)
```