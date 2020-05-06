### grpc过程简述：
1. 客户端发送数据，以字节流的方式
2. 服务端接并解析，根据约定知道要执行什么，然后把结果传递给客户端
### RPC就是把
1. 把上述过程封装下，使其操作更加优化
2. 使用大家都认可的协议，使其规范化
3. 做成一些框架，直接或间接产生利益
### grpc
1. grpc支持多语言，java go php c# ，语言中立，平台中立
2. https://github.com/grpc/grpc
3. 使用了protobuf协议，各种好各种棒！
### grpc 中间文件创建并编译
1. 创建proto中间文件: /pbfiles/Prod.Proto
2. 使用protoc编译： protoc --go_out=../service Prod.proto