### 1. 拉取docker镜像

`~# docker pull ccr.ccs.tencentyun.com/konajdk_repo/tencentkona_8`

### 2. 查看本地image镜像,获取`IMAGE ID`

`~# docker images`

输出如下
```
EPOSITORY                                          TAG                 IMAGE ID            CREATED             SIZE
ccr.ccs.tencentyun.com/konajdk_repo/tencentkona_8   latest            2c919957ca03        About an hour ago   313MB
```
### 3. 验证Java版本

`~# docker run -it [IMAGE ID] java -version`

输出如下(应包含"Tencent Kona"字样)
```
  openjdk version "1.8.0_272"
  OpenJDK Runtime Environment (Tencent Kona 8.0.4) (build 1.8.0_272-b11)
  OpenJDK 64-Bit Server VM (Tencent Kona 8.0.4) (build 25.272-b11, mixed mode, sharing)
```