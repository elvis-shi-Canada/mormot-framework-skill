# mORMot 框架客户端-服务端架构研究总结

## 1. 客户端-服务端进程模型：通信架构、进程模式

### 通信架构

mORMot框架提供了多种通信层，既可独立使用，也可在客户端-服务端模型中使用：

#### 支持的通信协议

1. **快速进程内访问**（In-Process）：使用公共库的可执行文件内部直接访问，速度最快（****）
2. **Windows消息**（Windows Messages）：仅本地同一计算机上使用，小内容传输快速（***）
3. **命名管道**（Named Pipes）：用于本地运行的Windows服务和其他客户端实例之间（**）
4. **基于TCP/IP的HTTP/1.1远程访问**：用于远程并发访问，伸缩性最佳（***）

#### 通信协议对比表

| 特性 | 进程通信 | Windows消息 | 命名管道 | HTTP |
|------|---------|------------|---------|-----|
| 单元 | mORMot.pas | mORMot.pas | mORMot.pas | mORMotHttpServer.pas<br>mORMotHttpClient.pas |
| 速度 | **** | *** | ** | * |
| 伸缩性 | **** | * | * | *** |
| 主机托管 | 进程内 | 本地 | 本地 | 远程 |
| 协议 | 方法调用 | WM_COPYDATA | \\.\pipe\mORMot_ | 标准 |
| 数据格式 | JSON | JSON | JSON | JSON |
| 运行为服务 | 独立应用 | 无需 | 是的 | 是的 |

**重要特性**：
- 同一个TSQLRestServer实例可以通过多种协议同时公开
- HTTP服务器基于http.sys，可支持50,000个并发连接
- 可根据速度要求选择不同协议（HTTP用于远程，命名管道用于本地快速访问）

### 类层次结构

#### TSQLRest类层次

所有ORM操作都从抽象的TSQLRest类实现，分为两个主要分支：

1. **服务端类**（TSQLRestServer分支）
2. **客户端类**（TSQLRestClientURI分支）

#### 服务端类

可用的服务端类：

- **TSQLRestServer** - 抽象基类
- **TSQLRestServerDB** - 主要服务端类型，基于SQLite3引擎
- **TSQLRestServerFullMemory** - 基于内存引擎，支持基本CRUD功能
- **TSQLRestServerRemoteDB** - 使用内部TSQLRestClient实例处理ORM操作的代理架构

#### 存储类（TSQLRestStorage子类）

用于在非SQL后端存储数据：

- **TSQLRestStorageExternal** - 映射外部数据库表
- **TSQLRestStorageInMemory** - 存储在TObjectList中
- **TSQLRestStorageRemote** - 重定向CRUD操作到外部TSQLRest实例
- **TSQLRestStorageMongoDB** - 连接MongoDB服务器，存储为NoSQL文档集合

#### 客户端类

实现RESTful访问的客户端类：

- **TSQLRestClientURI** - 抽象客户端基类
- **TSQLHttpClient** - HTTP协议客户端
- **TSQLRestClientURINamedPipe** - 命名管道客户端
- **TSQLRestClientURIMessage** - Windows消息客户端
- **TSQLRestClientURIDll** - DLL客户端

## 2. 客户端-服务端 ORM：跨边界 ORM 操作、数据同步

### ORM操作的统一性

CRUD操作可以在数据库级别直接执行，也可以通过TSQLRest抽象类中定义的相同方法远程执行。这种特性提供了以下优势：

1. **无需部署数据库客户端库** - 标准IP网络连接即可
2. **客户端保持独立** - 无需安装步骤，但具有本地富客户端全部功能
3. **持久性抽象** - 客户端无需关心数据如何存储（SQLite3、内存、外部数据库）
4. **运行时协议切换** - 只需更改类类型即可从本地切换到远程访问
5. **n层架构优化** - 实现缓存、安全性等优化

### 本地与远程ORM架构

#### 远程客户端-服务端RESTful架构

\\\
Client → HTTP/1.1 POST/Add → TSQLRestServer → SQLite3 Engine
Client ← JSON Response ← Server
\\\

#### 独立应用架构（TSQLRestClientDB）

\\\
Standalone Application
├── TSQLRestClientDB (嵌入服务端)
└── TSQLRestServerDB (嵌入SQLite3引擎)
\\\

**关键特性**：
- 同一可执行文件可作为服务端、独立应用、客户端应用程序启动
- 仅通过初始化TSQLRest类实例来决定运行模式
- 在IDE中运行项目的服务端和客户端进行调试

### 虚拟表与外部数据库

使用虚拟表时，客户端代码保持不变，仅需服务端根据外部数据库配置进行修改：

#### 虚拟表调用流程

\\\
Client RESTful Request
    ↓
TSQLRestServer
    ↓
TSQLRestStorageExternal
    ↓
External Database (Oracle/Firebird/PostgreSQL/MySQL等)
\\\

### 批次序列处理（Batch Operations）

#### 批次处理的优势

**问题**：在慢速网络（如Internet）上进行多次单独调用会导致累积延迟
- 单次请求往返：100ms
- 1000条记录：100 * 1000ms = 100秒

**解决方案**：批次序列将多个数据库修改语句重新组合为单次远程调用

#### 批次处理API

\\\pascal
// 启动批次序列
Client.BatchStart(TSQLRecordPeople, 1000);

// 添加记录
for i := 0 to 1000 do
begin
  V.FirstName := RandomUTF8(10);
  V.YearOfBirth := i + 1000;
  Client.BatchAdd(V, true);
end;

// 发送批次到服务器
Client.BatchSend(Results);
\\\

#### 批次处理的JSON传输格式

\\\json
{
  \
People\: [
    \DELETE\, 2, \DELETE\, 13, \DELETE\, 24,
    \PUT\, {
      \RowID\: 3,
      \FirstName\: \Sergei1\,
      \LastName\: \Rachmaninoff\,
      \YearOfBirth\: 1800
    },
    \POST\, {
      \FirstName\: \test\,
      \LastName\: \New\,
      \YearOfBirth\: 1000
    }
  ]
}
\\\

#### 工作单元模式

使用TSQLRestBatch类实现并发批次处理：

\\\pascal
var Batch: TSQLRestBatch;
    IDs: TIntegerDynArray;
begin
  Batch := TSQLRestBatch.Create(Server, TSQLRecordTest, 30);
  try
    for i := 10000 to 10099 do
    begin
      R.Int := i;
      R.Test := Int32ToUTF8(i);
      Batch.Add(R, true);
    end;
    Server.BatchSend(Batch, IDs);
  finally
    Batch.Free;
  end;
end;
\\\

### CRUD缓存机制

#### 缓存架构

- **客户端缓存**：优先检查本地内存缓存，减少网络请求
- **服务端缓存**：从内存缓存检索记录，避免数据库访问

#### 缓存配置

\\\pascal
// 缓存整个表
Client.Cache.SetCache(TSQLRecordPeople);
TestOne;
Client.Cache.Clear; // 重置缓存

// 缓存单个记录
Client.Cache.SetCache(Rec);

// 服务端缓存
Database.Cache.SetCache(TSQLRecordPeople);
\\\

#### 缓存策略

- 适合缓存的数据：很少变化、多客户端并发访问的数据
- 不适合缓存的数据：可能破坏相关数据的全局货币余额等
- 并发控制：使用\悲观\并发控制，依赖显式锁

## 3. 服务器端 SQL/ORM：服务端查询处理、SQL 执行

### 性能优化策略

#### 优化步骤

1. **应用分析** - 使用TSynLog类识别瓶颈
2. **客户端缓存** - 调整ORM客户端缓存提升性能
3. **业务逻辑服务化** - 将业务逻辑处理迁移到服务端
4. **ORM完整赋能** - 批次序列、数组绑定、优化SQL插入

#### 存储过程的替代方案

mORMot提供了比传统存储过程更优秀的解决方案：

**存储过程的缺点**：
- 业务逻辑与数据方案耦合
- 调试困难，远离应用程序
- 部署复杂，需同步应用程序和数据库服务器
- 与特定数据库引擎绑定
- 占用数据库服务器硬件资源
- 参数传递效率低下
- 违反接口隔离原则
- 单元测试困难

#### 自定义SQL函数

SQLite3引擎支持自定义SQL函数（UDF）：

**框架预定义的函数**：
- Rank - FTS搜索页面排名
- Concat - 快速字符串连接
- Soundex/SoundexFR/SoundexES - 计算英语/法语/西班牙语语音值
- IntegerDynArrayContains等 - 在BLOB列中搜索动态数组

**实现自定义SQL函数**：

\\\pascal
// 函数实现
procedure InternalSQLFunctionCharIndex(
  Context: TSQLite3FunctionContext; argc: integer; 
  var argv: TSQLite3ValueArray); cdecl;
var StartPos: integer;
begin
  case argc of
    2: StartPos := 1;
    3: begin
      StartPos := sqlite3.value_int64(argv[2]);
      if StartPos <= 0 then
        StartPos := 1;
    end;
    else
    begin
      ErrorWrongNumberOfArgs(Context);
      exit;
    end;
  end;
  
  if (sqlite3.value_type(argv[0]) = SQLITE_NULL) or
     (sqlite3.value_type(argv[1]) = SQLITE_NULL) then
    sqlite3.result_int64(Context, 0)
  else
    sqlite3.result_int64(Context, SynCommons.PosEx(
      sqlite3.value_text(argv[0]), 
      sqlite3.value_text(argv[1]), 
      StartPos));
end;

// 注册函数
sqlite3.create_function_v2(Demo.DB, 'CharIndex', 2, SQLITE_ANY, 
  nil, InternalSQLFunctionCharIndex, nil, nil, nil);
sqlite3.create_function_v2(Demo.DB, 'CharIndex', 3, SQLITE_ANY, 
  nil, InternalSQLFunctionCharIndex, nil, nil, nil);
\\\

#### 批量操作优化

**数组绑定**（Array DML）：
- 支持的库：SynDBOracle, SynDBZeos, SynDBFireDAC
- 性能提升：从每秒400-500行提升到每秒70,000行
- 适用于：Oracle, MS SQL, Firebird, DB2, MySQL等

**多条INSERT语句**：
- SQL-92标准语法：INSERT INTO ... VALUES (...), (...), ...
- Oracle语法：INSERT ALL ... SELECT * FROM DUAL;
- Firebird语法：EXECUTE BLOCK ... END

### 服务端服务

#### 服务实现方式

1. **RESTful URI访问** - 通过TSQLRecord派生类
2. **发布方法服务** - 在服务器中实现发布方法
3. **接口服务** - 定义Delphi接口，无缝运行

#### SOA架构优势

- 不依赖存储过程，保持数据库独立性
- 使用纯面向对象代码，易于调试和维护
- 批次序列具有存储过程的速度优势

## 4. 基于方法的服务：方法暴露为服务、参数传递

### 服务端发布服务

#### 定义服务方法

\\\pascal
type
  TSQLRestServerTest = class(TSQLRestServerFullMemory)
    published
      procedure Sum(Ctxt: TSQLRestServerURIContext);
  end;

procedure TSQLRestServerTest.Sum(Ctxt: TSQLRestServerURIContext);
begin
  Ctxt.Results([Ctxt.InputDouble['a'] + Ctxt.InputDouble['b']]);
end;
\\\

**方法签名要求**：
- 必须是published方法
- 方法名作为URI编码（如/ModelRoot/Sum）
- 参数必须与TSQLRestServerCallBack原型相同（单个Ctxt参数）
- 实现必须是线程安全的

#### 参数访问

**便捷访问方式**：
- Ctxt['a'] - 通过variant转换
- Ctxt.InputInt['a'] - 整数参数
- Ctxt.InputDouble['a'] - 双精度参数
- Ctxt.InputUTF8['a'] - UTF8字符串参数
- Ctxt.Input['a'] - 通用参数

**安全参数访问**（避免异常）：
- Ctxt.InputExists['a'] - 检查参数是否存在
- Ctxt.InputDoubleOrVoid['a'] - 不引发异常，返回空值

#### 高级参数解析

\\\pascal
procedure TSQLRestServerTest.Sum(Ctxt: TSQLRestServerURIContext);
var a, b: double;
begin
  if UrlDecodeNeedParameters(Ctxt.Parameters, 'A,B') then
  begin
    while Ctxt.Parameters <> nil do
    begin
      UrlDecodeDouble(Ctxt.Parameters, 'A=', a);
      UrlDecodeDouble(Ctxt.Parameters, 'B=', b, @Ctxt.Parameters);
    end;
    Ctxt.Results([a + b]);
  end
  else
    Ctxt.Error('Missing Parameter');
end;
\\\

### 客户端调用服务

#### 基本调用

\\\pascal
function Sum(aClient: TSQLRestClientURI; a, b: double): double;
var err: integer;
begin
  val(aClient.CallBackGetResult('sum', ['a', a, 'b', b]), Result, err);
end;
\\\

#### 专用客户端类

\\\pascal
type
  TMyClient = class(TSQLHttpClient)
    function Sum(a, b: double): double;
  end;

function TMyClient.Sum(a, b: double): double;
var err: integer;
begin
  val(CallBackGetResult('sum', ['a', a, b', b]), Result, err);
end;
\\\

#### 对象参数传递

\\\pascal
function TMyClient.SumMyObject(a, b: TMyObject): double;
var err: integer;
begin
  val(CallBackGetResult('summyobject', ['a', a, 'b', b]), Result, err);
end;
\\\

### 返回处理

#### JSON结果

\\\pascal
Ctxt.Results([a + b]);  // 返回 {\Result\: 7.32}
Ctxt.Results(['One', 'two']); // 返回 {\Result\: [\One\, \two\]}
\\\

#### 非JSON内容

\\\pascal
// 返回纯文本
procedure TSQLRestServer.Timestamp(Ctxt: TSQLRestServerURIContext);
begin
  Ctxt.Returns(Int64ToUtf8(ServerTimestamp), HTTP_SUCCESS, TEXT_CONTENT_TYPE_HEADER);
end;

// 返回二进制文件
procedure TSQLRestServer.GetFile(Ctxt: TSQLRestServerURIContext);
var fileName: TFileName;
    content: RawByteString;
    contentType: RawUTF8;
begin
  fileName := 'c:\data\' + ExtractFileName(Ctxt['filename']);
  content := StringFromFile(fileName);
  if content = '' then
    Ctxt.Error('', HTTP_NOTFOUND)
  else
    Ctxt.Returns(content, HTTP_SUCCESS, HEADER_CONTENT_TYPE +
      GetMimeContentType(pointer(content), Length(content), fileName));
end;
\\\

### 上下文访问

#### RESTful URI信息

\\\pascal
// 获取表和记录ID
if (Ctxt.Table = TSQLRecordPeople) and (Ctxt.TableID > 0) then
  // 处理特定记录

// 会话信息
SessionUser := Ctxt.SessionUser;
SessionGroup := Ctxt.SessionGroup;

// HTTP头信息
aRemoteIP := FindIniNameValue(pointer(Ctxt.Call.InHead), 'REMOTEIP: ');
aUserAgent := FindIniNameValue(pointer(Ctxt.Call.InHead), 'USER-AGENT: ');
\\\

### 错误处理

\\\pascal
procedure TSQLRestServer.Batch(Ctxt: TSQLRestServerURIContext);
begin
  if (Ctxt.Method = mPUT) and RunBatch(nil, nil, Ctxt) then
    Ctxt.Success
  else
    Ctxt.Error;
end;

// 自定义错误消息
Ctxt.Error('Missing Parameter', HTTP_NOTFOUND);
// 返回 {\ErrorCode\: 404, \ErrorText\: \Missing
Parameter\}
\\\

## 5. 接口：IInvokable、服务契约、SOA 模式

### Delphi接口基础

#### 接口声明

\\\pascal
type
  ICalculator = interface(IInvokable)
    ['{9A60C8ED-CEB2-4E09-87D4-4A16F496E5FE}']
    /// add two signed 32-bit integers
    function Add(n1, n2: integer): integer;
  end;
\\\

**接口特性**：
- 使用'I'开头的命名约定（与'T'打头的类区分）
- 没有可见性关键字，所有方法都是公开的
- 没有字段，只有方法
- 必须包含GUID（唯一标识符）
- 可包含属性（必须重定向到getter/setter方法）

#### 接口实现

\\\pascal
type
  TServiceCalculator = class(TInterfacedObject, ICalculator)
  protected
    fBulk: string;
  public
    function Add(n1, n2: integer): integer;
    procedure SetBulk(const aValue: string);
  end;

function TServiceCalculator.Add(n1, n2: integer): integer;
begin
  result := n1 + n2;
end;
\\\

#### 接口使用

\\\pascal
function MyAdd(a, b: integer): integer;
var Calculator: ICalculator;
begin
  Calculator := TServiceCalculator.Create;
  result := Calculator.Add(a, b);
  // 无需try...finally，接口自动管理内存
end;
\\\

**接口优势**：
- 引用计数自动内存管理
- 编译器自动生成try...finally块
- 性能成本可忽略不计（与调用虚拟方法相同）

### mORMot接口服务

#### SOA模式应用

mORMot能够在客户端和服务端使用相同的接口定义：

\\\pascal
// 接口契约
type
  ICalculator = interface(IInvokable)
    ['{9A60C8ED-CEB2-4E09-87D4-4A16F496E5FE}']
    function Add(n1, n2: integer): integer;
  end;

// 服务端实现
type
  TServiceCalculator = class(TInterfacedObject, ICalculator)
    function Add(n1, n2: integer): integer;
  end;

// 客户端调用
var Calculator: ICalculator;
begin
  Calculator := TServiceCalculator.Create;  // 本地调用
  // 或远程调用：Calculator := Service calculator := GetCalculator;
  result := Calculator.Add(a, b);
end;
\\\

#### SOA优势

1. **服务端执行** - 业务逻辑在服务器端处理
2. **类型安全** - 编译时检查接口契约
3. **跨平台** - 客户端可跨平台使用（移动端、AJAX）
4. **契约优先设计** - 接口定义服务契约

## 6. 通信协议：HTTP/WebSocket/命名管道/进程内

### HTTP协议

#### HTTP服务器特性

- 基于http.sys内核模式服务器
- 支持高并发（50,000+连接）
- 支持HTTPS/TLS加密
- 支持WebSockets（实时双向通信）
- 支持压缩（SynLZ算法）

#### HTTP客户端

\\\pascal
Client := TSQLHttpClient.Create('1.2.3.4', '8888', Model, false);
\\\

### 命名管道

#### 特点

- 本地高性能通信
- 用于Windows服务与客户端之间
- 协议格式：\\.\pipe\mORMot_*

#### 实现

\\\pascal
Client := TSQLRestClientURINamedPipe.Create('MyPipeName', Model);
Server := TSQLRestServerNamedPipe.Create('MyPipeName', ServerInstance);
\\\

### Windows消息

#### 特点

- 最快的本地通信方式（小内容）
- 使用WM_COPYDATA消息
- 仅适用于本地同一计算机

#### 实现

\\\pascal
Client := TSQLRestClientURIMessage.Create('MyMessageID', Model);
Server := TSQLRestServerMessage.Create('MyMessageID', ServerInstance);
\\\

### 进程内通信

#### 特点

- 无网络开销，直接方法调用
- 速度最快（****）
- 用于独立应用或测试

#### 实现

\\\pascal
// 直接访问
Server := TSQLRestServerDB.Create(Model, 'mydatabase.db');
\\\

## 7. 线程模型和并发模式

### 线程安全性

#### 服务端回调方法

- 所有回调方法必须是线程安全的
- TSQLRestServer.URI方法期望回调能够处理自身的线程安全性
- 资源锁定应在最小代码级别进行

#### 实例化模式

服务实例可以配置为不同的实例化模式：

1. **sicPerClient** - 每个客户端一个实例
2. **sicPerSession** - 每个会话一个实例
3. **sicShared** - 共享单个实例
4. **sicSingle** - 单例模式
5. **sicClientDriven** - 客户端驱动

#### 共享实例优化

\\\pascal
// 使用sicShared模式缓存数据
Service := TMyService.Create(sicShared);
// 下次请求直接从内存检索，无需从数据库加载
\\\

### 并发控制

#### 悲显式锁

使用临界区、互斥锁或TMonitor保护共享资源：

\\\pascal
type TMyService = class(TInterfacedObject, IMyService)
  protected
    fLock: TCriticalSection;
  public
    function GetCachedValue: integer;
  end;

function TMyService.GetCachedValue: integer;
begin
  fLock.Enter;
  try
    result := fCachedValue;
  finally
    fLock.Leave;
  end;
end;
\\\

#### 事务支持

\\\pascal
// 批次操作中的事务
Client.BatchStart(TSQLRecordPeople, 1000);  // 每1000行一个事务
try
  // 添加、更新、删除操作
  Client.BatchSend(Results);
finally
  // 事务自动提交或回滚
end;
\\\

### 性能优化

#### 连接池

- HTTP客户端支持连接池
- 数据库连接池减少连接建立开销

#### 异步操作

- 支持异步方法调用
- 减少线程阻塞

## 8. 代码示例

### 完整的客户端-服务端示例

#### 服务端代码

\\\pascal
program ServerProject;

{\ CONSOLE}

uses
  SysUtils,
  SynCommons,
  SynSQLite3,
  mORMot,
  mORMotSQLite3,
  mORMotHttpServer;

type
  TSQLRecordPeople = class(TSQLRecord)
  private
    fFirstName: RawUTF8;
    fLastName: RawUTF8;
    fYearOfBirth: integer;
    fYearOfDeath: integer;
  published
    property FirstName: RawUTF8 read fFirstName write fFirstName;
    property LastName: RawUTF8 read fLastName write fLastName;
    property YearOfBirth: integer read fYearOfBirth write fYearOfBirth;
    property YearOfDeath: integer read fYearOfDeath write fYearOfDeath;
  end;

  TSQLRestServerTest = class(TSQLRestServerDB)
  public
    procedure Sum(Ctxt: TSQLRestServerURIContext);
  end;

procedure TSQLRestServerTest.Sum(Ctxt: TSQLRestServerURIContext);
begin
  Ctxt.Results([Ctxt.InputDouble['a'] + Ctxt.InputDouble['b']]);
end;

var
  Model: TSQLModel;
  Server: TSQLRestServerTest;
  HttpServer: TSQLHttpServer;
begin
  // 创建数据模型
  Model := TSQLModel.Create([TSQLRecordPeople], 'root');
  
  // 创建服务器
  Server := TSQLRestServerTest.Create(Model, 'test.db');
  
  // 创建HTTP服务器
  HttpServer := TSQLHttpServer.Create(Server, '8888');
  try
    WriteLn('Server started on http://localhost:8888');
    ReadLn;
  finally
    HttpServer.Free;
    Server.Free;
    Model.Free;
  end;
end.
\\\

#### 客户端代码

\\\pascal
program ClientProject;

{\ CONSOLE}

uses
  SysUtils,
  SynCommons,
  mORMot,
  mORMotHttpClient;

var
  Model: TSQLModel;
  Client: TSQLHttpClient;
  Person: TSQLRecordPeople;
  SumResult: double;
begin
  // 创建数据模型
  Model := TSQLModel.Create([TSQLRecordPeople], 'root');
  
  // 创建HTTP客户端
  Client := TSQLHttpClient.Create('127.0.0.1', '8888', Model, false);
  try
    // 测试服务方法
    SumResult := Client.CallBackGetResult('sum', 
      ['a', 3.12, 'b', 4.2], SumResult);
    WriteLn('Sum result: ', SumResult: 0:2);
    
    // ORM操作 - 添加记录
    Person := TSQLRecordPeople.Create;
    try
      Person.FirstName := 'John';
      Person.LastName := 'Doe';
      Person.YearOfBirth := 1990;
      Client.Add(Person, true);
      WriteLn('Added person with ID: ', Person.ID);
    finally
      Person.Free;
    end;
    
    // 批次操作
    Client.BatchStart(TSQLRecordPeople, 100);
    try
      for i := 1 to 100 do
      begin
        Person := TSQLRecordPeople.Create;
        try
          Person.FirstName := 'Person' + IntToStr(i);
          Person.LastName := 'Test';
          Person.YearOfBirth := 2000 + i;
          Client.BatchAdd(Person, true);
        finally
          Person.Free;
        end;
      end;
      Client.BatchSend;
      WriteLn('Batch insert completed');
    finally
      Client.BatchAbort;
    end;
    
  finally
    Client.Free;
    Model.Free;
  end;
end.
\\\

### 接口服务示例

#### 接口定义

\\\pascal
type
  IMyService = interface(IInvokable)
    ['{A1B2C3D4-E5F6-7890-ABCD-EF1234567890}']
    function GetData(aID: integer): RawUTF8;
    procedure UpdateData(aID: integer; const aData: RawUTF8);
    function Sum(a, b: double): double;
  end;
\\\

#### 服务端实现

\\\pascal
type
  TMyService = class(TInterfacedObject, IMyService)
  protected
    fServer: TSQLRest;
  public
    constructor Create(aServer: TSQLRest);
    function GetData(aID: integer): RawUTF8;
    procedure UpdateData(aID: integer; const aData: RawUTF8);
    function Sum(a, b: double): double;
  end;

constructor TMyService.Create(aServer: TSQLRest);
begin
  inherited Create;
  fServer := aServer;
end;

function TMyService.GetData(aID: integer): RawUTF8;
var
  Data: TSQLRecord;
begin
  Data := TSQLRecord.Create(fServer, 'SampleTable', aID);
  try
    result := Data.GetFieldValue('Data');
  finally
    Data.Free;
  end;
end;

procedure TMyService.UpdateData(aID: integer; const aData: RawUTF8);
var
  Data: TSQLRecord;
begin
  Data := TSQLRecord.Create(fServer, 'SampleTable', aID);
  try
    Data.SetFieldValue('Data', aData);
    fServer.Update(Data);
  finally
    Data.Free;
  end;
end;

function TMyService.Sum(a, b: double): double;
begin
  result := a + b;
end;
\\\

#### 服务注册

\\\pascal
var
  MyService: IMyService;
begin
  MyService := TMyService.Create(Server);
  Server.ServiceRegister(MyService, [sicPerClient]);
  // 或
  Server.ServiceRegister(TMyService, [sicShared]);
end;
\\\

#### 客户端调用

\\\pascal
var
  Service: IMyService;
  Data: RawUTF8;
  SumResult: double;
begin
  // 获取接口
  Service := (Client as IServiceFactory).Get('MyService') as IMyService;
  
  // 调用方法
  Data := Service.GetData(1);
  Service.UpdateData(1, 'New Data');
  SumResult := Service.Sum(3.12, 4.2);
end;
\\\

### 批次操作完整示例

\\\pascal
procedure BatchInsertDemo;
var
  Results: TIDDynArray;
  i: integer;
  People: TSQLRecordPeople;
begin
  // 启动批次（每1000行一个事务）
  Client.BatchStart(TSQLRecordPeople, 1000);
  try
    // 添加1000条记录
    for i := 1 to 1000 do
    begin
      People := TSQLRecordPeople.Create;
      try
        People.FirstName := 'FirstName' + IntToStr(i);
        People.LastName := 'LastName' + IntToStr(i);
        People.YearOfBirth := 2000 + i;
        Client.BatchAdd(People, true);
      finally
        People.Free;
      end;
    end;
    
    // 更新100条记录
    People := TSQLRecordPeople.Create;
    try
      People.FillPrepare(Client, 'YearOfBirth>2010', 'RowID,YearOfBirth');
      while People.FillOne do
      begin
        People.YearOfBirth := People.YearOfBirth + 1;
        Client.BatchUpdate(People);
      end;
    finally
      People.Free;
    end;
    
    // 删除50条记录
    for i := 1 to 50 do
      Client.BatchDelete(i + 1000);
    
    // 发送批次
    if Client.BatchSend(Results) = HTTP_SUCCESS then
      WriteLn('Batch completed successfully')
    else
      WriteLn('Batch failed');
      
  finally
    Client.BatchAbort;
  end;
end;
\\\

### 自定义SQL函数示例

\\\pascal
// 注册自定义函数
procedure RegisterCustomSQLFunctions(DB: TSQLDatabase);
begin
  // 注册动态数组搜索函数
  DB.RegisterSQLFunction(TypeInfo(TIntegerDynArray), 
    SortDynArrayInteger, 'MyIntegerDynArrayContains');
  
  // 注册CharIndex函数
  DB.RegisterSQLFunction(InternalSQLFunctionCharIndex, 2, 'CharIndex');
  DB.RegisterSQLFunction(InternalSQLFunctionCharIndex, 3, 'CharIndex');
end;

// 使用自定义函数
procedure UseCustomFunction;
var
  Query: ISQLDBRows;
  k: integer;
  IDs: TIntegerDynArray;
begin
  k := 42;
  // 使用自定义函数在BLOB中搜索
  Query := Client.OneFieldValues(TSQLRecordPeopleArray, 'ID',
    FormatUTF8('MyIntegerDynArrayContains(Ints,?(%):)', 
      [BinToBase64WithMagic(@k, sizeof(k))]), IDs);
end;
\\\

### 错误处理示例

\\\pascal
procedure SafeServiceCall(Ctxt: TSQLRestServerURIContext);
var
  a, b: double;
begin
  try
    // 检查必需参数
    if not Ctxt.InputExists['a'] or not Ctxt.InputExists['b'] then
    begin
      Ctxt.Error('Missing required parameters: a and b', HTTP_BADREQUEST);
      exit;
    end;
    
    // 参数验证
    a := Ctxt.InputDouble['a'];
    b := Ctxt.InputDouble['b'];
    
    // 业务逻辑
    if (a < 0) or (b < 0) then
    begin
      Ctxt.Error('Parameters must be positive', HTTP_BADREQUEST);
      exit;
    end;
    
    // 返回结果
    Ctxt.Results([a + b]);
    
  except
    on E: Exception do
    begin
      Ctxt.Error('Internal error: ' + E.Message, HTTP_SERVERERROR);
      // 记录错误日志
      if Assigned(OnLogError) then
        OnLogError(E);
    end;
  end;
end;
\\\

---

## 总结

mORMot框架提供了一个完整的客户端-服务端架构解决方案，具有以下核心优势：

1. **协议无关性** - 支持HTTP、命名管道、Windows消息、进程内等多种通信方式
2. **统一ORM接口** - 本地和远程使用相同的API，轻松切换协议
3. **高性能批量操作** - 批次序列、数组绑定、优化SQL插入显著提升性能
4. **灵活的服务模型** - 支持RESTful ORM、方法服务、接口服务等多种服务实现方式
5. **完整的并发控制** - 提供事务支持、缓存机制、线程安全保障
6. **SOLID原则支持** - 通过接口实现单一职责、开放封闭、依赖倒置等设计原则

框架的设计理念是\优先做正确的事，然后加快速度\，通过合理的架构设计和优化技术，在不牺牲代码可维护性的前提下实现高性能的客户端-服务端应用。
