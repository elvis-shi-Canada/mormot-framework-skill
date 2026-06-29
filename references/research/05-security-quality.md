# mORMot Framework: Security, Scripting, Encryption, DDD, Testing & Logging

## Table of Contents
- [Security](#security)
- [Script Engine](#script-engine)
- [Asymmetric Encryption](#asymmetric-encryption)
- [Domain-Driven Design](#domain-driven-design)
- [Testing](#testing)
- [Logging](#logging)
- [Quick Reference](#quick-reference)
- [Integration Examples](#integration-examples)
- [Performance Considerations](#performance-considerations)
- [Security Recommendations](#security-recommendations)

---

## Security

### Authentication and Authorization

mORMot provides comprehensive authentication and authorization mechanisms:

```delphi
// Basic authentication setup
Server.Authentication := TAuthenticationManager.Create(Server);
Server.Authentication.Add(TSQLAuthUser);
```

#### User Authentication

```delphi
// User authentication class
type
  TSQLAuthUser = class(TSQLAuthUser)
  private
    fLogonName: RawUTF8;
    fPasswordHash: RawUTF8;
  published
    property LogonName: RawUTF8 read fLogonName write fLogonName;
    property PasswordHash: RawUTF8 read fPasswordHash write fPasswordHash;
  end;
```

#### Authorization Levels

```delphi
// Define authorization roles
const
  AUTH_ROLE_USER = 'user';
  AUTH_ROLE_ADMIN = 'admin';
  AUTH_ROLE_GUEST = 'guest';

// Apply authorization to services
[Auth('user')]
procedure TUserService.DoSomething;

[Auth('admin')]
procedure TAdminService.ManageUsers;
```

### HTTPS/TLS Configuration

mORMot supports secure HTTPS connections:

```delphi
// Configure HTTPS server
var
  Server: TSQLHttpServer;
begin
  Server := TSQLHttpServer.Create('8888', [ORM], '', '+', useHttpApi);
  try
    Server.SecuredConnection := true;
    Server.CertificateFile := 'server.crt';
    Server.PrivateKeyFile := 'server.key';
    Server.AccessControlAllowOrigin := '*';
    Server.Start;
    // Server is now running with HTTPS
  finally
    Server.Free;
  end;
end;
```

### Security Features

#### SQL Injection Prevention

mORMot ORM automatically prevents SQL injection through parameterized queries:

```delphi
// Safe parameterized query
var
  User: TSQLAuthUser;
begin
  User := TSQLAuthUser.CreateAndFillPrepare(ORM, 'LogonName=?', ['admin']);
  try
    if User.FillOne then
      // Process user safely
  finally
    User.Free;
  end;
end;
```

#### XSS Prevention

```delphi
// Automatic HTML encoding
procedure RenderUserName(UserName: string);
begin
  // mORMot automatically encodes output
  Response.Send(Format('<div>Welcome, %s</div>', [HTMLEncode(UserName)]));
end;
```

#### CSRF Protection

```delphi
// CSRF token implementation
procedure TService.SetCSRFProtection;
begin
  // Generate and validate CSRF tokens
  CSRFToken := GenerateRandomToken;
  Response.SetCookie('csrf_token', CSRFToken);
end;

[HttpPost]
procedure TService.ProtectedAction;
begin
  if not ValidateCSRF(Request.Cookie['csrf_token']) then
    raise ESecurityException.Create('Invalid CSRF token');
  // Process protected action
end;
```

---

## Script Engine

### JavaScript Integration

mORMot integrates SpiderMonkey JavaScript engine for server-side scripting:

```delphi
uses
  SynCommons, SynTable, SynSed, mORMot, mORMotJS;

// Initialize JavaScript engine
var
  JSEngine: TSynSed;
begin
  JSEngine := TSynSed.Create;
  try
    // Execute JavaScript code
    JSEngine.Execute('var x = 10; var y = 20; x + y');
    
    // Get result
    Writeln(JSEngine.ResultToString);
  finally
    JSEngine.Free;
  end;
end;
```

### Delphi-JavaScript Bidirectional Interaction

#### Calling JavaScript from Delphi

```delphi
// Execute JavaScript and get result
procedure CallJavaScript;
var
  JSEngine: TSynSed;
  Result: Variant;
begin
  JSEngine := TSynSed.Create;
  try
    // Define JavaScript function
    JSEngine.Execute('function add(a, b) { return a + b; }');
    
    // Call function with parameters
    Result := JSEngine.Execute('add(5, 3)');
    
    // Process result
    Writeln('Result: ', Result);
  finally
    JSEngine.Free;
  end;
end;
```

#### Calling Delphi from JavaScript

```delphi
// Register Delphi functions for JavaScript
procedure RegisterDelphiFunctions;
var
  JSEngine: TSynSed;
begin
  JSEngine := TSynSed.Create;
  try
    // Register Delphi function
    JSEngine.RegisterExternalFunction('MessageBox', 
      procedure(const Params: TSQLVariantArray; var Result: Variant)
      begin
        MessageBox(0, PChar(Params[0]), 'Info', MB_OK);
        Result := true;
      end);
    
    // Call from JavaScript
    JSEngine.Execute('MessageBox("Hello from JavaScript!");');
  finally
    JSEngine.Free;
  end;
end;
```

### JavaScript Sandbox

```delphi
// Secure JavaScript execution sandbox
type
  TJSSandbox = class
  private
    FEngine: TSynSed;
    FAllowedFunctions: TStringList;
  public
    constructor Create;
    destructor Destroy; override;
    procedure AllowFunction(const Name: string);
    function Execute(const Script: string): Variant;
  end;

constructor TJSSandbox.Create;
begin
  inherited;
  FEngine := TSynSed.Create;
  FAllowedFunctions := TStringList.Create;
  FAllowedFunctions.Sorted := true;
  FAllowedFunctions.Duplicates := dupIgnore;
  
  // Restrict dangerous functions
  FEngine.RestrictedMode := true;
end;

function TJSSandbox.Execute(const Script: string): Variant;
begin
  // Validate script before execution
  if not ValidateScript(Script) then
    raise EScriptException.Create('Script contains prohibited operations');
    
  Result := FEngine.Execute(Script);
end;
```

### Script Service Implementation

```delphi
// Service with JavaScript support
type
  TScriptService = class(TInjectableObjectRest)
  public
    // Execute JavaScript code
    function ExecuteScript(const Code: RawUTF8; const Params: variant): RawUTF8;
    
    // Get available JavaScript functions
    function GetFunctions: RawUTF8;
  end;

function TScriptService.ExecuteScript(const Code: RawUTF8; const Params: variant): RawUTF8;
var
  JSEngine: TSynSed;
begin
  JSEngine := TSynSed.Create;
  try
    // Setup parameters
    JSEngine.SetGlobalVariable('params', Params);
    
    // Execute code
    JSEngine.Execute(Code);
    
    // Return result as JSON
    Result := JSONEncode(JSEngine.Result);
  finally
    JSEngine.Free;
  end;
end;
```

---

## Asymmetric Encryption

### Elliptic Curve Cryptography (ECC)

mORMot implements ECC for secure asymmetric encryption:

```delphi
uses
  SynCrypto, SynECC;

// Generate ECC key pair
procedure GenerateECCKeys;
var
  PrivateKey, PublicKey: RawByteString;
begin
  // Generate 256-bit ECC key pair
  ECCGenerateKeyPair(PrivateKey, PublicKey, 256);
  
  // Save keys
  FileFromString(PrivateKey, 'private_key.pem');
  FileFromString(PublicKey, 'public_key.pem');
end;
```

### Digital Signatures

```delphi
// Sign data with private key
function SignData(const Data: RawByteString; const PrivateKey: RawByteString): RawByteString;
begin
  Result := ECCSign(Data, PrivateKey);
end;

// Verify signature with public key
function VerifySignature(const Data, Signature, PublicKey: RawByteString): boolean;
begin
  Result := ECCVerify(Data, Signature, PublicKey);
end;

// Usage example
procedure SignAndVerify;
var
  Data, Signature, PrivateKey, PublicKey: RawByteString;
begin
  // Generate keys
  ECCGenerateKeyPair(PrivateKey, PublicKey, 256);
  
  // Create data
  Data := 'Important message';
  
  // Sign
  Signature := SignData(Data, PrivateKey);
  
  // Verify
  if VerifySignature(Data, Signature, PublicKey) then
    Writeln('Signature verified!')
  else
    Writeln('Signature verification failed!');
end;
```

### File Encryption and Decryption

```delphi
// Encrypt file with public key
procedure EncryptFile(const InputFile, OutputFile, PublicKeyFile: string);
var
  InputData, PublicKey, EncryptedData: RawByteString;
begin
  // Read input file
  InputData := StringFromFile(InputFile);
  
  // Read public key
  PublicKey := StringFromFile(PublicKeyFile);
  
  // Encrypt data
  EncryptedData := ECCEncrypt(InputData, PublicKey);
  
  // Write encrypted data
  FileFromString(EncryptedData, OutputFile);
end;

// Decrypt file with private key
procedure DecryptFile(const InputFile, OutputFile, PrivateKeyFile: string);
var
  EncryptedData, PrivateKey, DecryptedData: RawByteString;
begin
  // Read encrypted file
  EncryptedData := StringFromFile(InputFile);
  
  // Read private key
  PrivateKey := StringFromFile(PrivateKeyFile);
  
  // Decrypt data
  DecryptedData := ECCDecrypt(EncryptedData, PrivateKey);
  
  // Write decrypted data
  FileFromString(DecryptedData, OutputFile);
end;
```

### Key Management

```delphi
// Secure key storage
type
  TKeyManager = class
  private
    FPrivateKey: RawByteString;
    FPublicKey: RawByteString;
    procedure LoadKeysFromFile;
  public
    constructor Create(const KeyPath: string);
    destructor Destroy; override;
    procedure GenerateKeys;
    function GetPublicKey: RawByteString;
    function Sign(const Data: RawByteString): RawByteString;
  end;

constructor TKeyManager.Create(const KeyPath: string);
begin
  inherited Create;
  // Load existing keys or generate new ones
  if FileExists(KeyPath + 'private_key.pem') then
    LoadKeysFromFile
  else
    GenerateKeys;
end;

procedure TKeyManager.GenerateKeys;
begin
  ECCGenerateKeyPair(FPrivateKey, FPublicKey, 256);
  // Securely store keys
  // Note: In production, use secure key storage (HSM, key vault, etc.)
end;
```

---

## Domain-Driven Design (DDD)

### Aggregates and Entities

```delphi
// Domain entity
type
  TCustomer = class(TSQLRecord)
  private
    fName: RawUTF8;
    fEmail: RawUTF8;
    fAddress: TAddress;
  published
    property Name: RawUTF8 read fName write fName;
    property Email: RawUTF8 read fEmail write fEmail;
    property Address: TAddress read fAddress write fAddress;
  end;

// Value object (immutable)
type
  TAddress = class
  private
    fStreet: string;
    fCity: string;
    fZipCode: string;
  public
    constructor Create(const AStreet, ACity, AZipCode: string);
    property Street: string read fStreet;
    property City: string read fCity;
    property ZipCode: string read fZipCode;
  end;
```

### Repository Pattern

```delphi
// Generic repository interface
type
  IRepository<T: class> = interface
    ['{GUID}']
    function GetById(Id: TID): T;
    function GetAll: TArray<T>;
    function Find(const Where: string; const Args: array of const): TArray<T>;
    procedure Add(Entity: T);
    procedure Update(Entity: T);
    procedure Delete(Entity: T);
  end;

// Repository implementation
type
  TRepository<T: class, constructor> = class(TInterfacedObject, IRepository<T>)
  private
    FModel: TSQLModel;
    FConnection: TSQLRest;
  public
    constructor Create(const Model: TSQLModel; const Connection: TSQLRest);
    
    function GetById(Id: TID): T;
    function GetAll: TArray<T>;
    function Find(const Where: string; const Args: array of const): TArray<T>;
    procedure Add(Entity: T);
    procedure Update(Entity: T);
    procedure Delete(Entity: T);
  end;

function TRepository<T>.GetById(Id: TID): T;
var
  Instance: T;
begin
  Instance := T.Create;
  try
    if Instance.FillPrepare(FConnection, 'ID=?', [Id]) and Instance.FillOne then
      Result := Instance
    else
      Result := nil;
  except
    Instance.Free;
    raise;
  end;
end;
```

### Domain Services

```delphi
// Domain service for business logic
type
  ICustomerService = interface
    ['{GUID}']
    function CreateCustomer(const Name, Email: string): TCustomer;
    procedure ChangeEmail(CustomerId: TID; const NewEmail: string);
    function GetCustomerOrders(CustomerId: TID): TArray<TOrder>;
  end;

type
  TCustomerService = class(TInterfacedObject, ICustomerService)
  private
    FCustomerRepo: IRepository<TCustomer>;
    FOrderRepo: IRepository<TOrder>;
  public
    constructor Create(const CustomerRepo, OrderRepo: IRepository<TCustomer>);
    
    function CreateCustomer(const Name, Email: string): TCustomer;
    procedure ChangeEmail(CustomerId: TID; const NewEmail: string);
    function GetCustomerOrders(CustomerId: TID): TArray<TOrder>;
  end;

function TCustomerService.CreateCustomer(const Name, Email: string): TCustomer;
var
  Customer: TCustomer;
begin
  // Validate business rules
  if not IsValidEmail(Email) then
    raise EDomainException.Create('Invalid email address');
    
  // Create customer
  Customer := TCustomer.Create;
  try
    Customer.Name := Name;
    Customer.Email := Email;
    
    // Store customer
    FCustomerRepo.Add(Customer);
    
    Result := Customer;
  except
    Customer.Free;
    raise;
  end;
end;
```

### CQRS Pattern

```delphi
// Command side (write model)
type
  TCreateCustomerCommand = class
  public
    Name: string;
    Email: string;
  end;

type
  ICommandHandler<TCommand> = interface
    ['{GUID}']
    procedure Handle(Command: TCommand);
  end;

type
  TCreateCustomerHandler = class(TInterfacedObject, ICommandHandler<TCreateCustomerCommand>)
  private
    FRepository: IRepository<TCustomer>;
  public
    constructor Create(const Repository: IRepository<TCustomer>);
    procedure Handle(Command: TCreateCustomerCommand);
  end;

procedure TCreateCustomerHandler.Handle(Command: TCreateCustomerCommand);
var
  Customer: TCustomer;
begin
  Customer := TCustomer.Create;
  try
    Customer.Name := Command.Name;
    Customer.Email := Command.Email;
    FRepository.Add(Customer);
  finally
    Customer.Free;
  end;
end;

// Query side (read model)
type
  TCustomerDTO = record
    Id: TID;
    Name: string;
    Email: string;
  end;

type
  ICustomerQuery = interface
    ['{GUID}']
    function GetById(Id: TID): TCustomerDTO;
    function GetAll: TArray<TCustomerDTO>;
  end;

type
  TCustomerQueryHandler = class(TInterfacedObject, ICustomerQuery)
  private
    FConnection: TSQLRest;
  public
    constructor Create(const Connection: TSQLRest);
    function GetById(Id: TID): TCustomerDTO;
    function GetAll: TArray<TCustomerDTO>;
  end;
```

### Clean Architecture with mORMot

```delphi
// Domain layer (no dependencies on frameworks)
unit Customer.Domain;

interface

type
  ICustomerRepository = interface
    ['{GUID}']
    function GetById(Id: TID): TCustomer;
    procedure Save(Customer: TCustomer);
  end;

type
  TCustomer = class
  private
    fName: string;
    fEmail: string;
  public
    constructor Create(const Name, Email: string);
    procedure ChangeEmail(const NewEmail: string);
    property Name: string read fName;
    property Email: string read fEmail;
  end;

implementation

// ...

end.

// Infrastructure layer (mORMot implementation)
unit Customer.Infrastructure;

interface

uses
  Customer.Domain, mORMot;

type
  TmORMotCustomerRepository = class(TInterfacedObject, ICustomerRepository)
  private
    FConnection: TSQLRest;
  public
    constructor Create(const Connection: TSQLRest);
    function GetById(Id: TID): TCustomer;
    procedure Save(Customer: TCustomer);
  end;

implementation

function TmORMotCustomerRepository.GetById(Id: TID): TCustomer;
begin
  // Map from mORMot record to domain entity
  Result := TCustomer.Create('John Doe', 'john@example.com');
end;

// ...

end.

// Application layer (use cases)
unit Customer.Application;

interface

uses
  Customer.Domain;

type
  TCustomerService = class
  private
    FRepository: ICustomerRepository;
  public
    constructor Create(const Repository: ICustomerRepository);
    procedure CreateCustomer(const Name, Email: string);
    procedure UpdateEmail(CustomerId: TID; const NewEmail: string);
  end;

implementation

procedure TCustomerService.CreateCustomer(const Name, Email: string);
var
  Customer: TCustomer;
begin
  Customer := TCustomer.Create(Name, Email);
  try
    FRepository.Save(Customer);
  finally
    Customer.Free;
  end;
end;

end.
```

---

## Testing

### Unit Testing Framework

mORMot provides a lightweight unit testing framework:

```delphi
uses
  SynTests, SynCommons;

type
  TMyTests = class(TSynTestCase)
  published
    procedure TestAddition;
    procedure TestStringOperations;
    procedure TestDatabaseInsert;
  end;

procedure TMyTests.TestAddition;
begin
  CheckEquals(5, 2 + 3, 'Addition should work');
  CheckNotEquals(0, 2 + 3, 'Result should not be zero');
end;

procedure TMyTests.TestStringOperations;
var
  S: string;
begin
  S := 'Hello, World!';
  Check(True = ContainsText(S, 'World'), 'String should contain substring');
  CheckLength(S, 13, 'String length should be 13');
end;

procedure TMyTests.TestDatabaseInsert;
var
  Customer: TCustomer;
begin
  Customer := TCustomer.Create;
  try
    Customer.Name := 'Test Customer';
    Customer.Email := 'test@example.com';
    
    // Insert into database
    Check(Customer.ID > 0, 'Customer should be inserted with valid ID');
  finally
    Customer.Free;
  end;
end;

// Run tests
procedure RunTests;
begin
  with TSynTests.Create(TMyTests) do
  try
    Run;
  finally
    Free;
  end;
end;
```

### Test Assertions

```delphi
// Common assertions
procedure TMyTests.AssertionsDemo;
var
  Obj: TObject;
begin
  // Equality
  CheckEquals(10, GetValue, 'Value should be 10');
  
  // Not equal
  CheckNotEquals(0, GetValue, 'Value should not be zero');
  
  // Boolean
  Check(IsValid, 'Object should be valid');
  CheckFalse(IsError, 'Should not be in error state');
  
  // Null/Nil checks
  CheckNull(GetNilValue, 'Value should be null');
  CheckNotNull(GetObject, 'Object should not be nil');
  
  // Exceptions
  CheckException(EInvalidArgument, 
    procedure 
    begin 
      DoInvalidOperation; 
    end,
    'Should raise EInvalidArgument');
  
  // String operations
  CheckTrue(ContainsText('Hello World', 'World'), 'Should contain substring');
  CheckFalse(ContainsText('Hello', 'World'), 'Should not contain substring');
  CheckEqualsString('HELLO', UpperCase('hello'), 'Strings should match');
  
  // Range checks
  CheckInRange(5, 1, 10, 'Value should be in range');
end;
```

### Test Fixtures and Setup/Teardown

```delphi
type
  TDatabaseTests = class(TSynTestCase)
  private
    FConnection: TSQLRest;
    FCustomer: TCustomer;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  published
    procedure TestCustomerCreation;
    procedure TestCustomerUpdate;
    procedure TestCustomerDeletion;
  end;

procedure TDatabaseTests.SetUp;
begin
  inherited;
  // Setup test database
  FConnection := TSQLRest.Create(TSQLModel.Create([TCustomer]), 'test.db');
  
  // Create test data
  FCustomer := TCustomer.Create;
  FCustomer.Name := 'Test Customer';
  FCustomer.Email := 'test@example.com';
  FConnection.Add(FCustomer, true);
end;

procedure TDatabaseTests.TearDown;
begin
  // Cleanup
  FCustomer.Free;
  FConnection.Free;
  inherited;
end;
```

### Integration Testing

```delphi
type
  TServiceIntegrationTests = class(TSynTestCase)
  private
    FServer: TSQLHttpServer;
    FClient: TSQLRestClientURI;
  protected
    procedure SetUp; override;
    procedure TearDown; override;
  published
    procedure TestCustomerService;
    procedure TestAuthentication;
  end;

procedure TServiceIntegrationTests.SetUp;
var
  Model: TSQLModel;
begin
  inherited;
  
  // Create server
  Model := TSQLModel.Create([TSQLAuthUser, TCustomer]);
  FServer := TSQLHttpServer.Create('8888', [Model], root, useHttpApi);
  FServer.Start;
  
  // Create client
  FClient := TSQLRestClientURI.Create(Model, 'http://localhost:8888/root');
end;

procedure TServiceIntegrationTests.TestCustomerService;
var
  Customer: TCustomer;
begin
  Customer := TCustomer.Create;
  try
    Customer.Name := 'Integration Test';
    Customer.Email := 'integration@test.com';
    
    // Test via client-server communication
    Check(FClient.Add(Customer, true), 'Should add customer via REST API');
    Check(Customer.ID > 0, 'Should have valid ID after insert');
  finally
    Customer.Free;
  end;
end;
```

### Test Coverage

```delphi
// Test coverage utilities
type
  TTestCoverage = class
  public
    class procedure ReportCoverage;
    class function GetCoveragePercentage: double;
  end;

// Run all tests and generate coverage report
procedure RunAllTests;
var
  Tests: TSynTests;
begin
  Tests := TSynTests.Create(TMyTests);
  try
    // Run tests
    Tests.Run;
    
    // Generate coverage report
    TTestCoverage.ReportCoverage;
    
    // Display coverage percentage
    Writeln(Format('Coverage: %.2f%%', [TTestCoverage.GetCoveragePercentage]));
  finally
    Tests.Free;
  end;
end;
```

---

## Logging

### Log Levels

```delphi
uses
  SynLog;

// mORMot supports standard log levels
type
  TLogLevel = (llTrace, llDebug, llInfo, llWarning, llError, llFatal);

procedure LoggingDemo;
var
  Log: ISynLog;
begin
  Log := TSynLog.Add.Enter;
  
  // Trace level - detailed debugging information
  Log.Log(sllTrace, 'Entering function ProcessData', []);
  
  // Debug level - debugging information
  Log.Log(sllDebug, 'Processing item %d', [123]);
  
  // Info level - informational messages
  Log.Log(sllInfo, 'User %s logged in', ['john']);
  
  // Warning level - warning messages
  Log.Log(sllWarning, 'Connection timeout after %d seconds', [30]);
  
  // Error level - error messages
  Log.Log(sllError, 'Failed to open database: %s', ['Access denied']);
  
  // Fatal level - critical errors
  Log.Log(sllFatal, 'System crash: %s', ['Stack overflow']);
end;
```

### Log Destinations

```delphi
// File logging
procedure ConfigureFileLogging;
begin
  // Log to file with rotation
  WithFileLog('app.log', [sllDebug, sllInfo, sllWarning, sllError], true);
end;

// Console logging
procedure ConfigureConsoleLogging;
begin
  // Log to console
  WithTextLog(Output, [sllInfo, sllWarning, sllError], true);
end;

// Remote logging
procedure ConfigureRemoteLogging;
begin
  // Log to remote server
  WithHttpLog('http://logserver.com/api/logs', [sllError, sllFatal], true);
end;

// Multiple destinations
procedure ConfigureMultipleDestinations;
begin
  // Log to both file and console
  WithFileLog('app.log', LOG_ALL, true);
  WithTextLog(Output, [sllError, sllFatal], true);
end;
```

### Structured Logging

```delphi
// Structured log entry
procedure LogStructuredEvent(const EventType: string; const Data: TJSONObject);
var
  Log: ISynLog;
begin
  Log := TSynLog.Add.Enter;
  try
    Log.Log(sllInfo, 'Event: %s', [EventType]);
    Log.Log(sllDebug, 'Data: %s', [Data.AsJSON]);
    
    // Log additional context
    Log.Log(sllDebug, 'Timestamp: %s', [DateTimeToString(Now)]);
    Log.Log(sllDebug, 'Thread ID: %d', [GetCurrentThreadId]);
  finally
    Data.Free;
  end;
end;

// Usage example
procedure LogUserAction(const UserId: TID; const Action: string);
var
  Data: TJSONObject;
begin
  Data := TJSONObject.Create;
  try
    Data.AddInt64('UserId', UserId);
    Data.Add('Action', Action);
    Data.Add('Timestamp', DateTimeToIso8601(Now));
    
    LogStructuredEvent('UserAction', Data);
  finally
    Data.Free;
  end;
end;
```

### Performance Logging

```delphi
// Measure execution time
procedure ProcessWithLogging;
var
  Log: ISynLog;
  StartTime: TDateTime;
begin
  Log := TSynLog.Add.Enter;
  StartTime := Now;
  
  try
    Log.Log(sllInfo, 'Starting process', []);
    
    // Do work
    PerformComplexOperation;
    
    Log.Log(sllInfo, 'Process completed in %d ms', 
      [MilliSecondsBetween(Now, StartTime)]);
  except
    on E: Exception do
    begin
      Log.Log(sllError, 'Process failed: %s', [E.Message]);
      raise;
    end;
  end;
end;

// Using built-in performance logging
procedure ProcessWithPerformanceLogging;
var
  Perf: TPerfTimer;
begin
  Perf.Start;
  try
    PerformComplexOperation;
  finally
    TSynLog.Add.Log(sllInfo, 'Operation took %d ms', [Perf.Stop]);
  end;
end;
```

### Remote Logging Configuration

```delphi
// Configure remote HTTP logging
type
  TRemoteLogger = class
  private
    FEndpoint: string;
    FApiKey: string;
    FMaxRetries: integer;
  public
    constructor Create(const Endpoint, ApiKey: string);
    procedure SendLog(const Level: TLogLevel; const Message: string;
      const Context: TJSONObject);
  end;

constructor TRemoteLogger.Create(const Endpoint, ApiKey: string);
begin
  inherited Create;
  FEndpoint := Endpoint;
  FApiKey := ApiKey;
  FMaxRetries := 3;
end;

procedure TRemoteLogger.SendLog(const Level: TLogLevel; const Message: string;
  const Context: TJSONObject);
var
  Payload: TJSONObject;
  HttpClient: THttpClient;
  Response: string;
begin
  // Build log payload
  Payload := TJSONObject.Create;
  try
    Payload.Add('timestamp', DateTimeToIso8601(Now));
    Payload.Add('level', GetEnumName(TypeInfo(TLogLevel), Ord(Level)));
    Payload.Add('message', Message);
    Payload.Add('api_key', FApiKey);
    if Assigned(Context) then
      Payload.Add('context', Context.Clone);
    
    // Send to remote server
    HttpClient := THttpClient.Create;
    try
      Response := HttpClient.Post(FEndpoint, Payload.AsJSON);
      // Handle response
    finally
      HttpClient.Free;
    end;
  finally
    Payload.Free;
  end;
end;
```

---

## Quick Reference

### Security Checklist

- [ ] Enable HTTPS/TLS for production
- [ ] Implement authentication (TSQLAuthUser)
- [ ] Apply role-based authorization
- [ ] Use parameterized queries (automatic in mORMot ORM)
- [ ] HTML encode user output
- [ ] Implement CSRF protection
- [ ] Validate and sanitize all inputs
- [ ] Use secure session management
- [ ] Implement rate limiting
- [ ] Enable security headers (CSP, X-Frame-Options)

### Script Engine Quick Start

```delphi
// Initialize
JSEngine := TSynSed.Create;

// Execute JavaScript
JSEngine.Execute('var result = 10 + 20;');

// Get result
Value := JSEngine.Result;

// Register Delphi function
JSEngine.RegisterExternalFunction('MyFunction', procedure...);

// Cleanup
JSEngine.Free;
```

### Encryption Quick Start

```delphi
// Generate keys
ECCGenerateKeyPair(PrivateKey, PublicKey, 256);

// Sign data
Signature := ECCSign(Data, PrivateKey);

// Verify signature
Valid := ECCVerify(Data, Signature, PublicKey);

// Encrypt data
Encrypted := ECCEncrypt(Data, PublicKey);

// Decrypt data
Decrypted := ECCDecrypt(Encrypted, PrivateKey);
```

### Testing Quick Start

```delphi
type
  TMyTest = class(TSynTestCase)
  published
    procedure TestSomething;
  end;

procedure TMyTest.TestSomething;
begin
  CheckEquals(Expected, Actual, 'Message');
end;

// Run
with TSynTests.Create(TMyTest) do try Run; finally Free; end;
```

### Logging Quick Start

```delphi
// Initialize
WithFileLog('app.log', LOG_ALL, true);

// Log
TSynLog.Add.Log(sllInfo, 'Message', []);

// With context
var Log := TSynLog.Add.Enter;
Log.Log(sllDebug, 'Details', []);
```

---

## Integration Examples

### Complete Security Setup

```delphi
procedure SetupSecureServer;
var
  Server: TSQLHttpServer;
  Model: TSQLModel;
begin
  // Create model with authentication
  Model := TSQLModel.Create([TSQLAuthUser, TCustomer]);
  try
    // Create server with HTTPS
    Server := TSQLHttpServer.Create('8888', [Model], '', '+', useHttpApi);
    try
      // Configure HTTPS
      Server.SecuredConnection := true;
      Server.CertificateFile := 'server.crt';
      Server.PrivateKeyFile := 'server.key';
      
      // Enable authentication
      Server.Authentication := TAuthenticationManager.Create(Server);
      Server.Authentication.Add(TSQLAuthUser);
      
      // Configure CORS
      Server.AccessControlAllowOrigin := '*';
      
      // Start server
      Server.Start;
      
      // Server is now secure
      Writeln('Secure server running on https://localhost:8888');
    except
      Server.Free;
      raise;
    end;
  finally
    Model.Free;
  end;
end;
```

### JavaScript-Delphi Integration Service

```delphi
type
  TScriptingService = class(TInjectableObjectRest)
  private
    FJSEngine: TSynSed;
  public
    constructor Create; override;
    destructor Destroy; override;
    
    // Execute JavaScript
    function Execute(const Script: RawUTF8; const Params: variant): RawUTF8;
    
    // Script management
    procedure LoadScript(const Name, Script: RawUTF8);
    function GetScript(const Name: RawUTF8): RawUTF8;
  end;

constructor TScriptingService.Create;
begin
  inherited;
  FJSEngine := TSynSed.Create;
  
  // Register Delphi functions for JavaScript
  FJSEngine.RegisterExternalFunction('Log', 
    procedure(const Params: TSQLVariantArray; var Result: Variant)
    begin
      TSynLog.Add.Log(sllInfo, 'JS: %s', [Params[0]]);
      Result := true;
    end);
end;

function TScriptingService.Execute(const Script: RawUTF8; const Params: variant): RawUTF8;
begin
  // Set parameters
  FJSEngine.SetGlobalVariable('params', Params);
  
  // Execute script
  FJSEngine.Execute(Script);
  
  // Return result
  Result := JSONEncode(FJSEngine.Result);
end;
```

---

## Performance Considerations

### Security Performance

- **HTTPS overhead**: ~10-20% performance impact
- **Encryption operations**: ECC is faster than RSA for equivalent security
- **Authentication**: Token-based authentication is faster than session-based
- **Authorization**: Cache authorization results for frequently accessed resources

### Script Engine Performance

- **JavaScript execution**: SpiderMonkey is highly optimized
- **Delphi-JS interop**: Minimize calls across boundaries
- **Script compilation**: Compile scripts once, execute multiple times
- **Memory management**: Be aware of garbage collection in JavaScript

### Testing Performance

- **Test isolation**: Each test should be independent
- **Database tests**: Use in-memory databases for faster tests
- **Parallel execution**: Run tests in parallel when possible
- **Test coverage**: Balance coverage with test execution time

### Logging Performance

- **Async logging**: Use asynchronous logging for high-throughput applications
- **Log levels**: Lower log levels in production
- **Buffering**: Buffer log entries before writing to disk
- **Sampling**: Sample logs for high-frequency events

---

## Security Recommendations

### Best Practices

1. **Always use HTTPS in production**
2. **Implement proper authentication and authorization**
3. **Use parameterized queries (automatic in mORMot)**
4. **HTML encode all user-generated content**
5. **Implement CSRF protection for state-changing operations**
6. **Use strong cryptographic algorithms (ECC, SHA-256, AES-256)**
7. **Securely store encryption keys (use HSM or key vault in production)**
8. **Implement rate limiting to prevent brute force attacks**
9. **Keep mORMot and dependencies up to date**
10. **Regular security audits and penetration testing**

### Common Pitfalls

- **Storing passwords in plain text**: Always use password hashing (bcrypt, Argon2)
- **SQL injection vulnerabilities**: mORMot ORM prevents this, but be careful with raw SQL
- **XSS vulnerabilities**: Always HTML encode user-generated content
- **Insecure direct object references**: Verify object ownership
- **Broken authentication**: Implement secure session management
- **Sensitive data exposure**: Encrypt sensitive data at rest and in transit
- **Missing rate limiting**: Implement to prevent DoS attacks
- **Insecure key storage**: Use secure key storage solutions

### Security Configuration Template

```delphi
procedure ConfigureSecurity(Server: TSQLHttpServer);
begin
  // Enable HTTPS
  Server.SecuredConnection := true;
  Server.CertificateFile := 'server.crt';
  Server.PrivateKeyFile := 'server.key';
  
  // Configure authentication
  Server.Authentication := TAuthenticationManager.Create(Server);
  Server.Authentication.Add(TSQLAuthUser);
  Server.Authentication.SessionTimeout := 30 * 60; // 30 minutes
  
  // Security headers
  Server.SetHeader('X-Content-Type-Options', 'nosniff');
  Server.SetHeader('X-Frame-Options', 'DENY');
  Server.SetHeader('X-XSS-Protection', '1; mode=block');
  Server.SetHeader('Strict-Transport-Security', 'max-age=31536000; includeSubDomains');
  
  // Rate limiting
  Server.MaxRequestSize := 10 * 1024 * 1024; // 10MB
  Server.MaxConcurrentConnections := 1000;
  
  // CORS configuration
  Server.AccessControlAllowOrigin := 'https://yourdomain.com';
  Server.AccessControlAllowMethods := 'GET, POST, PUT, DELETE, OPTIONS';
  Server.AccessControlAllowHeaders := 'Content-Type, Authorization';
end;
```

---

## Appendix: mORMot Security Classes Reference

### Core Security Classes

- `TSQLAuthUser` - User authentication entity
- `TAuthenticationManager` - Authentication management
- `TSQLRestServerAuthentication` - Server-side authentication
- `TSQLRestClientAuthentication` - Client-side authentication
- `TSynCertificate` - Certificate management
- `TSynCrypto` - Cryptographic operations
- `TSynSecureShell` - SSH protocol support

### Script Engine Classes

- `TSynSed` - JavaScript engine integration
- `TSynSedExternalFunction` - External function registration
- `TSynSedSandbox` - Script sandboxing

### Encryption Classes

- `TSynECC` - Elliptic curve cryptography
- `TSynRSA` - RSA encryption
- `TSynAES` - AES encryption
- `TSynHash` - Hashing functions
- `TSynSign` - Digital signatures

### Testing Classes

- `TSynTestCase` - Test case base class
- `TSynTests` - Test runner
- `TSynTestAssertion` - Assertion utilities
- `TSynTestCoverage` - Code coverage

### Logging Classes

- `TSynLog` - Main logging class
- `TSynLogFile` - File logging
- `TSynLogEvent` - Event logging
- `TSynLogFamily` - Log configuration
- `TSynLogRemote` - Remote logging

---

**Document Version**: 1.0  
**Last Updated**: 2026-06-29  
**mORMot Version**: Latest (based on documentation chapters 21-25)
