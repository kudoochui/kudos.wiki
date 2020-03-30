Gate负责管理连接，是最基础的前端服务节点，也是必须的节点。客户端连接到这个节点，通过这个节点访问后端服务器。
1. 首先，定义一个节点类型，需要到配置文件中先进行配置，在bin/conf/servers.json中添加：
```json
"gate":{
      "gate-1":{"id":"gate-1", "host":"127.0.0.1", "port":5050, "clientPort": 5020},
    },
```
这里添加了一个id叫gate-1的节点。clientPort是对外端口，提供给客户端。


2.代码中，定义一个Gate类型，继承服务基类app.ServerDefault，如下（在app/gate/gate.go）：
```go
type Gate struct {
	*app.ServerDefault

}
```

3. 每个节点都要实现app.Server接口：
```go
type Server interface {
	OnStart()
	Run(closeSig chan bool)
	OnStop()
}
```
这样，我们添加如下代码实现这些接口：
```go
func (g *Gate) OnStart(){
	
}

func (g *Gate) Run(closeSig chan bool){
	for _,com := range g.Components {
		go com.Run(closeSig)
	}

	<-closeSig
	//closing
	log.Info("gate closing")
}

func (g *Gate) OnStop(){
	for _,com := range g.Components {
		com.OnDestroy()
	}
}
```

4. 我们开始加载组件，Gate必须加载的组件有connector,remote和proxy。connector负责与客户端连接通信，proxy负责与后端节点通信。在onStart中添加组件：
```go
settings, err := config.ServersConfig.GetMap("gate")
if err != nil {
    log.Error("%s", err)
}
serverSetting := settings[g.ServerId].(map[string]interface{})
wsAddr := fmt.Sprintf("%s:%.f",serverSetting["host"], serverSetting["clientPort"])
remoteAddr := fmt.Sprintf("%s:%.f",serverSetting["host"], serverSetting["port"])
conn := connector.NewConnector(
    connector.WSAddr(wsAddr),
    )
g.Components["connector"] = conn                //加载connector组件

remote := rpcServer.NewRemote(
    rpcServer.Addr(remoteAddr),
    rpcServer.RegistryType(config.RegistryConfig.String("registry")),
    rpcServer.RegistryAddr(config.RegistryConfig.String("addr")),
    rpcServer.BasePath(config.RegistryConfig.String("basePath")))
g.Components["remote"] = remote                  //加载remote组件
    
proxy := rpcClient.NewProxy(
    rpcClient.RegistryType(config.RegistryConfig.String("registry")),
    rpcClient.RegistryAddr(config.RegistryConfig.String("addr")),
    rpcClient.BasePath(config.RegistryConfig.String("basePath")))
g.Components["proxy"] = proxy                    //加载proxy组件

for _,com := range g.Components {
    com.OnInit()
}

conn.SetRouter(proxy)                           //连接器收到的消息全部转发到代理组件
conn.SetRegisterServiceHandler(remote)          //注册连接器暴露的session服务和channel服务
proxy.SetRpcResponder(conn)                     //代理组件收到的回复发给连接器，由连接器返回给客户端
conn.SetConnectionListener(g)                   //断线回调
```

5. 注册断线回调方法。需要Gate实现Connection接口。
```go
type Connection interface {
	OnDisconnect(session *rpc.Session)
}
```
这样，我们添加如下方法：
```go
func (g *Gate) OnDisconnect(session *rpc.Session) {
	proxy := g.GetComponent("proxy").(*rpcClient.Proxy)
	args := &rpc.Args{
		Session: *session,
	}
	reply := &rpc.Reply{}
	proxy.RpcCall("User", "OnOffline", args, reply)
}
```
这里将，断线事件，转发给后端User节点了。

6. 这样一个完整Gate节点完成了。