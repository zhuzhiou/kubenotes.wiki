# kubernetes dashboard

`kubernetes dashboard` 是基于web的kubernetes用户界面，它提供一个可视化的 Web 界面来查看当前集群的各种信息。用户可以用 `kubernetes dashboard` 部署容器化的应用、监控应用的状态、执行故障排查任务以及管理 Kubernetes 各种资源。

该项目托管在Github，请跳转到[https://github.com/kubernetes/dashboard](https://github.com/kubernetes/dashboard)查阅更多的信息。

## 安装

部署命令在官网就有，就是我们熟悉的 manifest 文件部署
```
λ kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-rc5/aio/deploy/recommended.yaml
The connection to the server raw.githubusercontent.com was refused - did you specify the right host or port?
```

这个提示是因为无法访问上面这个地址，使用浏览打开`https://github.com/kubernetes/dashboard/blob/v2.0.0-rc5/aio/deploy/recommended.yaml`，复制内容到本地。

```
λ kubectl apply -f recommended.yaml
```

我们查看容器列表，可以看到容器的状态最终变为Running，这表示已正常运行
```
λ kubectl -n kubernetes-dashboard get pod -w
NAME                                         READY   STATUS              RESTARTS   AGE
dashboard-metrics-scraper-7f5767668b-52ktl   1/1     Running             0          3s
kubernetes-dashboard-57b4bcc994-d255b        0/1     ContainerCreating   0          3s
kubernetes-dashboard-57b4bcc994-d255b        1/1     Running             0          10s
```

### 通过 apiserver  访问

查看 apiserver proxy 的地址

```
λ kubectl cluster-info
Kubernetes master is running at https://192.168.1.129:6443
KubeDNS is running at https://192.168.1.129:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

参照上面的格式，我们可以通过下面的地址访问 kubernetes-dashboard
```text
https://192.168.1.129:6443/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```

> 除非你的浏览器安装了 apiserver 客户端证书，否则会提示403无权访问

#### 使用 cfssl 生成用户证书

新建一个证书请求
```
λ cat << EOF > zhuzhiou-csr.json 
{
  "CN": "zhuzhiou",
  "hosts": [
    "192.168.1.129"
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
λ cfssl gencert -ca /etc/kubernetes/pki/ca.crt -ca-key /etc/kubernetes/pki/ca.key zhuzhiou-csr.json | cfssljson -bare zhuzhiou
```

转为pk12格式
```
λ openssl pkcs12 -export -clcerts -inkey zhuzhiou-key.pem -in zhuzhiou.pem -out zhuzhiou.p12 -name "192.168.1.129"
```

在你的操作系统里导入这个 `pkcs12` 证书，再次打开浏览器访问 `https://192.168.1.129:6443/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/` ，不再出现 403 提示。

### 从你的本地机器连接到 apiserver 服务

除了在浏览器安装证书，kubectl proxy也可以处理认证。

```
λ kubectl proxy
```

> 注意：该命令需要配置 KubeConfig 文件才能正常运行

现在我们浏览器可以访问如下地址
```
http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/
```
### 通过NodePort服务访问

修改spec.type为NodePort
```
λ kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard
```
查看port
```
λ kubectl -n kubernetes-dashboard get svc 
NAME                        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)         AGE
dashboard-metrics-scraper   ClusterIP   10.97.249.220   <none>        8000/TCP        9m34s
kubernetes-dashboard        NodePort    10.106.245.5    <none>        443:32360/TCP   9m34s
```

32360就是集群节点的端口，现在我们浏览器可以访问如下地址`http://192.168.1.129:32360`

### 通过 Ingress 访问
如果集群安装了 ingress-nginx 组件，还可能通过 Ingress 的方式进行访问，下面是一个示例
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: kubernetes-dashboard
  namespace: kubernetes-dashboard
  annotations:
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
spec:
  tls:
    - hosts:
      - dashboard.zhuzhiou.com
      secretName: kubernetes-dashboard-certs
  rules:
  - host: dashboard.zhuzhiou.com
    http:
      paths:
      - backend:
          serviceName: kubernetes-dashboard
          servicePort: 443
```
* nginx.ingress.kubernetes.io/ssl-passthrough：不校验客户端的证书，直接转发到后端的service（spec.tls.secretName可以不填）
* nginx.ingress.kubernetes.io/backend-protocol：后端的 service 为 https 协议

### 使用令牌登陆

上面浏览器打开的 `kubernetes dashboard`，是需要通过config或者token授权才能登陆，但是dashboard本身不提供授权，因为dashborad是一个pod，实际上我们是使用这个pod认证到k8s的集群中去的，我们需要为dashborad的pod提供config或者token认证，所以这里的认证主体应该是serviceaccount

创建一个管理员
```
λ kubectl -n kubernetes-dashboard create sa administrator
```

授权
```
λ kubectl create clusterrolebinding kubernetes-dashboard:administrator --clusterrole=cluster-admin --serviceaccount=kubernetes-dashboard:administrator
```

获取令牌名称
```
λ kubectl -n kubernetes-dashboard get sa administrator -o jsonpath='{.secrets[*].name}'
administrator-token-chg5t
```

获取令牌
```
λ kubectl -n kubernetes-dashboard describe secret administrator-token-chg5t
...
token:      eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJrdWJlcm5ldGVzLWRhc2hib2FyZCIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VjcmV0Lm5hbWUiOiJhZG1pbmlzdHJhdG9yLXRva2VuLWNoZzV0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQubmFtZSI6ImFkbWluaXN0cmF0b3IiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiIyYjVlODExYi1jZDliLTQwZTQtYjc5MS1hNTgyYWZiYjVhMGMiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6a3ViZXJuZXRlcy1kYXNoYm9hcmQ6YWRtaW5pc3RyYXRvciJ9.bddsoUFPPczp1Z2Fs4ZaJX-5jzjA9ZczC0mUYehOcd3nfVoOTpjsgg7M9a82QWjjrevdprWgh5zgUZM5JSjcwTgxR_Dt3kgL-TuFz9-QNVYfdh8nM9ELIhZ2nb7bwm4GHbwW1NYVfVSIJNfDTcSQ2FoI9vQg7FSSxipeyRANPXJYrEi-Xuh731ognMKb64azaRzgKlSPdSNdTNjUuok-6UvfGRJcg7qmTEilfgyIZH5ykdNvB-nJ057rYiRW5Y9GWdRPg3eMzC7u2x5OuKBkoWg-9uR5Idg80mhlUGEUWF83lZr-If-iPM6JnV95OYiwTqttjcxu9taBmBwBClY4wA
```

拿到这个令牌就可以登陆到 dashboard 了

# 安装 metrics-server

资源使用情况的监控可以通过 Metrics API的形式获取，具体的组件为Metrics Server，可以点开链接[https://github.com/kubernetes-sigs/metrics-server/](https://github.com/kubernetes-sigs/metrics-server/)了解更多

官网的安装教程，也是很简单的：
```
λ kubectl create -f deploy/kubernetes/
```

但如果按官方的部署文件安装，有可能会遇到一些问题：

1. 无法下载k8s.gcr.io/metrics-server-amd64镜像
2. 无法解释集群的主机名，日志出现 no such host 这样的关键字
3. 证书错误，日志出现 x509: cannot validate certificate for 192.168.33.11 because it doesn’t contain any IP SANs

1. 第1个问题，使用国内镜像就可以了
2. 第2个问题有2个思路，一个思路是在coredns添加主机记录，另一个思路是配置 metrics-server 的启动参数中修改kubelet-preferred-address-types参数，优先使用ip地址，以下是 metrics-server-deployment.yaml 修改处
3. 第3个问题也有2个思路，一个思路是apiserver使用TLS Bootstrap，另一个思路是添加 metrics-server 的启动参数--kubelet-insecure-tls 参数跳过证书校验（官网上已指出该方案不建议）

```
λ git diff metrics-server-deployment.yaml 
diff --git a/deploy/kubernetes/metrics-server-deployment.yaml b/deploy/kubernetes/metrics-server-deployment.yaml
index e4bfeaf..9595be3 100644
--- a/deploy/kubernetes/metrics-server-deployment.yaml
+++ b/deploy/kubernetes/metrics-server-deployment.yaml
@@ -29,10 +29,11 @@ spec:
         emptyDir: {}
       containers:
       - name: metrics-server
-        image: k8s.gcr.io/metrics-server-amd64:v0.3.6
+        image: registry.aliyuncs.com/google_containers/metrics-server-amd64:v0.3.6
         args:
           - --cert-dir=/tmp
           - --secure-port=4443
+          - --kubelet-preferred-address-types=InternalIP,Hostname
         ports:
         - name: main-port
           containerPort: 4443
```

现在执行 kubectl top nodes pods，就能查看到数据了

使用浏览器打开 kubernetes dashboard，也能看到界面多了2个仪表盘：cpu 仪表盘 和 memory 仪表盘