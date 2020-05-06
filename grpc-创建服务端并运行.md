### proto格式说明：
1. syntax: proto版本
2. package：对应编译成go文件的 package
3. message: 对应go文件的结构体
4. service: 对应go的接口

### 编译pb.go文件
protoc --go_out=plugins=grpc:../service Prod.proto 

### 编写配套pb.go文件的service.go文件
实现pb.go文件中的接口；
eg: 
* Prod.pb.go:
`type ProdServiceServer interface {`
    `GetProdStock(context.Context, *ProdRequest) (*ProdResponse, error)`
`}`
* ProdService.go:
`func (this *ProdService) GetProdStock(context.Context, *ProdRequest) (*ProdResponse, error) {`
    `return &ProdResponse{ProdStock: 20}, nil`
`}`

### 服务端入口， service.go
        `rpcServer := grpc.NewServer()`
	`service.RegisterProdServiceServer(rpcServer, new(service.ProdService))`

	`listen, _ := net.Listen("tcp", ":8081")`

	`rpcServer.Serve(listen)`

