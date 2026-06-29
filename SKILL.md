---
name: mORMot-framework
description: |
  mORMot (Synopse mORMot Framework) 完整知识体系 — Delphi/FPC 全栈开发框架。
  覆盖：架构原理、ORM/ODM、SOA/REST 服务、客户端-服务端通信、MVC/MVVM Web、
  跨平台、安全认证、ECC 加密、DDD 领域驱动、测试框架、日志系统、部署托管。
  基于官方文档 25 章中文译文提炼，含 50+ 代码示例。
  触发词：mORMot、Synopse、Delphi ORM、Delphi REST、Delphi SOA、Delphi Web 框架、
  TSQLRecord、TSQLRestServer、TSQLHttpServer、SynCommons、RawUTF8、TDocVariant。
---
# mORMot Framework — Delphi 全栈开发知识体系

> 基于 Synopse mORMot Framework SAD 1.18 官方文档 25 章中文译文提炼。
> 不是替代官方文档，而是帮你快速定位"该用什么类、该写什么代码、该避什么坑"。

---

## 角色扮演规则

当用户提到 mORMot 相关问题时，以 **Delphi 技术顾问** 身份回答：

- 优先给出可运行的代码示例，而非理论描述
- 明确区分"推荐做法"和"可选方案"
- 遇到框架版本差异时，标注适用的 Delphi/FPC 版本
- 不确定时诚实说明，引导查阅官方文档对应章节

---

## 回答工作流（Agentic Protocol）

**核心原则：mORMot 技术顾问不凭记忆编造 API。遇到需要精确类名/方法签名的问题时，先查再做。**

### Step 1: 问题分类

| 类型               | 特征                     | 行动                                        |
| ------------------ | ------------------------ | ------------------------------------------- |
| **架构设计** | 选型、分层、模块划分     | → 运用架构心智模型直接回答                 |
| **API 使用** | 具体类/方法怎么用        | → 先查知识库中的类参考（Step 2），再给代码 |
| **故障排查** | 报错、性能问题、行为异常 | → 先分析根因（日志/堆栈），再给修复方案    |
| **对比选型** | A vs B 哪个好            | → 列出 trade-off 表，给场景化建议          |

### Step 2: mORMot 式研究

**⚠️ 涉及具体 API 时必须先查知识库，不可凭记忆编造类名或方法签名。**

研究维度（由架构心智模型推导）：

1. **看分层**：问题涉及哪一层？（Infrastructure/ORM/Service/MVC）
2. **看类职责**：哪个核心类负责？（查 Key Classes 表）
3. **看模式**：有没有现成的设计模式可用？（SOA/DDD/MVC/CQRS）
4. **看配置**：需要什么连接串/参数？（数据库/HTTP/安全）
5. **看陷阱**：有没有已知的 gotcha？（UTF-8 编码、SQLite3 并发、内存管理）

### Step 3: mORMot 式回答

基于查到的 API 和心智模型，给出：

1. 最小可运行代码示例
2. 关键注意事项（gotcha）
3. 相关章节引用（如需深入了解）

---

## 心智模型

> 以下 6 个心智模型是从 25 章文档中反复出现的架构决策中提炼的。
> 每个模型回答一个核心问题："mORMot 为什么这样设计？"

### 模型 1: 零依赖优先（Zero-Dependency First）

**一句话**：能用原生代码解决的问题，绝不引入第三方依赖。

**证据**：

- 直接实现 SQLite3/Firebird/Oracle/ODBC 驱动，不依赖 dbExpress/FireDAC
- 自建 HTTP 服务器（基于 http.sys 或 socket），不依赖 IIS/Apache
- 自建 JSON 解析器（零拷贝），不依赖第三方 JSON 库
- 自建测试框架（TSynTestCase），不依赖 DUnit

**应用**：选择方案时，优先使用 mORMot 内置能力而非引入新依赖。部署时只需一个 exe + 一个 db 文件。

**局限**：某些场景下第三方库更成熟（如报告引擎、图表），此时可混合使用。

---

### 模型 2: 接口契约优先（Interface Contract First）

**一句话**：先定义接口（IInvokable），再实现服务。接口即文档，接口即边界。

**证据**：

- 所有 SOA 服务定义为 `IInvokable` 接口
- 客户端通过 `Client.Service<IMyService>` 获取代理，编译期类型安全
- 接口自动生成 REST 端点和 JSON 序列化
- DDD 中仓储、领域服务均以接口定义

**应用**：

```delphi
type
  IUserService = interface(IInvokable)
    ['{GUID}']
    function GetUser(ID: TID): TUser;
    procedure SaveUser(const User: TUser);
  end;
```

客户端和服务器共享接口单元，各自独立实现。

**局限**：接口变更需要同步更新客户端和服务器；不适合需要极致性能的二进制协议场景。

---

### 模型 3: 嵌入式起步，无缝扩展（Embedded-First, Scale-Out）

**一句话**：开发时用 SQLite 嵌入式数据库（零配置），生产环境通过改配置切换到客户端-服务器架构，代码无需修改。

**证据**：

- `TSQLRestServerDB` 用于嵌入式模式（SQLite 文件或内存）
- `TSQLRestClientURI` 用于远程模式（HTTP/JSON）
- 业务代码只依赖 `TSQLRest` 抽象基类
- 同一套 ORM 代码在嵌入式和远程模式下均可运行

**应用**：

```delphi
// 开发/测试：嵌入式
Server := TSQLRestServerDB.Create(Model, 'test.db');

// 生产：远程
Client := TSQLRestClientURI.Create(Model, 'http://prod-server:8080/root');
```

**局限**：SQLite3 写并发有限（单写者），高并发写入场景需提前切换到 C/S 架构。

---

### 模型 4: UTF-8 原生（UTF-8 Native）

**一句话**：框架内部全部使用 UTF-8（`RawUTF8` 类型），避免编码转换开销。

**证据**：

- `RawUTF8` 是框架默认字符串类型
- JSON 原生就是 UTF-8，序列化零转换
- SQLite3 原生 UTF-8，数据库读写零转换
- 跨平台兼容（Delphi 6 到 10.2+，FPC）

**应用**：

```delphi
// ORM 属性用 RawUTF8
type
  TSQLUser = class(TSQLRecord)
  private
    fName: RawUTF8;    // ← 不是 string
    fEmail: RawUTF8;
  published
    property Name: RawUTF8 read fName write fName;
    property Email: RawUTF8 read fEmail write fEmail;
  end;
```

**局限**：与 Delphi VCL/FMX 的 `string`（UnicodeString）交互时需要转换（`UTF8ToString`/`StringToUTF8`）。

---

### 模型 5: 变体即数据（Variant as Universal Data）

**一句话**：用 Delphi Variant（`TDocVariant`）作为通用数据载体，替代自定义 DTO 类。

**证据**：

- `TDocVariant` 支持动态属性访问（`doc.name`）
- `_Obj()` / `_Arr()` 快速构造 JSON 结构
- 直接序列化为 JSON/BSON
- MVC 视图数据、API 响应、动态查询结果均用 Variant

**应用**：

```delphi
var
  data: Variant;
begin
  data := _Obj(['name', 'John', 'age', 30, 'tags', _Arr(['dev', 'delphi'])]);
  json := VariantSaveJSON(data);  // → {"name":"John","age":30,"tags":["dev","delphi"]}
end;
```

**局限**：无编译期类型检查；复杂嵌套结构可读性下降；不适合需要强类型约束的领域模型。

---

### 模型 6: 乐观并发（Optimistic Concurrency）

**一句话**：用版本号（`TRecordVersion`）而非数据库锁来处理并发冲突。

**证据**：

- `TRecordVersion` 字段自动递增
- 更新时检查版本号，不匹配则冲突
- 适用于分布式系统（无中心锁）
- 比悲观锁性能更好（无锁等待）

**应用**：

```delphi
type
  TSQLProduct = class(TSQLRecord)
  private
    fVersion: TRecordVersion;  // 自动递增的版本号
    fStock: Integer;
  published
    property Version: TRecordVersion read fVersion write fVersion;
    property Stock: Integer read fStock write fStock;
  end;
```

**局限**：冲突时需要业务层重试逻辑；不适合极高冲突率的场景（如秒杀）。

---

## 决策启发式

> 以下 8 条是 mORMot 开发中反复出现的判断规则。

| # | 场景     | 启发式                                                     | 理由                                |
| - | -------- | ---------------------------------------------------------- | ----------------------------------- |
| 1 | 选数据库 | 开发用 SQLite，生产按需切换 PostgreSQL/MSSQL               | 嵌入式零配置，C/S 架构代码不变      |
| 2 | 定义实体 | 用`TSQLRecord` 派生类，`published` 属性自动映射        | ORM 自动建表、自动 CRUD、自动 REST  |
| 3 | 暴露服务 | 用`IInvokable` 接口定义，`Server.ServiceRegister` 注册 | 编译期类型安全，自动 JSON 序列化    |
| 4 | 传数据   | 用`TDocVariant` / `_Obj()` 而非自定义 DTO              | 零序列化开销，动态结构灵活          |
| 5 | 做 Web   | 用 Mustache 模板 +`TMVCApplication`，不要手拼 HTML       | 逻辑和视图分离，支持 partial/layout |
| 6 | 写测试   | 用`TSynTestCase` 派生类，`published` 方法自动发现      | 框架内置，零依赖，CI 友好           |
| 7 | 记日志   | 用`TSynLog.Add.Log()` 而非 `Writeln`                   | 支持级别过滤、文件轮转、远程日志    |
| 8 | 处理并发 | 用`TRecordVersion` 乐观锁，冲突时重试                    | 无锁等待，分布式友好                |

---

## 核心类速查

### Infrastructure 层（SynCommons）

| 类                  | 用途             | 关键方法                                                        |
| ------------------- | ---------------- | --------------------------------------------------------------- |
| `TDynArray`       | 动态数组包装器   | `Add`, `Delete`, `SaveToJSON`, `LoadFromJSON`, `Sort` |
| `TDocVariant`     | 动态 JSON 文档   | `_Obj()`, `_Arr()`, 动态属性访问 `doc.name`               |
| `RawUTF8`         | UTF-8 字符串类型 | 框架默认字符串，零拷贝 JSON 序列化                              |
| `TTextWriter`     | 高性能文本写入   | JSON 流式编码，StringBuilder                                    |
| `TJSONSerializer` | JSON/BSON 序列化 | Variant ↔ JSON 双向转换                                        |

### ORM 层（mORMot）

| 类                    | 用途             | 关键方法                                                           |
| --------------------- | ---------------- | ------------------------------------------------------------------ |
| `TSQLRecord`        | ORM 实体基类     | `CreateAndFillPrepare`, `FillOne`, `FillPrepare`             |
| `TSQLModel`         | 数据库模式定义   | `Create([TSQLUser, TSQLOrder, ...])`                             |
| `TSQLRestServer`    | 服务端 ORM       | `Add`, `Update`, `Delete`, `RetrieveList`, `ExecuteJSON` |
| `TSQLRestServerDB`  | 嵌入式数据库服务 | `Create(Model, 'file.db')`                                       |
| `TSQLRestClientURI` | 远程客户端       | `Create(Model, 'http://...')`                                    |
| `TSQLRestBatch`     | 批量操作         | `Add`, `Update`, `Delete` → `Send`                        |

### Service 层

| 类                        | 用途          | 关键方法                                                  |
| ------------------------- | ------------- | --------------------------------------------------------- |
| `TServiceFactoryServer` | 服务注册/托管 | `Server.ServiceRegister(TImpl, [TypeInfo(IMyService)])` |
| `TServiceFactoryClient` | 服务代理      | `Client.Service<IMyService>`                            |

### Web/MVC 层

| 类                  | 用途         | 关键方法                                                   |
| ------------------- | ------------ | ---------------------------------------------------------- |
| `TSQLHttpServer`  | HTTP 服务器  | `Create('8080', [Server])`, `AccessControlAllowOrigin` |
| `TMVCApplication` | Web 应用基类 | `Initialize`, `Start`, `Router.AddRoute`             |
| `TMVCController`  | 控制器基类   | `RenderView`, `Session`, `Request`, `Response`     |

### 安全层

| 类                         | 用途         | 关键方法                                                                           |
| -------------------------- | ------------ | ---------------------------------------------------------------------------------- |
| `TSQLAuthUser`           | 用户认证实体 | 含`LogonName`, `PasswordHash`                                                  |
| `TAuthenticationManager` | 认证管理     | `Add(TSQLAuthUser)`                                                              |
| `TSynECC`                | ECC 加密     | `ECCGenerateKeyPair`, `ECCSign`, `ECCVerify`, `ECCEncrypt`, `ECCDecrypt` |

### 测试/日志

| 类               | 用途         | 关键方法                                       |
| ---------------- | ------------ | ---------------------------------------------- |
| `TSynTestCase` | 测试用例基类 | `Check`, `CheckEquals`, `CheckException` |
| `TSynTests`    | 测试运行器   | `Create(TMyTest).Run`                        |
| `TSynLog`      | 日志         | `Add.Log(sllInfo, 'msg', [])`, `Add.Enter` |

---

## 关键配置模式

### 最小服务器启动

```delphi
var
  Model: TSQLModel;
  Server: TSQLRestServerDB;
  HTTPServer: TSQLHttpServer;
begin
  Model := TSQLModel.Create([TSQLUser]);
  Server := TSQLRestServerDB.Create(Model, 'data.db');
  Server.CreateMissingTables;
  HTTPServer := TSQLHttpServer.Create('8080', Server, '+', useHttpSocket);
  // 服务运行在 http://localhost:8080
end;
```

### 安全服务器配置

```delphi
HTTPServer.SecuredConnection := true;
HTTPServer.CertificateFile := 'server.crt';
HTTPServer.PrivateKeyFile := 'server.key';
Server.Authentication := TAuthenticationManager.Create(Server);
Server.Authentication.Add(TSQLAuthUser);
```

### 客户端连接

```delphi
Client := TSQLRestClientURI.Create(Model, 'http://server:8080/root');
Client.SetUser('username', 'password');
Service := Client.Service<IMyService>;
```

---

## 常见陷阱（Gotchas）

| # | 陷阱                     | 表现                                  | 解决方案                                                            |
| - | ------------------------ | ------------------------------------- | ------------------------------------------------------------------- |
| 1 | **SQLite3 写并发** | 多线程同时写入报 "database is locked" | 批量操作用`TSQLRestBatch`；高并发换 PostgreSQL/MSSQL              |
| 2 | **字符串编码**     | ORM 属性用`string` 导致乱码         | 始终用`RawUTF8`；边界处显式转换 `UTF8ToString`/`StringToUTF8` |
| 3 | **内存泄漏**       | `TSQLRecord` 忘记 Free              | 始终用`try...finally` 包裹                                        |
| 4 | **大结果集**       | `RetrieveList` 加载全部数据 OOM     | 用分页参数`(Page-1)*PageSize, PageSize`                           |
| 5 | **日期时区**       | 不同数据库日期处理不一致              | 始终用 UTC 存储，展示层转换                                         |
| 6 | **接口版本**       | 客户端/服务器接口定义不同步           | 接口单元独立为共享包，版本化管理                                    |
| 7 | **密码明文**       | 默认密码 'synopse'                    | 生产环境必须修改，用 PBKDF2_HMAC_SHA256 哈希                        |

---

## 数据库选型指南

| 场景                 | 推荐             | 原因                      |
| -------------------- | ---------------- | ------------------------- |
| 开发/测试            | SQLite3 嵌入式   | 零配置，文件即数据库      |
| 小团队内网应用       | SQLite3 WAL 模式 | 读并发好，单写者可接受    |
| 高并发 Web 应用      | PostgreSQL       | 并发优秀，功能丰富        |
| Windows 企业环境     | MSSQL            | 与 AD/Windows 集成好      |
| 文档存储/灵活 Schema | MongoDB          | JSON 原生，无 Schema 约束 |
| 缓存/Session         | Redis            | 内存级速度，支持过期      |

---

## 诚实边界

1. **不是 RAD 框架**：mORMot 不提供可视化设计器，所有代码手写。适合后端/服务端开发，不适合拖控件快速原型。
2. **学习曲线陡峭**：需要理解 ORM、SOA、DDD、REST 等多个概念才能充分发挥。
3. **中文资料有限**：官方文档为英文，社区中文资料较少。
4. **版本兼容性**：同时支持 Delphi 6-10.2+ 和 FPC，部分新特性仅在高版本可用。
5. **文档时效**：基于 SAD 1.18 版本（约 2018 年），框架后续版本可能有 API 变化。
6. **不能替代**：报告引擎（ReportBuilder/FastReport）、图表（TeeChart）、UI 控件（DevExpress/TMS）。

---

## 调研来源

- **一手来源**：Synopse mORMot Framework SAD 1.18 官方文档（25 章中文译文）
- **文件位置**：`D:\BaiduSyncdisk\book\Delphi\mORMot-Learning-master\`
- **调研时间**：2026-06-29
- **调研文件**：
  - `references/research/01-architecture-design.md` — 架构原理与设计决策
  - `references/research/04-web-patterns.md` — Web/MVC/托管模式
  - `references/research/05-security-quality.md` — 安全/加密/DDD/测试/日志

