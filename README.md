#  clash verge中添加自定义节点

- ## 云服务器安装并配置代理服务端软件
    - 安装shadowsocks-libev
  ```text
  sudo apt update && sudo apt install -y shadowsocks-libev
  ```
    - 生成强密码
  ```
  openssl rand -base64 32
  ```
    - 修改配置/etc/shadowsocks-libev/config.json
  ```
    {
    "server":["::1", "0.0.0.0"],
    "mode":"tcp_and_udp",
    "server_port":8388,
    "local_port":1080,
    "password":"强密码",
    "timeout":86400,
    "method":"aes-256-gcm"
    }
  ```
    - 重启，并生成shadowscks连接
  ```
  ss://BASE64(加密方式:密码)@服务器地址:端口/?plugin=插件参数#节点备注
  
  生成base64: echo -n aes-256-gcm:强密码 | base64
  ```





- ## 本地安装客户端软件
```
本地安装clash verge
```
----
- ## 本地客户端添加自定义节点
    - 订阅-随便选一个订阅文件-编辑节点--添加前置代理节点--保存
  ```
    ss://BASE64(加密方式:密码)@服务器地址:端口/?plugin=插件参数#节点备注
  ```