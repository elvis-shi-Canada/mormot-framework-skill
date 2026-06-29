# mORMot框架：ORM与数据库层深度研究

## 1. 日常 ORM 操作：CRUD 模式、批量操作、事务、CQRS

### 1.1 ORM的核心优势

mORMot框架的ORM设计相比传统SQL具有显著优势：

**开发便利性**
- 无需担心字段顺序和名称，IDE提供字段补全功能
- ORM代码比SQL可读性强，避免语法切换
- 重命名表或字段时，只需修改类定义，IDE自动重构
- 添加新字段时，框架自动在数据库模式中创建

**代码质量保证**
- 强类型检查在编译时完成，避免运行时异常
- 避免字段类型不匹配和类型分配错误
- 在类定义中创建键索引和外键检查
- 支持在Delphi代码中编写触发器和存储过程

### 1.2 CRUD操作示例

**错误的做法（直接使用SQL）**
`delphi
DrivesModel := CreateDrivesModel();
GlobalClient := TSQLRestClientDB.Create(DrivesModel, CreateDrivesModel(), 'drives.sqlite', TSQLRestServerDB);
TSQLRestClientDB(GlobalClient).Server.DB.Execute(
  'CREATE TABLE IF NOT EXISTS drives '
  '(id INTEGER PRIMARY KEY, drive TEXT NOT NULL UNIQUE COLLATE NOCASE);');
for X := 'A' to 'Z' do
begin
  TSQLRestClientDB(GlobalClient).Server.DB.Execute(
    'INSERT OR IGNORE INTO drives (drive) VALUES ("' + StringToUTF8(X) + ':")');
end;
`

**正确的ORM实现**
`delphi
DrivesModel := TSQLModel.Create([TDrives], 'root');
GlobalClient := TMyClient.Create(DrivesModel, nil, 'drives.sqlite', TSQLRestServerDB);
GlobalClient.CreateMissingTables(0);
if GlobalClient.TableRowCount(TDrives)=0 then
begin
  D := TDrives.Create;
  try
    for X := 'A' to 'Z' do
    begin
      D.Drive := X;
      GlobalClient.Add(D,true);
    end;
  finally
    D.Free;
  end;
end;
`

### 1.3 数据查询模式

**使用TSQLTableJSON方式**
`delphi
procedure TMyClient.FillDrives(aList: TStrings);
var
  table: TSQLTableJSON;
  X, FieldIndex: Integer;
begin
  table := TSQLRestClientDB(GlobalClient).ExecuteList([TSQLDrives], 'SELECT * FROM drives');
  if (table <> nil) then
  try
    FieldIndex := table.FieldIndex('drive');
    if (FieldIndex >= 0) then
      for X := 1 to table.RowCount do
        Items.Add(UTF8ToString(table.GetU(X, FieldIndex)));
  finally
    table.Free;
  end;
end;
`

**使用CreateAndFillPrepare方式**
`delphi
procedure TMyClient.FillDrives(aList: TStrings);
begin
  aList.BeginUpdate;
  try
    aList.Clear;
    with TSQLDrives.CreateAndFillPrepare(GlobalClient,'') do
    try
      while FillOne do
        aList.Add(UTF8ToString(Drive));
    finally
      Free;
    end;
  finally
    aList.EndUpdate;
  end;
end;
`

**优化查询（仅检索需要的字段）**
`delphi
with TSQLDrives.CreateAndFillPrepare(GlobalClient,'','Drive') do
`

**最高效方式（直接填充TStrings）**
`delphi
procedure TMyClient.FillDrives(aList: TStrings);
begin
  GlobalClients.OneFieldValues(TSQLDrives,'drive','',aList);
end;
`

**带条件的查询**
`delphi
GlobalClients.OneFieldValues(TSQLDrives,'drive',
   'ID>=? AND ID<=?',[],[aFirstID,aLastID],aList);
`

### 1.4 ORM设计理念

**Objects不是表**
- 使用高级TSQLRecord类属性处理每行数据
- 避免创建主/从关系表，使用动态数组、TPersistent、TStrings或TCollection
- 配置数据使用单一表存储JSON格式

**Methods不是SQL**
- 所有CRUD操作通过ORM方法完成
- 框架自动处理SQL生成和执行
- 提供高级方法如CreateMissingTables、TableRowCount、Add等

**多层架构支持**
- 客户端拥有业务逻辑对象
- 服务端同时拥有业务逻辑和数据库对象
- 支持自定义SQLite3 SQL函数和存储过程

## 2. 数据库层架构：抽象层设计、连接管理、连接池

### 2.1 数据库层概述

mORMot框架采用SQLite3作为核心数据库引擎，但通过抽象层设计支持多种数据库后端：

**支持的数据库类型**
- 内存引擎（高性能，ACID支持）
- SQLite3引擎（嵌入式解决方案）
- 远程RDBMS（通过OleDB、ODBC、Zeos或Oracle连接）
- 任何TSQLRest实例（TSQLRestServer或远程TSQLRestClientHTTP）
- MongoDB数据库（真正的NoSQL和对象文档映射）

### 2.2 SQLite3核心增强

框架对SQLite3进行了深度优化和功能扩展：

**核心特性**
- 静态链接或动态加载sqlite3.dll
- 使用FastMM4内存管理器（性能提升近10倍）
- 可选AES256级别磁盘加密
- 通过ORM在Delphi源代码中定义数据库结构
- 记录级锁定（SQLite3原本仅支持文件级锁定）
- 支持C/S架构部署

**编译选项**
- ISO 8601格式处理日期/时间值
- 集成RTREE扩展支持大范围查询
- 包含FTS3/FTS4全文搜索引擎
- 使用最新API（sqlite3_prepare_v2）
- 额外排序规则（UTF-8、ISO 8601、Win1252等）
- 自定义SQL函数（Soundex、MOD、CONCAT等）
- 正则表达式查询（PCRE库）
- SQL语句参数准备自动化
- 结果缓存机制
- 用户身份验证处理
- 线程安全设计

### 2.3 虚拟表机制

通过SQLite3虚拟表机制实现跨数据库访问：

**核心优势**
- 外部数据库通过虚拟表作为本地SQLite3表访问
- 支持混合使用不同数据库引擎
- 在同一SQL语句中访问多个数据源
- 真正的对象持久化抽象

**支持的RDBMS**
- SQLite3、Oracle、Jet/MSAccess、MS SQL
- Firebird、DB2、PostgreSQL、MySQL、Informix、NexusDB

### 2.4 性能基准测试

在i7笔记本、SSD驱动器、Windows 7环境下的测试结果：

**性能表现**
- 纯Delphi内存引擎：每秒持久化57万个对象，检索87万个对象
- ORM缓存检索：每秒读取超过90万个对象
- Oracle高性能数据库：每秒写入70,000个对象，读取160,000个对象
- 其他数据库（DB2、MS SQL、PostgreSQL、MySQL）：性能适中，足以应对大多数应用场景

## 3. SQL 数据库支持：SQLite3/MSSQL/Oracle/PostgreSQL/MySQL 的连接串和配置

### 3.1 SynDB直接RDBMS访问

通过SynDB.pas单元实现统一的数据库访问接口：

**驱动支持**
- SQLite3：SynDBSQLite3.pas（直接访问）
- Oracle：SynDBOracle.pas（通过OCI）
- OleDB：SynOleDB.pas（MS SQL、Jet/MSAccess等）
- ODBC：SynDBODBC.pas（MS SQL、FireBird、MySQL、PostgreSQL等）
- ZeosLib：SynDBZeos.pas（多种数据库）
- DB.pas/TDataset：SynDBDataset.pas（NexusDB、DBExpress、FireDAC等）
- HTTP：SynDBRemote.pas（远程访问）

### 3.2 连接配置

**OleDB连接**
`delphi
// MS SQL Server
OleDBConnectionString := 'Provider=SQLOLEDB;Data Source=ServerName;Initial Catalog=DatabaseName;User ID=UserName;Password=Password;';

// MS Access
OleDBConnectionString := 'Provider=Microsoft.Jet.OLEDB.4.0;Data Source=C:\mydatabase.mdb;';
`

**ODBC连接**
`delphi
// MySQL
ODBCConnectionString := 'Driver={MySQL ODBC 5.3 Unicode Driver};Server=localhost;Database=mydb;User=root;Password=mypassword;Option=3;';

// PostgreSQL
ODBCConnectionString := 'Driver={PostgreSQL Unicode};Server=127.0.0.1;Port=5432;Database=mydb;Uid=postgres;Pwd=postgres;';
`

**Oracle连接（直接OCI）**
`delphi
OracleConnectionString := 'User Name=system;Password=manager;Database=ORCL;Home=OraHome11g;ServerDescription=ORACLE_SERVER;';
`

**ZeosLib连接**
`delphi
// MySQL
ZeosConnectionString := 'MySQL?HostName=localhost;Port=3306;Database=mydb;User=root;Password=mypassword;';

// PostgreSQL
ZeosConnectionString := 'PostgreSQL?HostName=127.0.0.1;Port=5432;Database=mydb;User=postgres;Password=postgres;';
`

### 3.3 数据库特性支持

**通用特性**
- 连接池管理
- 事务支持
- 参数化查询
- 批量操作
- 错误处理
- 连接重试机制

**高级特性**
- 数组绑定（高性能批量插入）
- 直接JSON导入/导出
- SQL多值插入
- 准备语句缓存
- 虚拟模式设计
- 减少临时内存分配

## 4. NoSQL 数据库支持：MongoDB/CouchDB/Redis 的配置和使用

### 4.1 NoSQL引擎支持

框架通过对象文档映射（ODM）支持多种NoSQL引擎：

**支持的NoSQL数据库**
- TObjectList：内存存储，具有JSON或二进制磁盘持久性
- MongoDB：排名第一的NoSQL数据库引擎

### 4.2 MongoDB集成

**两个层次的集成**
1. SynMongoDB.pas：直接底层访问MongoDB服务器
2. mORMotMongoDB.pas：与ORM紧密集成，实现ODM

**核心特性**
- 完整的BSON数据支持
- 文档、数组和自定义类型（ObjectID、date、binary、regex等）
- 客户端ID生成（TBSONObjectID）
- 高效的BSON流解析
- TBSONVariant自定义变体类型
- TDocVariant文档存储
- 批量插入模式
- 写关注级别控制

### 4.3 MongoDB连接

**基本连接**
`delphi
var
  Client: TMongoClient;
  DB: TMongoDatabase;
  serverTime: TDateTime;
  res: variant;
  errmsg: RawUTF8;
begin
  Client := TMongoClient.Create('localhost',27017);
  try
    DB := Client.Database['mydb'];
    writeln('Connecting to ',DB.Name);
    errmsg := DB.RunCommand('hostInfo',res);
    if errmsg<>'' then
      exit;
    serverTime := res.system.currentTime;
    writeln('Server time is ',DateTimeToStr(serverTime));
  finally
    Client.Free;
  end;
end;
`

**身份验证连接**
`delphi
Client := TMongoClient.Create('localhost',27017);
try
  DB := Client.OpenAuth('mydb','mongouser','mongopwd');
  // 支持SCRAM-SHA-1（MongoDB 3.x+）和MONGODB-CR（旧版本）
`

### 4.4 MongoDB文档操作

**插入文档**
`delphi
var
  Coll: TMongoCollection;
  doc: variant;
  i: integer;
begin
  Coll := DB.CollectionOrCreate[COLL_NAME];
  TDocVariant.New(doc);
  for i := 1 to 10 do
  begin
    doc.Clear;
    doc.Name := 'Name '+IntToStr(i+1);
    doc.Number := i;
    Coll.Save(doc);
    writeln('Inserted with _id=',doc._id);
  end;
end;
`

**批量插入**
`delphi
var
  docs: TVariantDynArray;
begin
  SetLength(docs,COLL_COUNT);
  for i := 0 to COLL_COUNT-1 do
  begin
    TDocVariant.New(docs[i]);
    docs[i]._id := ObjectID;
    docs[i].Name := 'Name '+IntToStr(i+1);
    docs[i].FirstName := 'FirstName '+IntToStr(i+COLL_COUNT);
    docs[i].Number := i;
  end;
  Coll.Insert(docs); // 批量插入，性能提升10倍
end;
`

**查询文档**
`delphi
// 查询单个文档
doc := Coll.FindOne(5);
writeln('Name: ',doc.Name);
writeln('Number: ',doc.Number);

// 查询多个文档
var docs: TVariantDynArray;
Coll.FindDocs(docs);
for i := 0 to high(docs) do
  writeln('Name: ',docs[i].Name,'  Number: ',docs[i].Number);

// JSON格式查询
var json: RawUTF8;
json := Coll.FindJSON(null,null);
writeln(json);
`

**高级查询**
`delphi
// 复杂查询
doc := Coll.FindDoc('{_id:?}',[5]);

// 结合条件查询
ds1.DataSet := ToDataSet(self,FindDocs('{name:?,age:{}}',['John',21],null));
`

## 5. JSON RESTful 客户端-服务端：JSON 通信模式、REST API 模式

### 5.1 JSON序列化

**为什么使用JSON**
- 轻量级数据交换格式，人类可读
- 比XML更小、解析更快
- 原生JavaScript支持
- UTF-8编码，支持完整Unicode
- .NET Framework官方支持
- 高效的数据缓存格式

**JSON基本类型**
- Number：双精度浮点格式
- String：双引号Unicode字符串
- Boolean：true或false
- Array：有序序列值
- Object：键值对集合
- null：空/未定义值

### 5.2 值序列化

**标准类型序列化**
- 整数和Int64：直接存储为数字
- 双精度值：对应浮点表示
- 字符串：标准JSON文本字段，使用RawUTF8类型

### 5.3 记录序列化

**记录优势**
- 值对象，通过值访问
- 可包含其他记录或动态数组
- 堆栈分配，无需手动释放
- 自动内存管理

**Delphi 2010+自动序列化**
`delphi
// 通过增强RTTI实现
// 记录定义为packed record
// 使用RecordLoad()和RecordSave()函数
// 自动序列化为有效的JSON对象
`

**Delphi 旧版本序列化选项**

1. 默认Binary/Base64序列化：
`json
{ "MyRecord": "??°w6nDoMOnYQ==" }
`

2. 自定义序列化回调：
`delphi
TTextWriter.RegisterCustomJSONSerializer(
  TypeInfo(TSQLRestCacheEntryValue),
  TTestServiceOrientedArchitecture.CustomReader,
  TTestServiceOrientedArchitecture.CustomWriter
);
`

3. 基于文本的定义：
`delphi
const
  __TSQLRestCacheEntryValue = 'ID Int64 Timestamp cardinal JSON RawUTF8';

TTextWriter.RegisterCustomJSONSerializerFromText(
   TypeInfo(TSQLRestCacheEntryValue),__TSQLRestCacheEntryValue);
`

### 5.4 REST API 模式

**REST架构特点**
- 基于HTTP协议
- 无状态通信
- 资源导向设计
- 统一接口（GET、POST、PUT、DELETE）
- JSON作为数据交换格式

**RESTful服务优势**
- 跨平台兼容性
- 可缓存性
- 分层系统
- 按需代码下载
- 易于集成和扩展

**服务端实现**
- TSQLRestServer：核心服务端类
- 支持多种通信协议（HTTP、WebSocket等）
- 自动路由和请求处理
- 内置安全认证和授权

**客户端实现**
- TSQLRestClient：统一客户端接口
- 支持多种传输层（HTTP、命名管道等）
- 自动JSON序列化/反序列化
- 缓存和离线支持

## 6. 代码示例（保留 Delphi 代码原文）

### 6.1 ORM基本操作

**创建模型和表**
`delphi
// 创建模型
Model := TSQLModel.Create([TSQLSampleRecord], 'root');

// 创建客户端
Client := TSQLRestClientDB.Create(Model, nil, 'sample.db', TSQLRestServerDB);

// 创建缺失的表
Client.CreateMissingTables(0);
`

**插入数据**
`delphi
var
  Rec: TSQLSampleRecord;
begin
  Rec := TSQLSampleRecord.Create;
  try
    Rec.Name := 'Sample Record';
    Rec.Value := 42;
    Client.Add(Rec, true); // true表示返回ID
    writeln('Created record with ID: ', Rec.ID);
  finally
    Rec.Free;
  end;
end;
`

**更新数据**
`delphi
var
  Rec: TSQLSampleRecord;
begin
  Rec := TSQLSampleRecord.Create;
  try
    if Client.Retrieve(1, Rec) then
    begin
      Rec.Value := 100;
      Client.Update(Rec);
    end;
  finally
    Rec.Free;
  end;
end;
`

**删除数据**
`delphi
Client.Delete(TSQLSampleRecord, 1);
`

**查询数据**
`delphi
var
  Rec: TSQLSampleRecord;
begin
  Rec := TSQLSampleRecord.Create;
  try
    if Client.Retrieve(1, Rec) then
    begin
      writeln('Name: ', Rec.Name);
      writeln('Value: ', Rec.Value);
    end;
  finally
    Rec.Free;
  end;
end;
`

### 6.2 批量操作

**批量插入**
`delphi
var
  List: TList<TSQLSampleRecord>;
  i: Integer;
begin
  List := TList<TSQLSampleRecord>.Create;
  try
    for i := 0 to 999 do
    begin
      Rec := TSQLSampleRecord.Create;
      Rec.Name := 'Record ' + IntToStr(i);
      Rec.Value := i;
      List.Add(Rec);
    end;
    Client.BatchAdd(List.ToArray, true);
  finally
    for Rec in List do
      Rec.Free;
    List.Free;
  end;
end;
`

**批量更新**
`delphi
var
  IDs: TIDDynArray;
begin
  SetLength(IDs, 100);
  for i := 0 to 99 do
    IDs[i] := i + 1;
    
  Client.UpdateFields(TSQLSampleRecord, IDs,
    ['Value'], [100]);
end;
`

### 6.3 事务处理

**基本事务**
`delphi
var
  Transaction: TSQLRestTransaction;
begin
  Transaction := Client.BeginTransaction;
  try
    // 执行多个操作
    Client.Add(Record1, true);
    Client.Add(Record2, true);
    Client.Add(Record3, true);
    
    // 提交事务
    Client.Commit(Transaction);
  except
    // 回滚事务
    Client.Rollback(Transaction);
    raise;
  end;
end;
`

### 6.4 高级查询

**条件查询**
`delphi
var
  Results: TSQLTableJSON;
begin
  Results := Client.List([TSQLSampleRecord], 
    'Value > ?', [], [50]);
  try
    // 处理结果
  finally
    Results.Free;
  end;
end;
`

**分页查询**
`delphi
var
  Results: TSQLTableJSON;
begin
  Results := Client.List([TSQLSampleRecord], 
    '', [], [], '', 'Name', 100, 10); // 每页100条，第10页
  try
    // 处理结果
  finally
    Results.Free;
  end;
end;
`

### 6.5 MongoDB操作

**连接和操作**
`delphi
var
  Client: TMongoClient;
  DB: TMongoDatabase;
  Coll: TMongoCollection;
begin
  // 连接MongoDB
  Client := TMongoClient.Create('localhost', 27017);
  try
    DB := Client.Database['testdb'];
    Coll := DB.CollectionOrCreate['testcollection'];
    
    // 插入文档
    var doc: variant;
    TDocVariant.New(doc);
    doc.Name := 'Test';
    doc.Value := 123;
    Coll.Save(doc);
    
    // 查询文档
    var foundDoc: variant;
    foundDoc := Coll.FindOne(doc._id);
    
    // 更新文档
    foundDoc.Value := 456;
    Coll.Save(foundDoc);
    
  finally
    Client.Free;
  end;
end;
`

### 6.6 REST服务

**创建服务端**
`delphi
var
  Server: TSQLRestServer;
  HTTPServer: TSQLHttpServer;
begin
  // 创建模型
  Model := TSQLModel.Create([TSQLSampleRecord], 'root');
  
  // 创建服务端
  Server := TSQLRestServerDB.Create(Model, 'sample.db');
  
  // 创建HTTP服务器
  HTTPServer := TSQLHttpServer.Create('8888', Server);
  try
    writeln('Server running on http://localhost:8888');
    Readln;
  finally
    HTTPServer.Free;
    Server.Free;
    Model.Free;
  end;
end;
`

**创建客户端**
`delphi
var
  Client: TSQLRestClient;
begin
  // 创建HTTP客户端
  Client := TSQLRestClient.Create(Model, 'http://localhost:8888/root');
  try
    // 使用客户端操作，就像本地一样
    Client.Add(Record, true);
  finally
    Client.Free;
  end;
end;
`

## 7. 性能优化和注意事项

### 7.1 性能优化策略

**数据库层优化**
- 使用连接池减少连接开销
- 启用SQLite3的WAL模式提高并发性能
- 合理设置同步策略（Synchronous属性）
- 使用内存数据库处理临时数据
- 优化索引设计

**ORM层优化**
- 使用批量操作减少网络往返
- 合理使用缓存机制
- 避免N+1查询问题
- 使用延迟加载（Lazy Loading）
- 选择性字段查询（避免SELECT *）

**查询优化**
- 使用准备语句缓存
- 合理使用分页
- 避免复杂的JOIN操作
- 使用全文搜索（FTS3/FTS4）
- 利用虚拟表机制

### 7.2 内存管理

**对象生命周期**
`delphi
// 正确的对象释放模式
var
  Rec: TSQLSampleRecord;
begin
  Rec := TSQLSampleRecord.Create;
  try
    // 使用对象
    Client.Retrieve(1, Rec);
  finally
    Rec.Free; // 确保释放
  end;
end;
`

**批量操作内存控制**
`delphi
// 分批处理大量数据
var
  PageSize: Integer = 1000;
  Offset: Integer = 0;
  HasMore: Boolean = true;
begin
  while HasMore do
  begin
    Results := Client.List([TSQLSampleRecord], 
      '', [], [], '', '', PageSize, Offset);
    
    HasMore := Results.RowCount = PageSize;
    Inc(Offset, PageSize);
    
    try
      // 处理当前批次
      ProcessBatch(Results);
    finally
      Results.Free;
    end;
  end;
end;
`

### 7.3 错误处理

**基本错误处理**
`delphi
var
  Success: Boolean;
  ErrorMessage: string;
begin
  Success := Client.Add(Record, true);
  if not Success then
  begin
    ErrorMessage := Client.LastErrorMessage;
    writeln('Error: ', ErrorMessage);
    // 处理错误
  end;
end;
`

**事务错误处理**
`delphi
var
  Transaction: TSQLRestTransaction;
begin
  Transaction := Client.BeginTransaction;
  try
    // 执行操作
    Client.Add(Record1, true);
    Client.Add(Record2, true);
    
    // 检查错误
    if Client.LastErrorCode <> 0 then
      raise Exception.Create(Client.LastErrorMessage);
      
    Client.Commit(Transaction);
  except
    on E: Exception do
    begin
      Client.Rollback(Transaction);
      writeln('Transaction failed: ', E.Message);
      raise;
    end;
  end;
end;
`

### 7.4 安全注意事项

**SQL注入防护**
`delphi
// 正确：使用参数化查询
Results := Client.List([TSQLSampleRecord], 
  'Name = ? AND Value > ?', 
  [], 
  ['Test', 50]);

// 错误：直接拼接SQL
// Results := Client.ExecuteList('SELECT * FROM Sample WHERE Name = ''' + UserName + '''');
`

**身份验证和授权**
`delphi
// 设置用户认证
Server := TSQLRestServerDB.Create(Model, 'sample.db');
Server.CreateMissingTables(0);

// 添加用户
Server.RegisterUser('admin', 'password123', true);

// 设置表权限
Server.SetTableRights(TSQLSampleRecord, 
  [SQLAccessRead, SQLAccessWrite], 'admin');
`

**数据加密**
`delphi
// 启用SQLite3加密
var
  DB: TSQLDatabase;
begin
  DB := TSQLDatabase.Create('encrypted.db');
  try
    DB.SetKey('myencryptionkey123456789012');
    // 数据库操作
  finally
    DB.Free;
  end;
end;
`

### 7.5 部署注意事项

**生产环境配置**
- 合理设置连接池大小
- 启用查询日志记录
- 配置错误监控
- 设置适当的超时时间
- 实施数据备份策略

**性能监控**
`delphi
// 启用性能统计
Server.StatEnabled := true;

// 查询统计信息
writeln('Total requests: ', Server.StatTotalRequests);
writeln('Average response time: ', Server.StatAverageResponseTime);
writeln('Database errors: ', Server.StatDatabaseErrors);
`

**资源清理**
`delphi
// 正确的资源清理
var
  Server: TSQLRestServer;
  HTTPServer: TSQLHttpServer;
begin
  Server := TSQLRestServerDB.Create(Model, 'database.db');
  HTTPServer := TSQLHttpServer.Create('8888', Server);
  
  try
    // 运行服务
    Readln;
  finally
    // 逆序释放资源
    HTTPServer.Free;
    Server.Free;
    Model.Free;
  end;
end;
`

### 7.6 跨平台注意事项

**路径处理**
`delphi
// 使用跨平台路径
var
  DatabasePath: string;
begin
  DatabasePath := IncludeTrailingPathDelimiter(
    GetAppConfigDir(false)) + 'database.db';
    
  Client := TSQLRestClientDB.Create(Model, nil, 
    DatabasePath, TSQLRestServerDB);
end;
`

**线程安全**
`delphi
// 正确的多线程访问
var
  Client: TSQLRestClient;
  Thread1, Thread2: TThread;
begin
  Client := TSQLRestClient.Create(Model, 'http://server/root');
  
  // 确保线程安全访问
  TMonitor.Enter(Client);
  try
    Client.Add(Record, true);
  finally
    TMonitor.Exit(Client);
  end;
end;
`

### 7.7 版本兼容性

**数据库迁移**
`delphi
// 处理数据库模式变化
procedure MigrateDatabase(Client: TSQLRestClient);
begin
  // 检查表结构
  if not Client.TableFieldExists(TSQLSampleRecord, 'NewField') then
  begin
    // 添加新字段
    Client.ExecuteSQL('ALTER TABLE SampleRecord ADD COLUMN NewField INTEGER DEFAULT 0');
  end;
end;
`

**API版本控制**
`delphi
// 创建多个版本的API
var
  V1Model: TSQLModel;
  V2Model: TSQLModel;
begin
  V1Model := TSQLModel.Create([TV1Record], 'api/v1');
  V2Model := TSQLModel.Create([TV2Record], 'api/v2');
  
  // 为不同版本创建服务端
  Server1 := TSQLRestServer.Create(V1Model);
  Server2 := TSQLRestServer.Create(V2Model);
  
  HTTPServer.RegisterServer(Server1, 'api/v1');
  HTTPServer.RegisterServer(Server2, 'api/v2');
end;
`

---

## 总结

mORMot框架提供了完整的ORM和数据库解决方案，具有以下核心优势：

1. **高性能**：优化SQLite3引擎，支持百万级对象操作
2. **多数据库支持**：统一接口支持SQL和NoSQL数据库
3. **RESTful架构**：原生JSON支持，构建现代Web服务
4. **类型安全**：编译时检查，减少运行时错误
5. **易用性**：简洁的API，快速开发
6. **跨平台**：支持多种操作系统和数据库
7. **可扩展性**：灵活的架构，易于扩展和定制

通过合理使用框架提供的功能，可以构建高性能、安全可靠的数据访问层。
