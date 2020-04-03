给Gate添加服务，换句话说，给Gate添加一个消息处理器。比如，添加一个乘法,返回A*B。定义的服务必须满足以下条件：
- 必须是可导出类型的方法
- 接受3个参数，第一个是 context.Context类型，其他2个都是可导出（或内置）的类型。
- 第3个参数是一个指针
- 有一个 error 类型的返回值
如下：(在 app/gate/remoteArith.go)
```go
type Arith int


func (t *Arith) Mul(ctx context.Context, args *rpc.Args, reply *Reply) error {
	var msgReq Args
	err := args.GetObject(&msgReq)
	if err != nil {
		log.Error("%+v", err)
	}

	reply.C = msgReq.A * msgReq.B
	fmt.Printf("call: %d * %d = %d\n", msgReq.A, msgReq.B, reply.C)
	return nil
}
```
args是导入参数，reply是导出参数。类型是可定义的。比如：
```go
type Args struct {
	A int
	B int
}

type Reply struct {
	C int
}
```

接着，我们需要注册这个类型，导出定义的方法为服务。(在 app/gate/msgHandler.go)
```go
// register server service to remote
var msgArray = []interface{}{}

func RegisterHandler(msg interface{}){
	msgArray = append(msgArray, msg)
}

type MsgHandler struct {
	r rpc.HandlerRegister
}

func (m *MsgHandler)RegisterHandler()  {
	for _,v := range msgArray {
		m.r.RegisterHandler(v,"")
	}
}
```
这是一个导出工具类。在启动时自动注册服务
```go
func init() {
	// 注册服务，它会导出Arith上所有方法
	RegisterHandler(new(Arith))

	// 消息消息路由，将导入导出参数和路由对应起来
	msgService.GetMsgService().Register("Arith.Mul", &Args{}, &Reply{})
}
```

最后，Gate里添加这个工具类为成员
```go
type Gate struct {
	*app.ServerDefault

	msgHandler *MsgHandler      //在这里
}
```
服务器启动时创建：
```go
func (g *Gate) OnStart(){
    // ...
    g.msgHandler = &MsgHandler{r:remote}    //传入remote组件
    // ...
}
```

测试一下：
```javascript
pomelo_request("Arith.Mul", {A:3, B:5}, function(data) {

});
//Arith.Mul ==> {C: 15}
```