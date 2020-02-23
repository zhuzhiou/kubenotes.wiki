# kubernetes dashboard

`kubernetes dashboard` 是基于web的kubernetes用户界面，它提供一个可视化的 Web 界面来查看当前集群的各种信息。用户可以用 `kubernetes dashboard` 部署容器化的应用、监控应用的状态、执行故障排查任务以及管理 Kubernetes 各种资源。

该项目托管在Github，请跳转到[https://github.com/kubernetes/dashboard](https://github.com/kubernetes/dashboard)查阅更多的信息。

## 安装

部署命令在官网就有，就是我们熟悉的 manifest 文件部署
```
$ kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-rc5/aio/deploy/recommended.yaml
```

> `githubusercontent.com` 不稳定，如果无法访问上面这个地址，也可以使用浏览打开`https://github.com/kubernetes/dashboard/blob/v2.0.0-rc5/aio/deploy/recommended.yaml`，复制内容到本地后执行`kubectl apply -f recommended.yaml`也是一样的

我们查看容器列表，可以看到容器的状态最终变为Running，这表示已正常运行
```
$ kubectl -n kubernetes-dashboard get pod -w
NAME                                         READY   STATUS              RESTARTS   AGE
dashboard-metrics-scraper-7f5767668b-52ktl   1/1     Running             0          3s
kubernetes-dashboard-57b4bcc994-d255b        0/1     ContainerCreating   0          3s
kubernetes-dashboard-57b4bcc994-d255b        1/1     Running             0          10s
```

### 通过NodePort服务访问

修改spec.type为NodePort
```
$ kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard
```
查看port
```
kubectl -n kubernetes-dashboard get svc 
NAME                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
dashboard-metrics-scraper   ClusterIP   10.97.249.220   <none>        8000/TCP        9m34s
kubernetes-dashboard        NodePort    10.106.245.5    <none>        443:32360/TCP   9m34s
```

32360就是集群节点的端口，现在我们浏览器可以访问如下地址`http://192.168.1.129:32360`

### 通过 apiserver  访问

查看 apiserver proxy 的地址

```
$ kubectl cluster-info
Kubernetes master is running at https://192.168.1.129:6443
KubeDNS is running at https://192.168.1.129:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

参照上面的格式，我们可以通过下面的地址访问 kubernetes-dashboard
```text
https://192.168.1.129:6443/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

> 除非你的浏览器安装了apiserver客户端证书，否则会提示403无权访问，如果做一个用户证书不在这里详述。

#### 使用 cfssl 生成用户证书

新建一个证书请求
```
$ cat << EOF > zhuzhiou-csr.json 
{
  "CN": "zhuzhiou",
  "hosts": [
    "172.16.30.37"
  ],
  "key": {
    "algo": "rsa",
    "size": 2048
  },
  "names": [{
    "C": "CN",
    "O": "system:masters"
  }]
}
EOF
```

生成证书
```
$ cfssl gencert -ca /etc/kubernetes/pki/ca.crt -ca-key /etc/kubernetes/pki/ca.key zhuzhiou-csr.json | cfssljson -bare zhuzhiou
```

转为pk12格式
```
$ openssl pkcs12 -export -clcerts -inkey zhuzhiou-key.pem -in zhuzhiou.pem -out zhuzhiou.p12 -name "192.168.1.129"
```

在你的操作系统里导入这个 `pkcs12` 证书，再次打开浏览器访问 `https://192.168.1.129:6443/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/` ，不再出现 403 提示。

### 从你的本地机器连接到 apiserver 服务

除了在浏览器安装证书，kubectl proxy可以处理认证。

```
$ kubectl proxy
```

> 注意：该命令需要配置 KubeConfig 文件才能正常运行

现在我们浏览器可以访问如下地址
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

### 使用令牌登陆

创建一个管理员
```
$ kubectl -n kubernetes-dashboard create sa administrator
```

授权
```
$ kubectl create clusterrolebinding kubernetes-dashboard:administrator --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:administrator
```