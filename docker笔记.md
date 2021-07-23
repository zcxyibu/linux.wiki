### 启动容器
su root -C "docker run -d -t --shm-size=1g -P -p 32775:9999 -h qunti -V /home/rhino/world-Cn:/home/rhino/world-Cn  --name qunti sino/qunti:V1" & >> log && echo "success"\
查看启动的容器  docker ps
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
