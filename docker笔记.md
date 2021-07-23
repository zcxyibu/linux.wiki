### 启动容器
su root -C "docker run -d -t --shm-size=1g -P -p 32775:9999 -h qunti -v /home/rhino/world-Cn:/home/rhino/world-Cn  --name qunti sino/qunti:V1" & >> log && echo "success"\
> -d 指定容器运行于前台或者后台，默认false后台\
> -t 支持终端登录，默认false\
> --shm-size 指定共享内存大小\
> -P -p 指定容器暴露的端口\
> -h 指定容器主机名\
> -v 给容器挂载存储卷挂到某个目录\
> --name 指定容器名

### 进入容器
docker exec -it xx(qunti) bash
### 容器-->镜像
docker commmit -m="test" ID(容器id)  sino/qunti:V1
### 镜像-->tar
docker save -O tunti.tar.gz 镜像名:版本
### tar-->镜像
docker load --input qunti.tar.gz 
### 关闭容器
docker ps -a|grep "qunti" & >> log && su root -C "docker rm -f qunti" & >> log && echo "success"
### 其它命令
查看所有镜像  docker images\
查看所有容器  docker ps\
删除镜像  docker rmi -f (id)
删除容器  docker rm -f (id)
