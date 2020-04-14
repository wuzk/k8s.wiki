# 使用helm发布应用

## 1.上传本地镜像到镜像仓库

###  本地加载镜像：

docker load -i image.tar

### 打标签:

docker tag image.tar:latest 10.0.7.21:5000/image:latest

说明： tag后面的image.tar:latest是本地镜像，10.0.7.21:5000/image:latest是上传后的镜像名称和版本可以修改

?             例如改为：docker tag image:latest 10.0.7.21:5000/image:v1

### 推送:

docker push 10.0.7.21:5000/image:latest

注意：如果本地未登录过10.0.7.21:5000，需要修改/etc/docker/daemon.json添加

{"insecure-registries":["10.0.7.21:5000","10.0.7.23:5000"]},并且需要重启docker

systemctl restart docker

我们这边应该都是通过23上传，不存在这个问题，要先将docker镜像拷贝到10.07.23上，然后使用上面的方式加载。



## 2.使用helm发布应用

### 创建helm模板

例如：

在10.0.7.23的任意目录下执行都可以，但是执行完了需要拷贝到/root/.helm/responsitory/local/目录下

helm create clickhouse
cd clickhouse/
 vi values.yaml  #修改镜像地址和版本号
 ls
 cd templates/
 ls
 vi deployment.yaml #可以在这里添加多个镜像
 cd ../../
 cp -r clickhouse/ /root/.helm/repository/local/
 cd /root/.helm/repository/local/

### 发布：

执行下面3条指令，注意第二条后面有个点

helm package clickhouse --save=false --dependency-update
helm repo index --url=http://10.0.7.23:8879 .
helm repo update

### 查询：

查询是否发布成功，如果有记录说明发布成功

helm search clickhouse

