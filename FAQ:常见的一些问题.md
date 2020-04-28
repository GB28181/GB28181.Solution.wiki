
### 1、服务起不来，出现了端口冲突？
+ 端口冲突的记得看两个地方:
  + 一个grpc的服务端口：在 `GB28181.Server\appsettings.json`中.
  + 一个sip的监听端口: 在 `GB28181.Server\Config\gb28181.xml`中.