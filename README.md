## FakeLowPlayer
是项目 [FalePlayer](https://github.com/RELAY-CN/FakePlayer) 的低配版本  
用于在 Rusted Warfare 的房间上以最简单的方案创建一个虚假的玩家  

默认方案
> 创建一直在的玩家  

特性  
> 在开始后不能正常游戏, 只能当摆设  
> 不能完整模仿协议, 很容易查出  

**不为此负责**  

## Tags
`红队` `攻击性`   

## 使用
```text
用法: program -ip <ip> [--port <port>] [--passwd <password>] [-proxy <proxyFile>] [-threads <number>] [-chat <chatFile>] [-chatInterval <seconds>] [-names <nameFile>]

参数:
  -ip string
        服务器IP地址 (必需)
  -port int
        服务器端口 (默认: 5123)
  -passwd string
        服务器密码 (可选)
  -proxy string
        代理文件路径，每行一个代理 (可选)
        格式: socks4://ip:port 或 socks5://ip:port
        SOCKS5认证: socks5://ip:port@user:passwd
  -threads int
        每个代理或直连的线程数/连接数 (默认: 1)
  -chat string
        聊天文件路径，每行一条消息 (可选)
  -chatInterval int
        发送聊天消息的间隔秒数 (默认: 30)
  -names string
        玩家名文件路径，每行一个名字，每个连接随机选择 (可选)

示例:
  program -ip 192.168.1.1
  program -ip 192.168.1.1 -port 8080 -threads 10
  program -ip 192.168.1.1 -proxy proxies.txt -threads 5
  program -ip 192.168.1.1 -chat messages.txt -chatInterval 60
  program -ip 192.168.1.1 -names playernames.txt -threads 10
```

## 其他
仅供压测

### Licenses  
[RELAY-CN 团队专用软件许可证](https://github.com/RELAY-CN/.github/blob/main/LICENSE.md)
