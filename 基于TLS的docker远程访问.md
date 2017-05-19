# 背景 #
在docker化的微服务开发过程中，开发人员需要在本地（开发机器为windows）能够远程连接docker daemon服务进行build、run等操作， 但默认情况下，Docker守护进程使用Unix socket（unix:///var/run/docker.sock）来进行本地进程通信，而不会监听任何端口，因此只能在本地使用docker客户端或者使用Docker API进行操作。如果想在其他主机上操作Docker主机，就需要让Docker守护进程打开一个HTTP Socket，这样才能实现远程通信。

## 一、 使用docker toolbox##
在开发环境本地安装docker toolbox，安装后在默认目录（C:\Users\Administrator\.docker\machine\machines\default）中会生成用于访问docker daemon的客户端证书、密钥等文件，我们可以采取类似这样的配置来直接访问远程docker daemon：

    <!--远程主机地址-->
    <dockerHost>https://192.168.99.101:2376</dockerHost>
    <!--证书地址-->
	<dockerCertPath>C:\Users\Administrator\.docker\machine\machines\default</dockerCertPath>
    注：该例配置是用在spring boot开发中使用maven构建的pom.xml文件。
但是这么做就需要每个人都安装docker toolbox。下面介绍使用一台统一的测试机器来实现docker daemon的远程访问。

# 二、基于http的非安全远程访问 #
在搭建之前先查看一下操作系统的版本（本文使用ubuntu）：
    
    root@Test155:~# lsb_release -a
    No LSB modules are available.
    Distributor ID:	Ubuntu
    Description:	Ubuntu 16.04.1 LTS
    Release:	16.04
    Codename:	xenial
    root@Test155:~# 

在Ubuntu 14.xx下配置(假设主机ip为10.1.247.148):

    root@Test155:~# vi /etc/default/docker 
    
    # Docker Upstart and SysVinit configuration file
    
    #
    # THIS FILE DOES NOT APPLY TO SYSTEMD
    #
    #   Please see the documentation for "systemd drop-ins":
    #   https://docs.docker.com/engine/admin/systemd/
    #
    
    # Customize location of Docker binary (especially for development testing).
    #DOCKERD="/usr/local/bin/dockerd"
    
    # Use DOCKER_OPTS to modify the daemon startup options.
    #DOCKER_OPTS="--dns 8.8.8.8 --dns 8.8.4.4"
    
    # If you need Docker to use an HTTP proxy, it can also be specified here.
    #export http_proxy="http://127.0.0.1:3128/"
    
    # This is also a handy place to tweak where Docker's temporary files go.
    #export DOCKER_TMPDIR="/mnt/bigdrive/docker-tmp"
    #这里开启远程访问
    DOCKER_OPTS="–H unix:///var/run/docker.sock -H 0.0.0.0:2376"
保存退出后，重启docker daemon：

   `root@Test155:~# service docker restart`

   或

   `root@Test155:~# systemctl restart docker`

测试验证：
    
    root@Test155:~# docker -H 10.1.247.148:2376 ps

如果能正常显示运行的容器列表，则代表可以远程访问了。

在Ubuntu 16.xx下配置(假设主机ip为10.1.247.148):

上面的配置方式，在Ubuntu 16.04.1 LTS 下DOCKER_OPTS 参数并不会读取，亦即该参数不生效，
而是通过systemd的方式来实现：

    root@Test155:~# vi /lib/systemd/system/docker.service 
    
    [Unit]
    Description=Docker Application Container Engine
    Documentation=https://docs.docker.com
    After=network.target docker.socket firewalld.service
    Requires=docker.socket
    
    [Service]
    #修改1：这里增加一行，添加了 EnvironmentFile 参数 -表示ignore_error=yes
    EnvironmentFile=-/etc/default/docker
    Type=notify
    # the default is not to use systemd for cgroups because the delegate issues still
    # exists and systemd currently does not support the cgroup feature set required
    # for containers run by docker
    #ExecStart=/usr/bin/dockerd -H fd://
    #修改2：这里修改加 -H 0.0.0.0:2376 ，直接用fd:// $DOCKER_OPTS会出错（可能还有其他解决方式）
    ExecStart=/usr/bin/dockerd -H fd:// -H 0.0.0.0:2376
    ExecReload=/bin/kill -s HUP $MAINPID
    LimitNOFILE=1048576
    # Having non-zero Limit*s causes performance problems due to accounting overhead
    # in the kernel. We recommend using cgroups to do container-local accounting.
    LimitNPROC=infinity
    LimitCORE=infinity
    # Uncomment TasksMax if your systemd version supports it.

保存退出后，重新载入：

    root@Test155:~# systemctl daemon-reload

重启docker daemon服务：

   `root@Test155:~# service docker restart`

   或

   `root@Test155:~# systemctl restart docker`

测试验证：
    
    root@Test155:~# docker -H 10.1.247.148:2376 ps

至此docker daemon的远程访问已经开启。

# 三、基于https(http+tls)的安全远程访问 #

按照步骤二的操作虽然能达到远程操作docker的目地，但是这种方式下只要能访问该主机的用户都可以随意操作docker，如果需要通过网络以一种安全的方式访问Docker，可以通过tlsverify标签来允许TLS，使用tlscacert标签指定可信的CA证书。

在后台守护模式中，仅运行通过CA签名的证书的客户端连接访问。在客户端模式下，仅运行一个通过CA签名了的证书来连接客户端

> 警告： 管理一个CA与使用TLS是一个高级话题。在生产环境中使用之前，请先去了解OpenSSL, x509与TLS。

> 警告： 一下TLS命令仅适用于Linux上可用证书的生成。macOS上的有个OpenSSL版本生成的证书与Docker有冲突。 

使用OpenSSL创建CA, server与client keys， 在本文中，**Docker所在宿主机的IP是10.1.247.148，DNS为 dockerremote.com**,实际使用时请替换为您自己的ip和dns值。
如果Docker所在宿主机没有DNS，请使用以下方式进行配置：

    echo 10.1.247.148 dockerremote.com >> /etc/hosts


- 创建一个目录用于临时存放证书和密钥
- 
    root@Test155:~# mkdir tls & cd tls
    root@Test155:~/tls# 
    
- 在Docker daemon宿主机上生成CA公钥和私钥
- 
    root@Test155:~/tls# openssl genrsa -aes256 -out ca-key.pem 4096
    Generating RSA private key, 4096 bit long modulus
    ................................................................................................................++
    ..............................................................................++
    e is 65537 (0x10001)
    Enter pass phrase for ca-key.pem:这里需要输入密码如1111
    Verifying - Enter pass phrase for ca-key.pem:确认密码1111
    root@Test155:~/tls# ls
    ca-key.pem 
    root@Test155:~/tls# openssl req -new -x509 -days 365 -key ca-key.pem -sha256 -out ca.pem
    Enter pass phrase for ca-key.pem:这里需要输入密码1111
    You are about to be asked to enter information that will be incorporated
    into your certificate request.
    What you are about to enter is what is called a Distinguished Name or a DN.
    There are quite a few fields but you can leave some blank
    For some fields there will be a default value,
    If you enter '.', the field will be left blank.
    -----
    Country Name (2 letter code) [AU]:
    State or Province Name (full name) [Some-State]:
    Locality Name (eg, city) []:
    Organization Name (eg, company) [Internet Widgits Pty Ltd]:
    Organizational Unit Name (eg, section) []:
    Common Name (e.g. server FQDN or YOUR name) []:dockerremote.com
    Email Address []:
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem

现在已经有一个CA，可以创建服务端的密钥与证书签名请求了(certificate signing request CSR)。确保“Common Name” (例如, 服务器的FQDN或者你的名字) 与你需要连接的Docker的宿主机相匹配。

    root@Test155:~/tls# openssl genrsa -out server-key.pem 4096
    Generating RSA private key, 4096 bit long modulus
    ....................................................................................................................................................................................................................................................................................................................................................++
    ......................................++
    e is 65537 (0x10001)
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem server-key.pem

    root@Test155:~/tls# openssl req -subj "/CN=dockerremote.com" -sha256 -new -key server-key.pem -out server.csr
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  server.csr  server-key.pem

使用CA签名公钥： TLS可能来自于某个DNS名字或IP地址，在创建证书的时候需要指明。例如：允许来自10.1.247.148与127.0.0.1的连接接。

    root@Test155:~/tls# echo subjectAltName = DNS:dockerremote.com,IP:10.1.247.148,IP:127.0.0.1 > extfile.cnf
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  extfile.cnf  server.csr  server-key.pem
    root@Test155:~/tls# openssl x509 -req -days 365 -sha256 -in server.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial -out server-cert.pem -extfile extfile.cnf
    Signature ok
    subject=/CN=worker155
    Getting CA Private Key
    Enter pass phrase for ca-key.pem:
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  extfile.cnf  server-cert.pem  server.csr  server-key.pem

至此，tls保护docker daemon --tlsverify所需要的证书和密钥都已经生成完成了

 `--tlscacert=ca.pem --tlscert=server-cert.pem --tlskey=server-key.pem `

接着上面的步骤继续，创建一个给客户端分发的密钥

    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  server-cert.pem  server.csr  server-key.pem
    root@Test155:~/tls# openssl genrsa -out key.pem 4096
    Generating RSA private key, 4096 bit long modulus
    .............................................................................................................++
    ................................++
    e is 65537 (0x10001)
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  key.pem  server-cert.pem  server.csr  server-key.pem
    root@Test155:~/tls# openssl req -subj '/CN=client' -new -key key.pem -out client.csr
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  client.csr  key.pem  server-cert.pem  server.csr  server-key.pem
    root@Test155:~/tls# 


为了key适合客户端的认证，创建一个扩展配置文件：

    root@Test155:~/tls# echo extendedKeyUsage = clientAuth > extfile.cnf
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  client.csr  extfile.cnf  key.pem  server-cert.pem  server.csr  server-key.pem
    root@Test155:~/tls# 

开始签名私钥

    root@Test155:~/tls# openssl x509 -req -days 365 -sha256 -in client.csr -CA ca.pem -CAkey ca-key.pem -CAcreateserial -out cert.pem -extfile extfile.cnf
    Signature ok
    subject=/CN=client
    Getting CA Private Key
    Enter pass phrase for ca-key.pem:
    root@Test155:~/tls# ls
    ca-key.pem  ca.pem  ca.srl  cert.pem  client.csr  extfile.cnf  key.pem  server-cert.pem  server.csr  server-key.pem
    root@Test155:~/tls# 
 
当生产cert.pem与server-cert.pem之后，可以安全地删除这两个证书签名请求文件(CSR)

    $ rm -v client.csr server.csr

默认情况下umask为022，密钥在当前账号与当前组中为可读写。为保护证书，防止意外发生，去掉写的权限。将文件改为只读
    
    $ chmod -v 0400 ca-key.pem key.pem server-key.pem

Certificates can be world-readable, but you might want to remove write access to prevent accidental damage:

    $ chmod -v 0444 ca.pem server-cert.pem cert.pem


- 配置使得Docker daemon只接受来自提供了CA可信的证书的客户端发出的连接
- 

创建目录~/.docker/certs,将上面三个文件拷贝过去

    root@Test155:~/tls# mkdir ~/.docker/certs
    root@Test155:~/tls# cp -v {ca,server-key,server-cert}.pem ~/.docker/certs
    'ca.pem' -> '/root/.docker/certs/ca.pem'
    'server-key.pem' -> '/root/.docker/certs/server-key.pem'
    'server-cert.pem' -> '/root/.docker/certs/server-cert.pem'
    root@Test155:~/tls# 

ubuntu14.04 下可以配置

    $ vi /etc/default/docker
    DOCKER_OPTS="–H unix:///var/run/docker.sock -H 0.0.0.0:2376"
    DOCKER_HOST="tcp://0.0.0.0:2376 DOCKER_TLS_VERIFY=1"
    DOCKER_CERT_PATH="`/.docker/certs"

    $ service docker restart 

ubuntu16.04下可以配置

    root@Test155:~/tls# vi /lib/systemd/system/docker.service
文件内容太长，只展示修改的部分

    [Service]
    #这里添加了 EnvironmentFile 参数
    EnvironmentFile=-/etc/default/docker
    #这里加 -H 0.0.0.0:2376 ，直接用$DOCKER_OPTS会出错
    ExecStart=/usr/bin/dockerd -H fd://  --tlsverify  --tlscacert=/root/.docker/certs/ca.pem --tlscert=/root/.docker/certs/server-cert.pem --tlskey=/root/.docker/certs/server-key.pem -H 0.0.0.0:2376

重新载入配置

    root@Test155:~/tls# systemctl daemon-reload
重启docker daemon

    root@Test155:~/tls# service docker restart


- 给客户端分发密钥用于安全连接该docker daemon
- 
将ca.pem cert.pem key.pem 提供给客户端，客户端使用如下方式进行连接

    docker --tlsverify --tlscacert=ca.pem --tlscert=cert.pem --tlskey=key.pem -H=10.1.247.148:2376 ps

将这些文件移到当前home目录下的.docker目录里面。

    $ mkdir -pv ~/.docker
    $ cp -v {ca,cert,key}.pem ~/.docker

然后直接这样就可以访问了   
    docker --tlsverify -H=10.1.247.148:2376 ps

如果想docker客户端的链接默认就加密了，设置DOCKER_HOST与DOCKER_TLS_VERIFY环境变量(来替换在每次访问中传递-H=tcp://$10.1.247.148:2376与–tlsverify)。

    $ export DOCKER_HOST=tcp://10.1.247.148:2376 DOCKER_TLS_VERIFY=1

Docker后续访问的为默认加密了的
    $ docker ps



> 第一次比较完整的写总结，里面有很多地方理解还不到位或者有错误的地方欢迎大家批评指正，后续随着理解的深入希望能对此文进行纠错和完善。


 

参考：
> https://docs.docker.com/engine/security/https/

> http://blog.csdn.net/wenwenxiong/article/details/53412409

> http://www.tuicool.com/articles/IZza6jA



    

