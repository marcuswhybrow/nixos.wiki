## Port Fowarding

```shell
# 1. Get NixOS IP addres from NixOS virtual machine
ip -br addr show dev eth0 |awk '{print $3}' # 172.24.132.130/20

# 2. From Windows Command Line establish the port forward rule
netsh interface portproxy set v4tov4 listenaddress=0.0.0.0 listenport=3000 connectaddress=172.24.132.130 connectport=3000
```