# Docker部署 
[**docker项目地址**](https://hub.docker.com/r/capton/brook-web/)

## 运行镜像
### 方式一、挂载本地brook-web项目运行镜像(先下载brook-web源码到服务器)
``` bash
docker run --net=host -v /root/brook-web:/root/brook-web -d capton/brook-web /bin/bash -c "python brook-web.py 5000"
```
这里的第一个 /root/brook-web 是你将这个项目保存到本地的路径（按需求修改），：号后面第二个 /root/brook-web 是固定的路径（不要修改）

**默认端口5000**
若要修改服务端口，参考：
``` bash
docker run --net=host -v /root/brook-web:/root/brook-web -d capton/brook-web /bin/bash -c "python brook-web.py 8080"
```
### 方式二、直接运行镜像
这个模式下，结束开启的容器后镜像内容不会改变，这个docker镜像内的所有配置将归零
``` bash
docker run --net=host -d capton/brook-web /bin/bash -c "python brook-web.py 5000"
```
**默认端口5000**
若要修改服务端口，参考：
``` bash
docker run --net=host -d capton/brook-web /bin/bash -c "python brook-web.py 8080"
```

