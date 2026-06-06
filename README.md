# TinyWebServer

一个从零构建的 C 语言高并发 Web 服务器，逐步进化。

## 功能进展
- [x] 阻塞版 TCP Echo 服务器
- [x] epoll 并发版 Echo 服务器（支持数万并发连接）
- [ ] 线程池
- [ ] HTTP 请求解析
- [ ] 定时器管理
- [ ] 日志系统

## 技术栈
C、Linux 系统调用、epoll、非阻塞 I/O、Socket 编程

## 快速开始
```bash
git clone git@github.com:chenjiu89/TinyWebServer.git
cd TinyWebServer
gcc src/server.c -o server
./server