# mORMot Framework: Architecture & Design Research

## Version Information
- **Supported Platforms**: Delphi 6-10.2 Tokyo, FPC 2.6.4/2.7.1/3.1.1
- **Analysis Date**: 2026-06-29
- **Source**: Chapters 1-5 of mORMot Learning Material

## 1. Framework Overview

mORMot is an open-source framework for Delphi/FPC that provides:
- **ORM** (Object-Relational Mapping) with SQL abstraction
- **SOA** (Service-Oriented Architecture) with REST/JSON support
- **DDD** (Domain-Driven Design) patterns
- **MVC** (Model-View-Controller) architecture
- High-performance JSON/BSON processing
- Cross-platform support (Windows, Linux, macOS)

### Key Characteristics
- Zero-dependency on external database drivers (direct SQLite, Firebird, Oracle, ODBC, etc.)
- Native UTF-8 string handling via `RawUTF8` type
- Built-in HTTP server with REST API generation
- Client-server architecture with both embedded and network modes
- Dynamic variant types for flexible data handling

## 2. Architecture Principles

### Layered Architecture

The framework follows a strict layered design:

```
┌─────────────────────────────────────┐
│     UI Layer (VCL/FMX/Web)          │
├─────────────────────────────────────┤
│     Service Layer (SOA/REST)        │
├─────────────────────────────────────┤
│     Domain Layer (DDD/ORM Models)   │
├─────────────────────────────────────┤
│     Infrastructure (SynCommons)     │
├─────────────────────────────────────┤
│     Data Access (Database Drivers)  │
└─────────────────────────────────────┘
```

### Core Principles

1. **Separation of Concerns**: Each layer handles specific responsibilities
2. **Dependency Inversion**: High-level modules don't depend on low-level modules
3. **Interface-based Design**: Abstract interfaces define contracts
4. **Convention over Configuration**: Sensible defaults with override options
5. **Performance-First**: Zero-copy JSON, direct database access
6. **Cross-Platform**: Conditional compilation for Delphi/FPC compatibility

### SOA Implementation

- Services defined as interface-based methods
- Automatic REST/JSON binding
- Contract-first design
- Stateless service operations
- Built-in authentication/authorization

## 3. Core Concepts

### ORM (Object-Relational Mapping)

**Purpose**: Map Delphi classes to database tables with automatic CRUD operations

**Key Classes**:
- `TSQLRecord`: Base class for all ORM models
- `TSQLModel`: Defines database schema and relationships
- `TSQLRest`: Base REST server/client class
- `TSQLRestServer`: Server-side ORM with database operations
- `TSQLRestClient`: Client-side proxy for remote data access

**CRUD Operations**:
```delphi
// Create
record := TSQLRecord.Create;
record.FieldValue := 'value';
Server.Add(record, True);

// Read
record := TSQLRecord.CreateAndFillPrepare(Server, 'FieldValue=?', ['value']);

// Update
record.FieldValue := 'new value';
Server.Update(record);

// Delete
Server.Delete(record);
```

### DDD (Domain-Driven Design)

**Implementation**:
- Aggregates: `TSQLRecord` with child collections
- Repositories: `TSQLRestServer` provides repository pattern
- Value Objects: Immutable data structures in SynCommons
- Domain Services: Interface-based business logic
- Bounded Contexts: Separate models for different domains

### REST (Representational State Transfer)

**Features**:
- Automatic REST endpoint generation from ORM models
- JSON/BSON content negotiation
- HTTP verbs mapping: GET/POST/PUT/DELETE
- URL routing and parameter binding
- Authentication via JWT, token-based, or HTTP basic

**Example Endpoint**:
```
GET    /ModelName          - List all records
GET    /ModelName/{ID}     - Get single record
POST   /ModelName          - Create new record
PUT    /ModelName/{ID}     - Update record
DELETE /ModelName/{ID}     - Delete record
```

### MVC (Model-View-Controller)

**Framework Support**:
- Model: `TSQLRecord` classes
- View: VCL/FMX components or web templates
- Controller: Service layer interfaces
- Framework provides base MVC classes for web applications

## 4. SynCommons Unit - Core Infrastructure

### TDynArray - Dynamic Array Wrapper

**Purpose**: Type-safe dynamic array operations with JSON serialization

**Key Methods**:
```delphi
// Creation
dyn := TDynArray.Create(TypeInfo(TMyArray), @MyArray);

// Serialization
json := dyn.SaveToJSON;         // Serialize to JSON
dyn.LoadFromJSON(json);         // Deserialize from JSON

// Operations
dyn.Count;                      // Get count
dyn.Add(Item);                  // Append item
dyn.Delete(Index);              // Remove item
dyn.Clear;                      // Clear all items
dyn.Compare(SortMethod);        // Sort array
```

**Features**:
- Zero-copy JSON parsing/writing
- Direct memory access
- Type-safe operations
- Automatic memory management
- Binary serialization support

### TDocVariant - Dynamic Document Type

**Purpose**: JSON-like dynamic variant for structured data

**Usage**:
```delphi
var doc: TDocVariant;
begin
  doc := _Obj(['name', 'John', 'age', 30]);
  doc.name := 'Jane';           // Dynamic property access
  doc.scores := _Arr([85, 90, 95]);
  
  json := DocVariantData(doc).ToJSON;
end;
```

**Features**:
- Dynamic property addition/access
- Array and object support
- JSON/BSON serialization
- Nested structures
- Variant-based API

### RawUTF8 - UTF-8 String Type

**Purpose**: High-performance UTF-8 string handling

**Key Methods**:
```delphi
str := RawUTF8('Hello');         // Construction
str := StringToUTF8('Hello');   // Conversion
len := Length(str);              // Byte length (UTF-8 aware)
sub := Copy(str, 1, 10);         // Substring (UTF-8 safe)
str := str + ' World';           // Concatenation
```

**Advantages**:
- Zero-termination for C compatibility
- Direct JSON encoding (no conversion needed)
- Memory efficient (1 byte per ASCII char)
- UTF-8 aware operations
- Delphi 6+ and FPC compatible

### Currency Handling

**Framework Types**:
- `Currency`: Delphi/FPC built-in 64-bit fixed-point type
- `RawCurrency`: Binary compatible with T-Currency
- Precision: 4 decimal places, range: +/-922 trillion

**JSON Serialization**:
```delphi
// Currency values automatically serialized as strings
val := 123.45;
json := '{"price": "123.45"}';    // Preserves precision
```

**Why Not Float**:
- Exact decimal representation
- Avoids floating-point rounding errors
- Fulfills financial requirements
- Native database support

### Date/Time Types

**Types**:
- `TDateTime`: Delphi/FPC date/time (double, days since 1899)
- `TUnixTime`: Unix timestamp (int64, seconds since 1970)
- `TModTime`: Modified time (int64, milliseconds since 1601)
- `TTimeLog`: High-resolution time (int64, microseconds)

**JSON Format**:
```delphi
// TDateTime: "2023-06-29T12:34:56"
// TUnixTime: 1688025296
// TModTime: 133586193020000000
```

**Why Custom Types**:
- Different precision requirements
- Database compatibility
- Network protocol alignment
- Timezone handling

## 5. ORM Design

### TSQLRecord Base Class

**Purpose**: Base class for all ORM models, maps to database table

**Core Fields**:
```delphi
TSQLRecord = class
private
  fID: TID;                      // Primary key (auto-increment)
protected
  function GetJSONValues: RawUTF8; virtual;
public
  procedure BeforeDelete; virtual;
  procedure AfterDelete; virtual;
  procedure AfterSave(Insert: Boolean); virtual;
published
  property ID: TID read fID;     // Auto-assigned by database
end;
```

**Lifecycle Hooks**:
- `BeforeDelete`: Pre-delete validation/cleanup
- `AfterDelete`: Post-delete operations
- `AfterSave(Insert)`: Post-insert/update operations

### Field Type Mapping

**Delphi Types to Database Types**:

| Delphi Type | SQLite | Firebird | MySQL | PostgreSQL |
|-------------|--------|----------|-------|------------|
| integer     | INTEGER| INTEGER  | INT   | INTEGER    |
| int64       | BIGINT | BIGINT   | BIGINT| BIGINT     |
| double      | REAL   | DOUBLE PRECISION| DOUBLE| DOUBLE PRECISION|
| currency    | DECIMAL(19,4)| DECIMAL(19,4)| DECIMAL(19,4)| NUMERIC(19,4)|
| RawUTF8     | TEXT   | VARCHAR(8191)| VARCHAR| TEXT|
| TDateTime   | REAL   | TIMESTAMP| DATETIME| TIMESTAMP|
| TTimeLog    | BIGINT | BIGINT   | BIGINT| BIGINT     |
| blob        | BLOB   | BLOB     | BLOB  | BYTEA      |
| varinteger  | INTEGER| INTEGER  | INT   | INTEGER    |
| vardouble   | REAL   | DOUBLE PRECISION| DOUBLE| DOUBLE PRECISION|

**Special Types**:
- `TRecordReference`: Foreign key reference (int64)
- `TRecordVersion`: Optimistic locking (int64, auto-increment)
- `TModTime`: Modification timestamp (int64, milliseconds)
- `TCreateTime`: Creation timestamp (int64, milliseconds)

### Defining a Model

```delphi
type
  TSQLUser = class(TSQLRecord)
  private
    fFirstName: RawUTF8;
    fLastName: RawUTF8;
    fAge: Integer;
    fSalary: Currency;
    fJoined: TDateTime;
  published
    property FirstName: RawUTF8 read fFirstName write fFirstName;
    property LastName: RawUTF8 read fLastName write fLastName;
    property Age: Integer read fAge write fAge;
    property Salary: Currency read fSalary write fSalary;
    property Joined: TDateTime read fJoined write fJoined;
  end;
```

**Conventions**:
- Published properties become table columns
- Property name → Column name (PascalCase to snake_case)
- Property type → Database type via mapping table
- `ID` field inherited from `TSQLRecord`

### CRUD Operations

**Create**:
```delphi
User := TSQLUser.Create;
User.FirstName := 'John';
User.LastName := 'Doe';
User.Age := 30;
User.Salary := 50000.0;
User.Joined := Now;

// Add to database
User.ID := Server.Add(User, True);  // True = Return created ID
```

**Read**:
```delphi
// By ID
User := TSQLUser.CreateAndFillPrepare(Server, 'ID=?', [123]);

// By query
User := TSQLUser.CreateAndFillPrepare(Server, 'FirstName=?', ['John']);

// List all
List := Server.RetrieveList(TSQLUser, '', []);

// Paging
List := Server.RetrieveList(TSQLUser, 'Age>?', [18], 'Age DESC', 100, 0);
```

**Update**:
```delphi
User.FirstName := 'Jane';
Server.Update(User);

// Or partial update
Server.UpdateField(TSQLUser, User.ID, 'FirstName', 'Jane');
```

**Delete**:
```delphi
// Delete by instance
Server.Delete(User);

// Delete by ID
Server.Delete(TSQLUser, 123);

// Delete by query
Server.Delete(TSQLUser, 'Age<18');
```

### Query Methods

**TSQLRestServer Methods**:
```delphi
// Count records
Count := Server.RecordCount(TSQLUser, 'Age>?', [18]);

// Check existence
Exists := Server.IDExists(TSQLUser, 123);

// Single value lookup
Value := Server.EngineGetField(TSQLUser, 123, 'FirstName');

// Transaction support
Server.TransactionBegin;
try
  Server.Add(User1, True);
  Server.Add(User2, True);
  Server.TransactionCommit;
except
  Server.TransactionRollback;
  raise;
end;
```

**Advanced Queries**:
```delphi
// Multi-table JOIN (via SQL override)
SQL := 'SELECT u.*, d.DepartmentName FROM User u ' +
       'JOIN Department d ON u.DepartmentID = d.ID ' +
       'WHERE u.Age > ?';
Results := Server.ExecuteJSON(SQL, [18]);
```

## 6. Key Classes and Their Roles

### Infrastructure Layer (SynCommons)

| Class | Purpose | Key Features |
|-------|---------|--------------|
| `TDynArray` | Dynamic array wrapper | JSON serialization, type-safe ops |
| `TDocVariant` | Dynamic document type | JSON-like structure, property access |
| `RawUTF8` | UTF-8 string type | Zero-terminated, JSON-ready |
| `TTextWriter` | High-performance text writer | StringBuilder, JSON encoding |
| `TJSONSerializer` | JSON/BSON serialization | Variant-based, recursive |
| `TProcess` | Process management | Cross-platform execution |
| `TDateTime/TUnixTime` | Date/time types | Multiple formats, timezone support |

### ORM Layer (mORMot)

| Class | Purpose | Key Features |
|-------|---------|--------------|
| `TSQLRecord` | ORM model base | Auto-ID, lifecycle hooks |
| `TSQLModel` | Schema definition | Table mapping, relationships |
| `TSQLRest` | REST base class | HTTP interface, JSON binding |
| `TSQLRestServer` | Server-side ORM | CRUD operations, transactions |
| `TSQLRestClient` | Client-side proxy | Remote method invocation |
| `TSQLRestServerDB` | Embedded database | SQLite, Firebird, etc. |
| `TSQLConnection` | Database connection | Connection pooling, transactions |

### Service Layer (mORMot)

| Class | Purpose | Key Features |
|-------|---------|--------------|
| `TServiceFactoryServer` | Service host | Interface binding, auth |
| `TServiceFactoryClient` | Service proxy | Remote calls, JSON transport |
| `TSQLRestClientURI` | HTTP client | REST API communication |
| `TSQLRestServerHTTP` | HTTP server | Request handling, routing |

### MVC Layer (mORMot)

| Class | Purpose | Key Features |
|-------|---------|--------------|
| `TSQLRestModelView` | Model-View binding | UI synchronization |
| `TSQLRestController` | Request controller | Input validation, routing |
| `TSQLRestView` | View rendering | Template processing |

## 7. Design Decisions and Rationale

### UTF-8 Native Support

**Decision**: Use `RawUTF8` as primary string type

**Rationale**:
- JSON is UTF-8 by default
- Eliminates Unicode conversion overhead
- Cross-platform compatibility (Delphi 6+)
- Memory efficiency (1 byte per ASCII char)

**Impact**:
- All API methods use `RawUTF8` instead of `String`
- Requires `StringToUTF8`/`UTF8ToString` conversions at boundaries
- Direct serialization to/from JSON without intermediate steps

### Direct Database Access

**Decision**: Implement native database drivers instead of using dbExpress/FireDAC

**Rationale**:
- Zero external dependencies
- Better performance (direct API calls)
- Consistent behavior across databases
- Smaller deployment footprint

**Supported Databases**:
- SQLite (embedded, zero-config)
- Firebird (open-source)
- Oracle (native OCI)
- SQL Server (native)
- MySQL/MariaDB
- PostgreSQL
- ODBC (universal)

### Variant-Based JSON

**Decision**: Use Delphi variants as primary JSON data structure

**Rationale**:
- Natural fit for dynamic JSON data
- No need for custom data structures
- Direct property access (e.g., `obj.name`)
- Leverages Delphi's RTTI

**Implementation**:
- `TDocVariant` extends variant with JSON capabilities
- `TJSONSerializer` handles variant ↔ JSON conversion
- Zero-copy parsing for performance

### Interface-First Services

**Decision**: Define services as Delphi interfaces before implementation

**Rationale**:
- Clear contracts between client and server
- Compile-time type safety
- Automatic REST endpoint generation
- Supports both local and remote invocation

**Example**:
```delphi
type
  IUserService = interface(IInvokable)
    ['{GUID}']
    function GetUser(ID: TID): TSQLUser;
    function ListUsers(AgeMin: Integer): TSQLUserArray;
  end;
```

### Embedded First

**Decision**: SQLite as default embedded database

**Rationale**:
- Zero installation/configuration
- Cross-platform (Windows, Linux, macOS)
- Serverless deployment
- Supports in-memory databases for testing

**Migration Path**:
- Start with embedded SQLite
- Switch to client-server with same API
- Change database via configuration only

### Event-Driven Architecture

**Decision**: Extensive use of callbacks and events

**Rationale**:
- Flexible customization without subclassing
- Separation of concerns
- Testability (mock events in tests)
- Performance (no virtual call overhead)

**Example Events**:
- `TSQLRestServer.OnBeforeDelete`
- `TSQLRestServer.OnAfterSave`
- `TSQLRestClient.OnAfterLogin`

### Zero-Copy Serialization

**Decision**: Avoid unnecessary memory allocations during serialization

**Rationale**:
- JSON is text-based, requires parsing
- Large data structures benefit from avoiding copies
- Network performance critical for SOA

**Implementation**:
- `TTextWriter` streams JSON directly
- `TDynArray` serializes in-place
- Direct pointer access to UTF-8 strings

### Optimistic Locking

**Decision**: Use `TRecordVersion` for concurrency control

**Rationale**:
- No database locks needed
- Works across distributed systems
- Simple implementation (version number)

**Mechanism**:
- Each record has `TRecordVersion` field
- Auto-incremented on every update
- Conflict if version mismatch detected

## Conclusion

mORMot's architecture emphasizes:
- **Performance**: Zero-copy JSON, direct database access, native UTF-8
- **Simplicity**: Convention over configuration, sensible defaults
- **Flexibility**: Interface-based design, event-driven, cross-platform
- **Productivity**: Automatic REST generation, ORM with minimal code

The framework successfully combines ORM, SOA, DDD, and MVC into a cohesive platform that works from Delphi 6 to modern Delphi and FPC on multiple operating systems.

---

**Research Based On**: Chapters 1-5 of mORMot Learning Material
**Analysis Date**: 2026-06-29
**Researcher**: Claude (AI Assistant)
