组件是一个独立的功能模块，一个服务节点可以按需要加载多个组件。组件有自己的生命周期，随服务Server的启动而启动，运行在自己的goroutine中。组件的接口很简单：
```
type Component interface {
	OnInit()
	OnDestroy()
	Run(closeSig chan bool)
}
```
## 组件的加载
参考[kudosServer](https://github.com/kudoochui/kudosServer)中的user服务节点，它是一个后端节点。仅对外提供服务，所有只需要加载remote组件就行了。
在UserServer的onServer里初始化所有组件
```
remote := rpcServer.NewRemote(
	rpcServer.Addr(remoteAddr),
	rpcServer.RegistryType(config.RegistryConfig.String("registry")),
	rpcServer.RegistryAddr(config.RegistryConfig.String("addr")),
	rpcServer.BasePath(config.RegistryConfig.String("basePath")))
g.Components["remote"] = remote
g.msgHandler = &MsgHandler{r:remote}

for _,com := range g.Components {
	com.OnInit()
}

// register service
g.msgHandler.RegisterHandler()
```


## 内置组件
### connector组件
它是一个前端组件，仅需要被gate服务节点加载。它负责处理连接和管理session。

### remote组件
服务提供者组件，需要提供服务给其它节点时加载此组件。

必须满足rpcx对注册服务的以下要求：
- 必须是可导出类型的方法
- 接受3个参数，第一个是 context.Context类型，其他2个都是可导出（或内置）的类型。
- 第3个参数是一个指针
- 有一个 error 类型的返回值

例如：
```
func (h *Hi) Say(ctx context.Context, args *rpc.Args, replay *msg.HiResp) error {
	var req msg.HiReq
	args.GetObject(&req)
	replay.Words = "hello " + req.Words
	return nil
}
```

### proxy组件
代理组件提供远程调用功能，如果需要访问其它节点服务时加载此组件。rpc调用分为同步调用和异步调用：
```
func (r *Proxy) RpcCall(servicePath string, serviceMethod string, args interface{}, reply interface{}) error
func (r *Proxy) Go(call *rpc.Call)
```

### timers组件
定时器组件，创建一个定时器队列，运行在自己的goroutine中。可以取消。
```
// 定时调用
func (t *Timers) AfterFunc(d time.Duration, cb func()) *timer.Timer
// 周期性调用
func (t *Timers) CronFunc(cronExpr *timer.CronExpr, cb func()) *timer.Cron 
```