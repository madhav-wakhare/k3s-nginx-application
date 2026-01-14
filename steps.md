madhav@PC ~> mkdir k3s
madhav@PC ~> mkdir sre_assign
madhav@PC ~> cd sre_assign/
madhav@PC ~/sre_assign> vim deploy-nginx.yml

madhav@PC ~/sre_assign> kubectl apply -f deploy-nginx.yml
deployment.apps/nginx-deployment created
service/nginx-service created

madhav@PC ~/sre_assign> kubectl get svc
NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)        AGE
kubernetes      ClusterIP   10.43.0.1      <none>        443/TCP        3d23h
nginx           NodePort    10.43.121.42   <none>        80:30105/TCP   3d
nginx-service   NodePort    10.43.235.6    <none>        80:30007/TCP   8s

madhav@PC ~/sre_assign> kubectl get deployments.apps
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx              1/1     1            1           3d
nginx-deployment   2/2     2            2           64s

madhav@PC ~/sre_assign> ip addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1400 qdisc mq state UP group default qlen 1000
    link/ether 00:15:5d:08:41:dd brd ff:ff:ff:ff:ff:ff
    inet 172.29.8.75/20 brd 172.29.15.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::215:5dff:fe08:41dd/64 scope link
       valid_lft forever preferred_lft forever
madhav@PC ~/sre_assign>

