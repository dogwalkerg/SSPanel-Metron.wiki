## 安装docker
```bash
docker version > /dev/null || curl -fsSL get.docker.com | bash
service docker restart
```
## Dodkcer后端对接：
```bash
docker run -d --name=ssrmu -e NODE_ID=node_id -e API_INTERFACE=modwebapi -e WEBAPI_URL=panel_address -e WEBAPI_TOKEN=webapi_token -e MU_SUFFIX=your_mu_suffix --network=host --log-opt max-size=50m --log-opt max-file=3 --restart=always fanvinga/docker-ssrmu
```
## 扩展：
- metron cool malio主题面板节点对接ssr 需要创建单端口承载用户和承载节点
- 直连写法:
```bash
域名或IP;port=监听端口#连接端口;server=xx
```
## 配合中转写法
```bash
中转域名或IP;port=落地机端口#中转端口;server=xx
```
- ss以及ssr 协议在sspanel弊端（因为此面板仅支持单端口多用户，端口只能使用一个唯一承载端口。如果是直连，万一有一个端口或多个节点端口被墙，落地机ip就无法再使用这个端- - 口，除非换落地机或换承载端口。这就意味着维护成本大大增加。猫哥真不推荐sspanel面板使用ss或ssr协议.）

上面转自：https://www.v2rayn.net/37.html

