### proto格式说明：
1. syntax: proto版本
2. package：对应编译成go文件的 package
3. message: 对应go文件的结构体
4. service: 对应go的接口

### 编译pb.go文件
protoc --go_out=plugins=grpc:../service Prod.proto 

### 编写配套pb.go文件的service.go文件
实现pb.go文件中的接口；Prod.pb.go(interface) --> ProdService.go(func)

### 服务端入口， service.go
*  实例rpc服务  rpcServer := grcp.NewServer()
*  注册rpc服务  RegisterXXXXServer(rpcServer, new(XXXX))
*  tcp监听  net.Listen
*  rpc服务封装  rpcServer.Serve(listen)

