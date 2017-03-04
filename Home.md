#Voyager -- C++多线程网络库
##简介
Voyager（旅行者）是一个C++多线程非阻塞网络库，它可以运行在Linux，Mac OS X, FreeBSD等类Unix操作系统上。该网络库采用Reactor模式，IO模型为IO multiplexing + non-blocking IO, 线程模型为one loop per thread + threadpool，每个线程最多有一个事件轮询，每个TCP连接都必须归某一个线程来管理，它所有的IO都在该线程上完成。
<br/>
<br/>[![Build Status](https://travis-ci.org/QiumingLu/voyager.svg?branch=master)](https://travis-ci.org/QiumingLu/voyager)
<br/>
<br/>Authors: Mirants Lu (mirantslu@gmail.com) 
<br/>
<br/>**Voyager主要包含以下几个部分**：
<br/>
<br/>**util**: 基础库模块，主要包含日志处理，字符串处理，一个简单的JSON程序和一些工具类；
<br/>**port**: 线程库模块，主要是互斥量，条件变量，线程类的封装等；
<br/>**core**: 核心网络库，实现基本的网络传输功能和定时事件等；
<br/>**http**: HTTP服务器，在网络库core的基础上搭建的一个不完善的http服务器；
<br/>**rpc**:  RPC远程调用库，基于core和Protobuf搭建的一个RPC库;
<br/>**docs**: 一些文档说明。

##特性
* Voyager采用**Reactor**模式来实现，IO模型为**IO multiplexing + non-blocking IO**。
* Voyager的线程模型为**one loop per thread + threadpool**，每个线程最多有一个事件轮询，每个TCP连接都必须归某一个线程来管理，它所有的IO都在该线程上完成。
* 在单线程的情况下，主线程既处理连接请求，也处理读写事件。在多线程的情况下，主线程只连接请求，当连接建立后，将该连接交付给其中一个子线程来处理，直至该连接的生命结束。
* 网络库的线程数目固定，在正常启动时，会创建好所有的线程，之后不再创建新的线程。这样可以避免频繁地创建和销毁线程，带来较大的性能损耗。* 主线程根据每个子线程上的连接数来进行动态调度，将新建立的连接分派给当前连接数最少的子线程管理。
* * 

##局限
##性能
Voyager网络库的主要功能包括网络IO事件，定时任务管理，线程库和日志处理等。网络IO为非阻塞IO，基于事件的驱动和回调, 支持IO多路复用技术select，poll(2)，epoll(4)， kqueue。Voyager实现了TCP连接，并没有实现UDP连接。

Voyager采用C++11语言来编写，使用智能指针，RAII手法来管理内存，使用右值语义和移动语义来减少不必要的内存拷贝，使用function + bind来做事件的回调处理，使用lambda表达式来替换传统的函数指针等等。Voyager采用Posix线程，而非C++11标准库的线程，除此，还使用了部分GCC的基础设施，如私有线程储存等等。

Voyager的核心代码位于voyager目录中，其结构分为六部分，分别为util，port，core，http, rpc和docs。util为基础库，主要是实现了一些基础工具类，port主要是对Posix线程的封装，core为核心库，实现了网络库的核心功能， http为一个简单的http服务器，rpc为在Google Protobuf基础上搭建的一个rpc库，docs主要是一些文档说明。除此，网络库还实现了一些示例(示例代码位于examples目录中)，如suduku服务器和客户端的实现，echo示例。

对Voyager网络库做了很多对比测试（测试代码位于benchmarks目录中），Voyager在吞吐量和并发量方面表现优异。当然，Voyager并没有在安全性上做太多的处理，安全性和稳定性还有待加强。除此，还有很多细节方面需要完善。

## 兼容性
Voyager支持Linux，macOS 等类Unix平台，不支持Windows平台，以下是一些曾测试的平台/编译器组合：
* Linux 4.4.0，GCC 5.4.0 
* macOS 10.12，Clang 3.6.0

## 编译安装
(1) Protobuf编译安装(https://github.com/google/protobuf/blob/master/src/README.md) (voyager_rpc库依赖，可选择不安装)
* 进入third_party/protobuf目录 
* 执行 ./autogen.sh
* 执行 ./configure 
* 执行 make && sudo make install

(2) Voyager编译安装
* 进入voyager的根目录
* 执行./build.sh
* 进入./build/release目录
* 执行sudo make install（默认安装目录为/usr/local，可通过修改build.sh文件来修改安装选项)
