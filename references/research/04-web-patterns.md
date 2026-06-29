# mORMot Framework - Web and Application Patterns

## Overview

This document summarizes web and application patterns from mORMot framework chapters 16-20, covering:
- Interface-based client-server services
- Cross-platform clients
- MVC pattern
- MVC/MVVM Web applications
- Hosting and deployment



## 16. Interface-based Client-Server Services

### Core Concepts
mORMot uses interface-based SOA (Service Oriented Architecture) patterns that allow defining service contracts as interfaces and implementing them in server classes. This approach provides type safety, loose coupling, and easy testing.

### Service Definition Pattern

`delphi
// Define service interface with [result] attribute for return values
type
  IMyService = interface(IInvokable)
    ['{GUID-HERE}']
    function GetData(ID: Integer): TMyData;
    procedure SaveData(const Data: TMyData);
  end;
`

### Service Implementation Pattern

`delphi
type
  TMyService = class(TInterfacedObject, IMyService)
  public
    function GetData(ID: Integer): TMyData;
    procedure SaveData(const Data: TMyData);
  end;
`

### Server Registration Pattern

`delphi
var
  Server: TSQLRestServer;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    // Register service implementation
    Server.ServiceRegister(TMyService, [TypeInfo(IMyService)]);
    
    // Start HTTP server
    HTTPServer := TSQLHttpServer.Create('8080', [Server]);
    HTTPServer.AccessControlAllowOrigin := '*'; // Enable CORS
  finally
    Server.Free;
  end;
end;
`

### Client Proxy Pattern

`delphi
var
  Client: TSQLRestClientURI;
  Service: IMyService;
begin
  Client := TSQLRestClientURI.Create(Model, 'http://localhost:8080/root');
  try
    // Create service proxy
    Service := Client.Service<IMyService>;
    
    // Call remote methods
    Data := Service.GetData(123);
    Service.SaveData(Data);
  finally
    Client.Free;
  end;
end;
`

### Service Callback Pattern

`delphi
type
  ICallback = interface(IInvokable)
    ['{GUID-HERE}']
    procedure OnData(const Data: TMyData);
  end;
`

### Service Configuration Attributes

- **JSON-RPC Mode**: Uses standard JSON-RPC protocol
- **Direct Mode**: Optimized binary protocol for performance
- **Result Attribute**: [result] marks return values in interfaces
- **Security**: Authentication via session tokens or API keys



## 17. Cross-Platform Clients

### Platform Support
mORMot provides client libraries that work across multiple platforms:
- Windows (VCL/FireMonkey)
- Linux
- macOS
- iOS
- Android

### Cross-Platform Communication Patterns

#### HTTP/JSON Protocol (Universal)
`delphi
// Works on all platforms
Client := TSQLRestClientURI.Create(Model, 'http://server:8080/root');
`

#### WebSocket Support
`delphi
// Real-time bidirectional communication
type
  IWebSocketService = interface(IInvokable)
    procedure Subscribe(const Channel: string);
    procedure Send(const Message: string);
  end;
`

### Mobile-Specific Patterns

#### Authentication on Mobile
`delphi
// Using device-specific authentication
Client.SetUser('device123', 'device_token');
`

#### Offline Mode
`delphi
// Local SQLite cache with synchronization
var
  LocalDB: TSQLRestClientDB;
  RemoteClient: TSQLRestClientURI;
begin
  LocalDB := TSQLRestClientDB.Create(Model, nil, 'local.sqlite3');
  RemoteClient := TSQLRestClientURI.Create(Model, 'http://server:8080/root');
  
  // Synchronize when online
  LocalDB.SetServer(RemoteClient);
end;
`

### Platform-Specific Considerations
- **Network Availability**: Handle network state changes
- **Data Compression**: Use compression for mobile data
- **Battery Optimization**: Batch requests when possible
- **Background Sync**: Implement background synchronization

### Configuration Patterns
`delphi
// Cross-platform client configuration
with Client do
begin
  Model.Owner := TSQLRestServerInMemory.Create(Model, true);
  Server := TSQLRestClientHTTP.Create('http://api.example.com/root');
  BatchMode := true; // Enable batching for performance
  SetUser(username, password);
end;
`



## 18. MVC Pattern

### Mustache Template Engine
mORMot uses Mustache templates for view rendering, providing logic-less templates with clear separation of concerns.

### Template Syntax

#### Basic Variables
`html
<div>{{name}}</div>
<div>{{user.email}}</div>
`

#### Sections (Conditionals)
`html
{{#show_content}}
  <p>This content is shown when show_content is true</p>
{{/show_content}}

{{^show_content}}
  <p>This is shown when show_content is false</p>
{{/show_content}}
`

#### Lists/Iteration
`html
<ul>
  {{#items}}
    <li>{{name}} - {{price}}</li>
  {{/items}}
</ul>
`

#### Partial Templates
`html
{{>header}}

Main content

{{>footer}}
`

### Controller Pattern

#### Base Controller
`delphi
type
  TBaseController = class(TInterfacedObject)
  protected
    FRest: TSQLRest;
    function GetTemplate(const Name: string): string;
    procedure Render(const Template: string; const Data: Variant);
  end;
`

#### Specific Controller
`delphi
type
  TProductController = class(TBaseController)
  public
    procedure List;
    procedure Detail(ID: Integer);
  end;

implementation

procedure TProductController.List;
var
  Products: TProductDynArray;
  Data: TDocVariantData;
begin
  Products := FRest.List(TProduct, '', '', '', 10);
  Data.InitObject([
    'products', VarArrayToDocVariant(Products),
    'title', 'Product List'
  ]);
  Render('product_list', Data);
end;
`

### Routing Pattern

#### URL-to-Controller Mapping
`delphi
// Route: /products -> TProductController.List
// Route: /products/123 -> TProductController.Detail(123)

Router := TSQLRestRouting.Create;
Router.AddRoute('/products', TProductController, 'List');
Router.AddRoute('/products/:id', TProductController, 'Detail');
`

### View Organization
`
/views
  /layouts
    main.mustache
  /partials
    header.mustache
    footer.mustache
  /products
    list.mustache
    detail.mustache
`



## 19. MVC/MVVM Web Applications

### MVC Web Application Pattern

#### TMVCApplication Base Class
`delphi
type
  TMyWebApp = class(TMVCApplication)
  protected
    procedure Initialize; override;
  public
    procedure Start; override;
  end;
`

#### Application Initialization
`delphi
procedure TMyWebApp.Initialize;
begin
  inherited;
  Router.AddRoute('/home', THomeController, 'Index');
  Router.AddRoute('/products', TProductController, 'List');
  Router.AddRoute('/products/:id', TProductController, 'Detail');
  TemplatePath := 'views';
  Layout := 'layouts/main';
end;
`

#### Controller with Views
`delphi
type
  THomeController = class(TMVCController)
  public
    procedure Index;
  end;

procedure THomeController.Index;
var
  Data: TDocVariantData;
begin
  Data.InitObject([
    'title', 'Welcome to mORMot Web',
    'message', 'Hello from MVC controller!'
  ]);
  RenderView('home/index', Data);
end;
`

### MVVM Pattern for Web

#### ViewModel Pattern
`delphi
type
  TProductViewModel = class
  private
    FProduct: TProduct;
    FRelatedProducts: TProductDynArray;
  public
    property Product: TProduct read FProduct;
    property RelatedProducts: TProductDynArray read FRelatedProducts;
    constructor Create(ID: Integer);
    function ToVariant: Variant;
  end;

constructor TProductViewModel.Create(ID: Integer);
begin
  FProduct := TProduct.CreateAndFillPrepare('ID = ?', [ID]);
  FRelatedProducts := MainRest.List(TProduct, 'Category = ?', '', 'Name ASC', 10, [FProduct.Category]);
end;

function TProductViewModel.ToVariant: Variant;
begin
  Result := _Obj([
    'product', VariantSave(FProduct),
    'related', VarArrayToDocVariant(FRelatedProducts)
  ]);
end;
`

#### Controller with ViewModel
`delphi
type
  TProductController = class(TMVCController)
  public
    procedure Detail(ID: Integer);
  end;

procedure TProductController.Detail(ID: Integer);
var
  ViewModel: TProductViewModel;
begin
  ViewModel := TProductViewModel.Create(ID);
  try
    RenderView('products/detail', ViewModel.ToVariant);
  finally
    ViewModel.Free;
  end;
end;
`

### REST API Integration

#### JSON API Responses
`delphi
procedure TApiController.List;
var
  Items: TItemDynArray;
begin
  Items := Rest.List(TItem);
  Response.ContentType := 'application/json';
  Response.Content := VariantSaveJSON(Items);
end;

procedure TApiController.GetItem(ID: Integer);
var
  Item: TItem;
begin
  Item := TItem.CreateAndFillPrepare('ID = ?', [ID]);
  try
    if Item.ID = 0 then
    begin
      Response.StatusCode := 404;
      Response.Content := '{"error": "Item not found"}';
      Exit;
    end;
    Response.ContentType := 'application/json';
    Response.Content := VariantSaveJSON(VariantSave(Item));
  finally
    Item.Free;
  end;
end;
`

### Session Management

#### Session-based Authentication
`delphi
type
  TAuthController = class(TMVCController)
  public
    procedure Login;
    procedure Logout;
  end;

procedure TAuthController.Login;
var
  User: TUser;
  SessionID: string;
begin
  User := TUser.CreateAndFillPrepare('Username = ?', [Request.Body['username']]);
  try
    if (User.ID > 0) and (User.PasswordHash = HashPassword(Request.Body['password'])) then
    begin
      SessionID := GenerateSessionToken(User.ID);
      Response.SetCookie('session_id', SessionID);
      Session['user_id'] := User.ID;
      Response.Redirect('/home');
    end
    else
    begin
      RenderView('auth/login', _Obj(['error', 'Invalid credentials']));
    end;
  finally
    User.Free;
  end;
end;
`


## 20. Hosting

### Hosting Modes

#### Standalone Server (TSQLHttpServer)
`delphi
var
  Server: TSQLRestServer;
  HTTPServer: TSQLHttpServer;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    HTTPServer := TSQLHttpServer.Create('8080', [Server]);
    HTTPServer.AccessControlAllowOrigin := '*';
    HTTPServer.UseSSL := true;
    HTTPServer.SSLCertFile := 'cert.pem';
    HTTPServer.SSLKeyFile := 'key.pem';
    HTTPServer.CreateMissingTables := true;
    WriteLn('Server running on http://localhost:8080');
    ReadLn;
  finally
    HTTPServer.Free;
    Server.Free;
  end;
end;
`

#### ISAPI/CGI Hosting (IIS/Apache)
`delphi
// ISAPI extension entry points
procedure GetExtensionVersion(var Ver: THSE_VERSION_INFO); stdcall;
begin
  Ver.lpszExtensionDesc := 'mORMot ISAPI Extension';
  Ver.dwExtensionVersion := HSE_VERSION;
end;

function HttpExtensionProc(var ECB: TEXTENSION_CONTROL_BLOCK): DWORD; stdcall;
var
  Server: TSQLRestServer;
  Request, Response: string;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    Request := GetECBData(ECB);
    Response := ProcessRequest(Server, Request);
    ECB.WriteClient(ECB.ConnID, PChar(Response), Length(Response), 0);
    Result := HSE_STATUS_SUCCESS;
  finally
    Server.Free;
  end;
end;
`

#### Apache Module Configuration
`apache
LoadModule mormot_module modules/mod_mormot.dll

<Location /api>
  SetHandler mormot
  mORMotDatabase /path/to/database.sqlite
  mORMotPort 8080
</Location>
`

### CGI/FastCGI Hosting

#### CGI Application
`delphi
program MyCGIApp;
uses
  mORMot, mORMotHTTP, SysUtils;

var
  Server: TSQLRestServer;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    HandleCGIRequest(Server);
  finally
    Server.Free;
  end;
end.
`

#### FastCGI Application
`delphi
var
  FastCGI: TSQLRestServerFastCGI;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  FastCGI := TSQLRestServerFastCGI.Create(Server);
  try
    FastCGI.Run;
  finally
    FastCGI.Free;
    Server.Free;
  end;
end;
`

### Docker Containerization

#### Dockerfile
`dockerfile
FROM ubuntu:20.04

RUN apt-get update && apt-get install -y \
    wget \
    libsqlite3-dev \
    libssl-dev

WORKDIR /app

COPY mormot-server ./mormot-server
COPY database.sqlite ./database.sqlite

EXPOSE 8080

CMD ["./mormot-server"]
`

#### Docker Compose
`yaml
version: '3'
services:
  mormot-server:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/data
    environment:
      - DATABASE_PATH=/app/data/database.sqlite
      - LOG_LEVEL=debug
`

### Reverse Proxy Configuration

#### Nginx Configuration
`
nginx\nserver {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
`

#### Apache Configuration
`apache\n<VirtualHost *:80>
    ServerName api.example.com
    
    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/
    ProxyPassReverse / http://localhost:8080/
    
    ProxyPass /ws/ ws://localhost:8080/ws/
</VirtualHost>
`

### Performance Considerations

#### Connection Pooling
`delphi
// Configure connection pool for better performance
Server.ConnectionPoolSize := 100;
Server.ConnectionTimeOut := 30000;
`

#### Caching Strategies
`delphi
// Enable response caching
HTTPServer.CacheEnabled := true;
HTTPServer.CacheExpireTime := 3600; // 1 hour
`

#### Load Balancing
`
Multiple instances behind load balancer
- Sticky sessions for stateful applications
- Health checks for instance monitoring
- Auto-scaling based on load
`

## Conclusion




The mORMot framework provides a comprehensive set of patterns for building modern web applications:\n\n1. **Interface-based Services**: Type-safe SOA architecture with remote procedure calls\n2. **Cross-Platform Support**: Universal client libraries for all major platforms\n3. **MVC Pattern**: Clean separation with Mustache templates and routing\n4. **MVVM for Web**: Enhanced view models for complex web interfaces\n5. **Flexible Hosting**: Standalone, ISAPI, CGI, FastCGI, and Docker support\n\nThese patterns enable developers to create scalable, maintainable web applications using Delphi while supporting modern deployment scenarios and cross-platform requirements.



### MVC Web Application Pattern

#### TMVCApplication Base Class
`delphi
type
  TMyWebApp = class(TMVCApplication)
  protected
    procedure Initialize; override;
  public
    procedure Start; override;
  end;
`

#### Application Initialization
`delphi
procedure TMyWebApp.Initialize;
begin
  inherited;
  Router.AddRoute('/home', THomeController, 'Index');
  Router.AddRoute('/products', TProductController, 'List');
  Router.AddRoute('/products/:id', TProductController, 'Detail');
  TemplatePath := 'views';
  Layout := 'layouts/main';
end;
`

#### Controller with Views
`delphi
type
  THomeController = class(TMVCController)
  public
    procedure Index;
  end;

procedure THomeController.Index;
var
  Data: TDocVariantData;
begin
  Data.InitObject([
    'title', 'Welcome to mORMot Web',
    'message', 'Hello from MVC controller!'
  ]);
  RenderView('home/index', Data);
end;
`

### MVVM Pattern for Web

#### ViewModel Pattern
`delphi
type
  TProductViewModel = class
  private
    FProduct: TProduct;
    FRelatedProducts: TProductDynArray;
  public
    property Product: TProduct read FProduct;
    property RelatedProducts: TProductDynArray read FRelatedProducts;
    constructor Create(ID: Integer);
    function ToVariant: Variant;
  end;

constructor TProductViewModel.Create(ID: Integer);
begin
  FProduct := TProduct.CreateAndFillPrepare('ID = ?', [ID]);
  FRelatedProducts := MainRest.List(TProduct, 'Category = ?', '', 'Name ASC', 10, [FProduct.Category]);
end;

function TProductViewModel.ToVariant: Variant;
begin
  Result := _Obj([
    'product', VariantSave(FProduct),
    'related', VarArrayToDocVariant(FRelatedProducts)
  ]);
end;
`

#### Controller with ViewModel
`delphi
type
  TProductController = class(TMVCController)
  public
    procedure Detail(ID: Integer);
  end;

procedure TProductController.Detail(ID: Integer);
var
  ViewModel: TProductViewModel;
begin
  ViewModel := TProductViewModel.Create(ID);
  try
    RenderView('products/detail', ViewModel.ToVariant);
  finally
    ViewModel.Free;
  end;
end;
`

### REST API Integration

#### JSON API Responses
`delphi
procedure TApiController.List;
var
  Items: TItemDynArray;
begin
  Items := Rest.List(TItem);
  Response.ContentType := 'application/json';
  Response.Content := VariantSaveJSON(Items);
end;

procedure TApiController.GetItem(ID: Integer);
var
  Item: TItem;
begin
  Item := TItem.CreateAndFillPrepare('ID = ?', [ID]);
  try
    if Item.ID = 0 then
    begin
      Response.StatusCode := 404;
      Response.Content := '{"error": "Item not found"}';
      Exit;
    end;
    Response.ContentType := 'application/json';
    Response.Content := VariantSaveJSON(VariantSave(Item));
  finally
    Item.Free;
  end;
end;
`

### Session Management

#### Session-based Authentication
`delphi
type
  TAuthController = class(TMVCController)
  public
    procedure Login;
    procedure Logout;
  end;

procedure TAuthController.Login;
var
  User: TUser;
  SessionID: string;
begin
  User := TUser.CreateAndFillPrepare('Username = ?', [Request.Body['username']]);
  try
    if (User.ID > 0) and (User.PasswordHash = HashPassword(Request.Body['password'])) then
    begin
      SessionID := GenerateSessionToken(User.ID);
      Response.SetCookie('session_id', SessionID);
      Session['user_id'] := User.ID;
      Response.Redirect('/home');
    end
    else
    begin
      RenderView('auth/login', _Obj(['error', 'Invalid credentials']));
    end;
  finally
    User.Free;
  end;
end;
`



### Hosting Modes

#### Standalone Server (TSQLHttpServer)
`delphi
var
  Server: TSQLRestServer;
  HTTPServer: TSQLHttpServer;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    HTTPServer := TSQLHttpServer.Create('8080', [Server]);
    HTTPServer.AccessControlAllowOrigin := '*';
    HTTPServer.UseSSL := true;
    HTTPServer.SSLCertFile := 'cert.pem';
    HTTPServer.SSLKeyFile := 'key.pem';
    HTTPServer.CreateMissingTables := true;
    WriteLn('Server running on http://localhost:8080');
    ReadLn;
  finally
    HTTPServer.Free;
    Server.Free;
  end;
end;
`

#### ISAPI/CGI Hosting (IIS/Apache)
`delphi
// ISAPI extension entry points
procedure GetExtensionVersion(var Ver: THSE_VERSION_INFO); stdcall;
begin
  Ver.lpszExtensionDesc := 'mORMot ISAPI Extension';
  Ver.dwExtensionVersion := HSE_VERSION;
end;

function HttpExtensionProc(var ECB: TEXTENSION_CONTROL_BLOCK): DWORD; stdcall;
var
  Server: TSQLRestServer;
  Request, Response: string;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    Request := GetECBData(ECB);
    Response := ProcessRequest(Server, Request);
    ECB.WriteClient(ECB.ConnID, PChar(Response), Length(Response), 0);
    Result := HSE_STATUS_SUCCESS;
  finally
    Server.Free;
  end;
end;
`

#### Apache Module Configuration
`apache
LoadModule mormot_module modules/mod_mormot.dll

<Location /api>
  SetHandler mormot
  mORMotDatabase /path/to/database.sqlite
  mORMotPort 8080
</Location>
`

### CGI/FastCGI Hosting

#### CGI Application
`delphi
program MyCGIApp;
uses
  mORMot, mORMotHTTP, SysUtils;

var
  Server: TSQLRestServer;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  try
    HandleCGIRequest(Server);
  finally
    Server.Free;
  end;
end.
`

#### FastCGI Application
`delphi
var
  FastCGI: TSQLRestServerFastCGI;
begin
  Server := TSQLRestServer.Create(Model, 'database.sqlite');
  FastCGI := TSQLRestServerFastCGI.Create(Server);
  try
    FastCGI.Run;
  finally
    FastCGI.Free;
    Server.Free;
  end;
end;
`

### Docker Containerization

#### Dockerfile
`dockerfile
FROM ubuntu:20.04

RUN apt-get update && apt-get install -y \
    wget \
    libsqlite3-dev \
    libssl-dev

WORKDIR /app

COPY mormot-server ./mormot-server
COPY database.sqlite ./database.sqlite

EXPOSE 8080

CMD ["./mormot-server"]
`

#### Docker Compose
`yaml
version: '3'
services:
  mormot-server:
    build: .
    ports:
      - "8080:8080"
    volumes:
      - ./data:/app/data
    environment:
      - DATABASE_PATH=/app/data/database.sqlite
      - LOG_LEVEL=debug
`

### Reverse Proxy Configuration

#### Nginx Configuration
`
nginx\nserver {
    listen 80;
    server_name api.example.com;
    
    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
`

#### Apache Configuration
`apache\n<VirtualHost *:80>
    ServerName api.example.com
    
    ProxyPreserveHost On
    ProxyPass / http://localhost:8080/
    ProxyPassReverse / http://localhost:8080/
    
    ProxyPass /ws/ ws://localhost:8080/ws/
</VirtualHost>
`

### Performance Considerations

#### Connection Pooling
`delphi
// Configure connection pool for better performance
Server.ConnectionPoolSize := 100;
Server.ConnectionTimeOut := 30000;
`

#### Caching Strategies
`delphi
// Enable response caching
HTTPServer.CacheEnabled := true;
HTTPServer.CacheExpireTime := 3600; // 1 hour
`

#### Load Balancing
`
Multiple instances behind load balancer
- Sticky sessions for stateful applications
- Health checks for instance monitoring
- Auto-scaling based on load
`





The mORMot framework provides a comprehensive set of patterns for building modern web applications:\n\n1. **Interface-based Services**: Type-safe SOA architecture with remote procedure calls\n2. **Cross-Platform Support**: Universal client libraries for all major platforms\n3. **MVC Pattern**: Clean separation with Mustache templates and routing\n4. **MVVM for Web**: Enhanced view models for complex web interfaces\n5. **Flexible Hosting**: Standalone, ISAPI, CGI, FastCGI, and Docker support\n\nThese patterns enable developers to create scalable, maintainable web applications using Delphi while supporting modern deployment scenarios and cross-platform requirements.
