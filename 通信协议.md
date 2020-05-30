使用pomelo的通信协议，不仅是因为它设计优良，更主要的是应用广泛。[pomelo通信协议](https://github.com/NetEase/pomelo/wiki/Communication-Protocol)

一次完整的通信包括路由和消息内容两部分：
```javascript
pomelo_request("Hello.Say", {Words:"kudoo"}, function(data) {
    console.log(data)
});
```
路由的组成：“服务名.服务方法”。如上面例子中的“Hello.Say”。注意通常首字母大写。它代表{Words:"kudoo"}这个消息包，发送到Hello这个服务里的Say方法里去执行。

kudos的实现默认支持路由压缩。[pomelo压缩协议](https://github.com/NetEase/pomelo/wiki/Message-Compression)

## 使用protobuf
pomelo里采用的是实时解析protobuf的方式，这样最大的优点是开发时修改方便。缺点很明显就是牺牲了性能。kudos采取另外的形式支持protobuf。
只需要修改一下原来pomelo客户端的代码，添加一张路由表进去，如下：
```javascript
//注册路由表，所有的路由和消息类型在这里建立联系
var pbRouteMap = {
    "Hi.Say": {msgReq: proto.msg.HiReq, msgResp: proto.msg.HiResp}
}
```
这张表通过pomelo.init()方法传入，例如：
```javascript
pomelo.init({
            host: host,
            port: port,
            log: true,
            pbRouteMap: pbRouteMap          //协议最大改动就是这里放了个消息映射表
        }, function() {
    // ....        
``` 
可以参考示例中的代码。

## 数据协议切换
是使用json还是protobuf，如下在main位置：
```go
// main.go
func main() {
	// ...

	//切换到使用protobuf, 默认使用json
	//codecService.SetCodecType(codecService.TYPE_CODEC_PROTOBUF)

    // ...
}
```