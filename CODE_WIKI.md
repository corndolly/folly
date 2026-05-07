# Folly - Facebook Open Source Library

## 项目概述

**Folly** (Facebook Open Source Library) 是 Facebook 开发的一个 C++11 组件库，专注于实用性和效率。它是 Facebook 内部广泛使用的基础库，也是其他 Facebook 开源 C++ 项目（如 fbthrift、proxygen）的依赖库。

### 设计哲学

- **实用性优先**：只在现有库（std、Boost）不满足性能需求时才创建新组件
- **性能导向**：大规模高性能是 Folly 的核心主题
- **渐进式设计**：当 std 或 Boost 提供了更好的实现时，会移除 Folly 中的对应组件

---

## 项目架构

### 目录结构

```
folly/
├── CMake/              # CMake 构建配置
├── build/              # 构建脚本和代码生成工具
├── chrono/             # 时间处理组件
├── compression/        # 压缩算法
├── concurrency/        # 并发数据结构
├── container/          # 容器工具
├── detail/             # 内部实现细节
├── docs/               # 组件文档
├── executors/          # 执行器框架
├── experimental/       # 实验性功能
├── fibers/             # 协程/纤程框架
├── functional/         # 函数式编程工具
├── futures/            # Future/Promise 异步框架
├── gen/                # 生成器库（类似 LINQ）
├── hash/               # 哈希函数
├── init/               # 初始化工具
├── io/                 # IO 抽象（含异步 IO）
├── lang/               # 语言级工具
├── memory/             # 内存管理
├── poly/               # 多态类型支持
├── portability/        # 跨平台兼容性
├── python/             # Python 绑定
├── ssl/                # SSL/TLS 工具
├── stats/              # 统计工具
├── synchronization/    # 同步原语
├── system/             # 系统级工具
├── test/               # 单元测试
├── tools/              # 开发工具
└── tracing/            # 追踪工具
```

### 命名空间约定

- 所有符号定义在顶级命名空间 `folly`
- 宏命名使用全大写，前缀为 `FOLLY_`
- 内部实现使用 `folly::internal` 或 `folly::detail` 命名空间（用户代码不应依赖）

---

## 核心模块详解

### 1. 异步编程框架 (futures/)

**Future/Promise** 模式实现，用于表达异步代码。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::Future<T>` | 表示异步操作的结果 |
| `folly::SemiFuture<T>` | 可移动的 Future 变体 |
| `folly::Promise<T>` | 用于设置 Future 的值 |
| `folly::SharedPromise<T>` | 可多消费者共享的 Promise |

#### 核心 API

```cpp
// 创建 Future
folly::Future<int> f = folly::makeFuture(42);

// 链式回调
f.thenValue([](int val) {
    return val * 2;
}).thenError<std::exception>([](const auto& e) {
    // 错误处理
});

// 组合多个 Future
auto all = folly::collectAll(f1, f2, f3);
auto any = folly::collectAny(f1, f2);

// 等待结果
int result = f.get();  // 阻塞等待
```

---

### 2. 协程框架 (fibers/)

基于纤程（协程）的异步 C++ 框架，使用显式上下文切换实现并行。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::fibers::FiberManager` | 纤程管理器 |
| `folly::fibers::Fiber` | 纤程对象 |
| `folly::fibers::Baton` | 纤程同步原语 |
| `folly::fibers::Promise<T>` | 纤程 Promise |

#### 核心 API

```cpp
folly::EventBase evb;
auto& fiberManager = folly::fibers::getFiberManager(evb);

// 添加任务
fiberManager.addTask([]() {
    // 纤程任务代码
});

// 使用 Baton 同步
folly::fibers::Baton baton;
baton.wait();   // 挂起纤程
baton.post();   // 唤醒等待的纤程

// 集成回调式 API
auto result = folly::fibers::await([](folly::fibers::Promise<Response> promise) {
    asyncCall(request, [promise](Response r) mutable {
        promise.setValue(std::move(r));
    });
});

evb.loop();
```

#### 特性

- **轻量级**：单个 CPU 核心每秒可进行约 2 亿次纤程上下文切换
- **显式切换**：所有上下文切换都是显式的，避免隐式开销
- **栈溢出检测**：支持 guard page 保护
- **线程安全**：FiberManager 不是线程安全的，建议每个线程一个

---

### 3. 异步 IO (io/async/)

基于 libevent 的 C++ 面向对象封装。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::EventBase` | 事件循环核心 |
| `folly::AsyncSocket` | 非阻塞 socket |
| `folly::AsyncSSLSocket` | SSL socket |
| `folly::AsyncServerSocket` | 服务器监听 socket |
| `folly::AsyncTimeout` | 超时管理 |
| `folly::HHWheelTimer` | 分层时间轮定时器 |

#### 核心 API

```cpp
// 创建事件循环
folly::EventBase base;

// 运行循环
std::thread([&]() {
    base.loopForever();
}).detach();

// 跨线程投递任务
base.runInEventBaseThread([]() {
    // 在 EventBase 线程执行
});

// 延迟执行
base.runAfterDelay([]() {
    // 延迟执行的任务
}, 1000);  // 1秒后

// 创建 socket
auto socket = folly::AsyncSocket::newSocket(&base, "localhost", 8080);
```

---

### 4. 执行器框架 (executors/)

任务执行抽象层。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::Executor` | 执行器基类 |
| `folly::CPUThreadPoolExecutor` | CPU 线程池 |
| `folly::IOThreadPoolExecutor` | IO 线程池 |
| `folly::SerialExecutor` | 串行执行器 |
| `folly::InlineExecutor` | 内联执行器 |

#### 核心 API

```cpp
// 创建线程池
folly::CPUThreadPoolExecutor executor(4);  // 4 线程

// 提交任务
executor.add([]() {
    // 任务代码
});

// 全局执行器
folly::getGlobalCPUExecutor()->add(task);
folly::getGlobalIOExecutor()->add(task);
```

---

### 5. 并发数据结构 (concurrency/)

高性能并发数据结构。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::ConcurrentHashMap<K,V>` | 并发哈希表 |
| `folly::AtomicSharedPtr<T>` | 原子共享指针 |
| `folly::UnboundedQueue<T>` | 无界队列 |
| `folly::DynamicBoundedQueue<T>` | 动态有界队列 |

---

### 6. 同步原语 (synchronization/)

各种同步机制实现。

#### 关键类

| 类名 | 说明 |
|------|------|
| `folly::Baton` | 轻量级信号量（单次 handoff） |
| `folly::LifoSem` | LIFO 信号量 |
| `folly::ParkingLot` | 线程停车机制 |
| `folly::Rcu` | 读-复制-更新机制 |
| `folly::SaturatingSemaphore` | 饱和信号量 |

---

### 7. 字符串与容器优化

#### FBString (`FBString.h`)

优化的 `std::string` 替代实现：

```cpp
folly::fbstring str = "hello";
str.append(" world");
```

#### FBVector (`FBVector.h`)

优化的 `std::vector` 替代实现：

```cpp
folly::fbvector<int> vec;
vec.reserve(100);
```

#### small_vector (`small_vector.h`)

小缓冲区优化的 vector：

```cpp
folly::small_vector<int, 4> vec;  // 栈上预分配 4 个元素
```

---

### 8. 动态类型 (dynamic.h)

类似 JSON 的动态类型系统。

```cpp
folly::dynamic obj = folly::dynamic::object;
obj["name"] = "test";
obj["value"] = 42;
obj["items"] = folly::dynamic::array(1, 2, 3);

// 序列化
std::string json = folly::toJson(obj);

// 反序列化
folly::dynamic parsed = folly::parseJson(json);
```

---

### 9. 格式化 (Format.h)

Python 风格的格式化。

```cpp
// 基本格式化
std::string s = folly::format("Hello, {}!", "World").str();

// 带格式说明
std::string s = folly::format("{:0>4}", 42).str();  // "0042"

// 直接输出
folly::format("Value: {}\n", value);
```

---

### 10. 内存管理 (memory/)

#### Arena (`Arena.h`)

内存分配器，支持批量释放：

```cpp
folly::Arena arena;
void* ptr = arena.allocate(size);
// ... 使用内存
// 批量释放
arena.clear();
```

#### 智能指针扩展

- `folly::SharedMutex` - 读写锁
- `folly::Synchronized<T>` - 同步包装器

---

## 依赖关系

### 外部依赖

| 依赖 | 用途 | 最低版本 |
|------|------|----------|
| Boost | 核心依赖（context, chrono, filesystem 等） | 1.55.0 |
| double-conversion | 浮点转换 | - |
| gflags | 命令行标志 | - |
| glog | 日志记录 | - |
| libevent | 事件循环 | - |
| OpenSSL | SSL/TLS | - |
| pthread | 线程支持 | - |

### 内部依赖图

```
folly/
├── io/async/           → 依赖 libevent, ssl/
├── fibers/             → 依赖 io/async/, executors/
├── futures/            → 依赖 executors/, io/async/
├── executors/          → 依赖 io/async/
├── synchronization/    → 依赖 lang/, portability/
├── concurrency/        → 依赖 synchronization/, memory/
└── experimental/       → 依赖所有核心模块
```

---

## 构建与安装

### 系统要求

- GCC 4.9+ 或 Clang
- C++14 支持
- 64 位架构

### Ubuntu/Debian 依赖安装

```bash
sudo apt-get install \
    g++ \
    cmake \
    automake \
    autoconf \
    autoconf-archive \
    libtool \
    libboost-all-dev \
    libevent-dev \
    libdouble-conversion-dev \
    libgoogle-glog-dev \
    libgflags-dev \
    liblz4-dev \
    liblzma-dev \
    libsnappy-dev \
    make \
    zlib1g-dev \
    binutils-dev \
    libjemalloc-dev \
    libssl-dev \
    pkg-config
```

### 构建步骤

#### 使用 Autotools（Linux/macOS）

```bash
cd folly/folly
autoreconf -ivf
./configure
make
make check
sudo make install
```

#### 使用 CMake（Windows）

```bash
mkdir build && cd build
cmake ..
cmake --build . --config Release
```

### 使用 vcpkg（Windows）

```bash
vcpkg install folly:x64-windows
```

---

## 使用示例

### 完整示例：HTTP 客户端

```cpp
#include <folly/init/Init.h>
#include <folly/io/async/AsyncSocket.h>
#include <folly/io/async/EventBase.h>
#include <folly/futures/Future.h>

int main(int argc, char** argv) {
    folly::init(&argc, &argv);
    
    folly::EventBase eventBase;
    
    // 创建异步 socket
    auto socket = folly::AsyncSocket::newSocket(&eventBase);
    
    // 异步连接
    socket->connect(nullptr, "example.com", 80);
    
    // 发送 HTTP 请求
    std::string request = "GET / HTTP/1.1\r\nHost: example.com\r\n\r\n";
    socket->write(request.data(), request.size());
    
    // 运行事件循环
    eventBase.loop();
    
    return 0;
}
```

### Future 链式调用示例

```cpp
#include <folly/futures/Future.h>
#include <folly/executors/CPUThreadPoolExecutor.h>

folly::Future<int> fetchData() {
    return folly::makeFuture(42);
}

folly::Future<std::string> processData(int data) {
    return folly::makeFuture(folly::format("Processed: {}", data).str());
}

int main() {
    folly::CPUThreadPoolExecutor executor(4);
    
    fetchData()
        .via(&executor)
        .thenValue([](int data) {
            return processData(data * 2);
        })
        .thenValue([](std::string result) {
            std::cout << result << std::endl;
        })
        .get();  // 等待完成
    
    return 0;
}
```

---

## 测试

### 运行测试

```bash
# 使用 CMake
mkdir build && cd build
cmake -DBUILD_TESTS=ON ..
make
ctest

# 使用 Autotools
make check
```

### 测试分类

- **单元测试**：`folly/test/*Test.cpp`
- **基准测试**：`*Benchmark.cpp`
- **压力测试**：`*StressTest.cpp`

---

## 最佳实践

### 1. 线程模型

- 每个线程使用单个 `EventBase`
- CPU 密集型工作应卸载到专门的线程池
- 使用 `runInEventBaseThread()` 进行线程间通信

### 2. 纤程使用

- 为每个线程创建独立的 `FiberManager`
- 注意栈大小限制，使用 `runInMainContext()` 执行大栈操作
- 避免在持有锁时挂起纤程

### 3. 内存管理

- 优先使用 `folly::fbstring` 和 `folly::fbvector`
- 使用 `folly::Arena` 进行批量内存分配
- 考虑使用 jemalloc 以获得更好的性能

### 4. 错误处理

- 使用 `folly::Try<T>` 包装可能失败的操作
- 使用 `folly::Expected<T, E>` 进行显式错误处理
- 在 Future 链中使用 `thenError` 处理异常

---

## 相关项目

- **fbthrift**：Facebook 的 Thrift 实现，依赖 Folly
- **proxygen**：HTTP 服务器/客户端库，依赖 Folly
- **wangle**：网络服务框架，依赖 Folly
- **HHVM**：Hack/HHVM 运行时，使用 Folly

---

## 许可证

Apache License 2.0

---

## 参考链接

- [GitHub 仓库](https://github.com/facebook/folly)
- [官方文档](https://github.com/facebook/folly/tree/master/folly/docs)
- [Futures 文档](folly/futures/README.md)
- [Fibers 文档](folly/fibers/README.md)
- [Async IO 文档](folly/io/async/README.md)
