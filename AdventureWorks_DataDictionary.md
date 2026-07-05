# AdventureWorks 数据字典

> 整理自 Dataedo 官方 AdventureWorks Data Dictionary (2017-05-30)。
> 源链接：<https://dataedo.com/samples/html2/AdventureWorks/index.html>
> 中文化与结构化重组，便于用于本体建模 / Palantir Ontology 映射。

---

## 0. 数据库概述

AdventureWorks 是 Microsoft SQL Server 官方提供的示例数据库，模拟虚构跨国自行车制造商 **Adventure Works Cycles** 的完整业务，覆盖：

- **Manufacturing**（制造、BOM、工单、工艺路线、废品）
- **Sales**（销售订单、客户、销售区域、销售员、价格、特价）
- **Purchasing**（采购订单、供应商、运输方式）
- **Product Management**（产品、产品模型、产品分类、产品照片、产品评价）
- **Contact Management**（联系人、地址、电话、邮箱）
- **Human Resources**（员工、部门、班次、薪资历史）
- **Inventory**（库存位置、库存数量）
- **Admin**（构建版本、DDL 日志、错误日志）

**下载地址**（CodePlex 已停服，全部迁到 Microsoft GitHub Release）：

| 版本 | 用途 | 直链 |
|---|---|---|
| `AdventureWorks2019.bak` | 完整 OLTP，本字典对应版本 | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2019.bak> |
| `AdventureWorks2022.bak` | 最新版（schema 基本一致） | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak> |
| `AdventureWorks2017.bak` | 兼容 SQL Server 2017 | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2017.bak> |
| `AdventureWorksLT2019.bak` | 轻量版，仅 Sales 模块 12 张表 | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksLT2019.bak> |
| `AdventureWorksDW2019.bak` | 数仓星型模型，用于 BI | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksDW2019.bak> |
| `AdventureWorks-oltp-install-script.zip` | 原始 CSV + DDL 脚本（用于跨平台移植） | <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks-oltp-install-script.zip> |

**Release 总入口**：<https://github.com/microsoft/sql-server-samples/releases/tag/adventureworks>

**非 SQL Server 环境快捷方案**：
- Docker 一键起 SQL Server + AW：`docker run -d -e ACCEPT_EULA=Y -e SA_PASSWORD='YourStrong@Passw0rd' -p 1433:1433 chriseaton/adventureworks:latest`（仓库：<https://github.com/chriseaton/docker-adventureworks>）
- PostgreSQL 移植版：<https://github.com/lorint/AdventureWorks-for-Postgres>（68 张表 + 11 视图，hierarchyid → ltree 转换）
- PG 预构建 dump（最省事）：<https://github.com/timchapman/postgresql-adventureworks>

---

## 1. 数据库总览

### 1.1 Schema 划分（7 个 schema，71 张表）

| Schema | 表数 | 说明 |
|---|---|---|
| `Person` | 13 | 人员、地址、联系方式、国家/省份 |
| `HumanResources` | 6 | 员工、部门、班次、薪资 |
| `Production` | 25 | 产品、BOM、工单、工艺路线、库存位置、文档、照片 |
| `Purchasing` | 5 | 供应商、采购订单、运输方式 |
| `Sales` | 19 | 客户、销售订单、销售员、销售区域、货币、特价 |
| `dbo` | 3 | 管理类（版本、DDL 日志、错误日志） |

### 1.2 模块（Subject Area）划分（9 个模块）

| # | 模块 | 涉及 schema | 表数 | 说明 |
|---|---|---|---|---|
| 1 | Business Entities | Person | 1 | 业务实体根表，连接 vendor/customer/employee |
| 2 | People | Person | 13 | 人、地址、邮箱、电话、国家/省 |
| 3 | Human Resources | HumanResources | 6 | 员工、部门、班次、薪资历史 |
| 4 | Products | Production | 15 | 产品主数据、模型、分类、文档、照片、评价 |
| 5 | Manufacturing | Production | 8 | BOM、成本/价格历史、废品原因、工单、工艺路线 |
| 6 | Purchasing | Purchasing | 5 | 供应商、采购单、运输 |
| 7 | Inventory | Production | 2 | 库存位置、产品库存 |
| 8 | Sales | Sales | 19 | 销售、客户、订单、特价、销售员 |
| 9 | Admin | dbo | 3 | 管理与审计 |

### 1.3 核心关系图骨架

```
Person.BusinessEntity                              ← 业务实体根
  ├── Person.Person ──┬── HumanResources.Employee ─── Sales.SalesPerson
  │                   ├── Sales.Customer ────────── Sales.SalesOrderHeader
  │                   └── (vendor contact / individual / store contact)
  ├── Sales.Store (零售客户)
  └── Purchasing.Vendor

Production.Product ←─ 主数据
  ├── 自连接 BillOfMaterials  (Assembly → Component)
  ├── ProductInventory      → Production.Location
  ├── WorkOrder             → WorkOrderRouting → Location
  ├── ProductVendor         → Purchasing.Vendor
  ├── PurchaseOrderDetail   → Purchasing.PurchaseOrderHeader
  ├── SalesOrderDetail      → Sales.SalesOrderHeader
  └── TransactionHistory    (W/S/P 三类业务交易统一流水)

Sales.SalesOrderHeader
  ├── Customer / SalesPerson / SalesTerritory
  ├── BillToAddressID, ShipToAddressID → Person.Address
  ├── ShipMethodID → Purchasing.ShipMethod
  └── CurrencyRateID → Sales.CurrencyRate

Purchasing.PurchaseOrderHeader
  ├── EmployeeID → HumanResources.Employee
  ├── VendorID   → Purchasing.Vendor
  └── ShipMethodID → Purchasing.ShipMethod
```

---

## 2. 模块详解

> **图例**：N = Nullable，PK = Primary Key，FK = Foreign Key，AK = Alternate (Unique) Key。

---

## 模块 2 — People（Person schema）

> 个人客户、供应商、员工的姓名与地址。

### 2.1 `Person.Address` — 地址

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| AddressID | int | | identity | PK |
| AddressLine1 | nvarchar(60) | | | 街道地址第一行 |
| AddressLine2 | nvarchar(60) | ✓ | | 街道地址第二行 |
| City | nvarchar(30) | | | 城市 |
| StateProvinceID | int | | | FK → `Person.StateProvince` |
| PostalCode | nvarchar(15) | | | 邮编 |
| SpatialLocation | geography | ✓ | | 经纬度 |
| rowguid | uniqueidentifier | | newid() | 复制 ROWGUID |
| ModifiedDate | datetime | | getdate() | 最后更新时间 |

**PK**: AddressID
**FK**: StateProvinceID → Person.StateProvince
**Linked from**: BusinessEntityAddress.AddressID; SalesOrderHeader.BillToAddressID, ShipToAddressID
**Index**: IX_Address_AddressLine1_AddressLine2_City_StateProvinceID_PostalCode

### 2.2 `Person.AddressType` — 地址类型查找表

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| AddressTypeID | int | | identity | PK |
| Name | nvarchar(50) | | | Billing / Home / Shipping 等 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**PK**: AddressTypeID; **AK**: Name

### 2.3 `Person.BusinessEntity` — 业务实体根

供应商、客户、员工共享一个 ID 源。

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BusinessEntityID | int | | identity | PK |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**PK**: BusinessEntityID
**Linked from**: BusinessEntityAddress, BusinessEntityContact, Person.Person, Sales.Store, Purchasing.Vendor

### 2.4 `Person.BusinessEntityAddress` — 业务实体↔地址

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → BusinessEntity |
| AddressID | int | | PK / FK → Address |
| AddressTypeID | int | | PK / FK → AddressType |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

**PK** (复合): (BusinessEntityID, AddressID, AddressTypeID)

### 2.5 `Person.BusinessEntityContact` — 业务实体↔联系人

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → BusinessEntity |
| PersonID | int | | PK / FK → Person.Person |
| ContactTypeID | int | | PK / FK → ContactType |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 2.6 `Person.ContactType` — 联系人类型

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ContactTypeID | int | | PK / identity |
| Name | nvarchar(50) | | Owner / Purchasing Agent 等 |
| ModifiedDate | datetime | | |

### 2.7 `Person.CountryRegion` — 国家/地区

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CountryRegionCode | nvarchar(3) | | PK，ISO 国家代码 |
| Name | nvarchar(50) | | |
| ModifiedDate | datetime | | |

### 2.8 `Person.EmailAddress` — 邮箱

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Person.Person |
| EmailAddressID | int | | PK / identity |
| EmailAddress | nvarchar(50) | ✓ | 邮箱地址 |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 2.9 `Person.Password` — 密码

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Person.Person |
| PasswordHash | varchar(128) | | |
| PasswordSalt | varchar(10) | | |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 2.10 `Person.Person` — 人（核心表）

涵盖员工、客户联系人、供应商联系人。

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BusinessEntityID | int | | | PK / FK → BusinessEntity |
| PersonType | nchar(2) | | | SC=Store Contact, IN=Individual, SP=SalesPerson, EM=Employee, VC=Vendor Contact, GC=General Contact |
| NameStyle | bit | | 0 | 0=Western, 1=Eastern |
| Title | nvarchar(8) | ✓ | | Mr./Ms. |
| FirstName | nvarchar(50) | | | |
| MiddleName | nvarchar(50) | ✓ | | |
| LastName | nvarchar(50) | | | |
| Suffix | nvarchar(10) | ✓ | | Sr./Jr. |
| EmailPromotion | int | | 0 | 0/1/2 接收邮件营销 |
| AdditionalContactInfo | xml | ✓ | | |
| Demographics | xml | ✓ | | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**PK**: BusinessEntityID
**FK**: BusinessEntityID → BusinessEntity
**Linked from**: Employee, Customer, EmailAddress, Password, PersonCreditCard, PersonPhone, BusinessEntityContact
**Trigger**: iuPerson (After Insert/Update)

### 2.11 `Person.PersonPhone` — 电话

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Person |
| PhoneNumber | nvarchar(25) | | PK |
| PhoneNumberTypeID | int | | PK / FK → PhoneNumberType |
| ModifiedDate | datetime | | |

### 2.12 `Person.PhoneNumberType` — 电话类型

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| PhoneNumberTypeID | int | | PK / identity |
| Name | nvarchar(50) | | Cell / Home / Work 等 |
| ModifiedDate | datetime | | |

### 2.13 `Person.StateProvince` — 州/省

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| StateProvinceID | int | | identity | PK |
| StateProvinceCode | nchar(3) | | | ISO 州/省代码 |
| CountryRegionCode | nvarchar(3) | | | FK → CountryRegion |
| IsOnlyStateProvinceFlag | bit | | 1 | 1=仅用 CountryRegion |
| Name | nvarchar(50) | | | |
| TerritoryID | int | | | FK → Sales.SalesTerritory |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 2.14 视图（Person schema）

- `Person.vAdditionalContactInfo` — 从 XML 列展开联系信息
- `Person.vStateProvinceCountryRegion` — StateProvince ⨝ CountryRegion

---

## 模块 3 — Human Resources

### 3.1 `HumanResources.Department` — 部门

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| DepartmentID | smallint | | identity | PK |
| Name | nvarchar(50) | | | 部门名 |
| GroupName | nvarchar(50) | | | 所属事业群 |
| ModifiedDate | datetime | | getdate() | |

**PK**: DepartmentID; **AK**: Name

### 3.2 `HumanResources.Employee` — 员工

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BusinessEntityID | int | | | PK / FK → Person.Person |
| NationalIDNumber | nvarchar(15) | | | 国民身份号 |
| LoginID | nvarchar(256) | | | 网络登录账号 |
| OrganizationNode | hierarchyid | ✓ | | 组织层级（hierarchyid）|
| OrganizationLevel | smallint | ✓ | Computed | 层级深度 |
| JobTitle | nvarchar(50) | | | 职位名 |
| BirthDate | date | | | |
| MaritalStatus | nchar(1) | | | M/S |
| Gender | nchar(1) | | | M/F |
| HireDate | date | | | 入职日 |
| SalariedFlag | bit | | 1 | 0=Hourly, 1=Salaried |
| VacationHours | smallint | | 0 | 年假小时数 |
| SickLeaveHours | smallint | | 0 | 病假小时数 |
| CurrentFlag | bit | | 1 | 0=离职 1=在职 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**PK**: BusinessEntityID
**FK**: BusinessEntityID → Person.Person
**AK**: LoginID, NationalIDNumber
**Trigger**: dEmployee (Instead Of Delete — 禁止删除员工)
**Linked from**: EmployeeDepartmentHistory, EmployeePayHistory, JobCandidate, PurchaseOrderHeader.EmployeeID, SalesPerson

### 3.3 `HumanResources.EmployeeDepartmentHistory` — 员工部门调动

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Employee |
| DepartmentID | smallint | | PK / FK → Department |
| ShiftID | tinyint | | PK / FK → Shift |
| StartDate | date | | PK，进入部门日期 |
| EndDate | date | ✓ | 离开部门日期（NULL=当前部门）|
| ModifiedDate | datetime | | |

### 3.4 `HumanResources.EmployeePayHistory` — 员工薪资历史

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Employee |
| RateChangeDate | datetime | | PK，调薪日期 |
| Rate | money | | 时薪 |
| PayFrequency | tinyint | | 1=月薪, 2=双周薪 |
| ModifiedDate | datetime | | |

### 3.5 `HumanResources.JobCandidate` — 求职者

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| JobCandidateID | int | | PK / identity |
| BusinessEntityID | int | ✓ | FK → Employee（录用后填入）|
| Resume | xml | ✓ | XML 简历 |
| ModifiedDate | datetime | | |

### 3.6 `HumanResources.Shift` — 班次

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ShiftID | tinyint | | identity | PK |
| Name | nvarchar(50) | | | Day / Evening / Night |
| StartTime | time(7) | | | |
| EndTime | time(7) | | | |
| ModifiedDate | datetime | | getdate() | |

**AK**: Name; (StartTime, EndTime)

### 3.7 视图 / 存储过程 / 函数

- 视图: `vEmployee`, `vEmployeeDepartment`, `vEmployeeDepartmentHistory`, `vJobCandidate`, `vJobCandidateEducation`, `vJobCandidateEmployment`
- 存储过程: `uspGetEmployeeManagers`, `uspGetManagerEmployees`, `uspSearchCandidateResumes`, `uspUpdateEmployeeHireInfo`, `uspUpdateEmployeeLogin`, `uspUpdateEmployeePersonalInfo`
- 函数: `ufnGetContactInformation`

---

## 模块 4 — Products（Production schema 静态主数据部分）

### 4.1 `Production.Culture` — 语言

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CultureID | nchar(6) | | PK |
| Name | nvarchar(50) | | |
| ModifiedDate | datetime | | |

### 4.2 `Production.Document` — 产品维护文档（层级）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| DocumentNode | hierarchyid | | | PK，文档层级节点 |
| DocumentLevel | smallint | ✓ | Computed | 层级深度 |
| Title | nvarchar(50) | | | 文档标题 |
| Owner | int | | | FK → Employee |
| FolderFlag | bit | | 0 | 0=文件, 1=目录 |
| FileName | nvarchar(400) | | | |
| FileExtension | nvarchar(8) | | | |
| Revision | nchar(5) | | | 版次号 |
| ChangeNumber | int | | 0 | 工程变更号 |
| Status | tinyint | | | 1=待批, 2=已批, 3=作废 |
| DocumentSummary | nvarchar(MAX) | ✓ | | |
| Document | varbinary(MAX) | ✓ | | FileStream 文件 |
| rowguid | uniqueidentifier | | newid() | FileStream 必需 |
| ModifiedDate | datetime | | getdate() | |

### 4.3 `Production.Illustration` — 装配图

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| IllustrationID | int | | PK / identity |
| Diagram | xml | ✓ | 图纸 XML |
| ModifiedDate | datetime | | |

### 4.4 `Production.Product` — 产品（核心主数据）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductID | int | | identity | PK |
| Name | nvarchar(50) | | | 产品名 |
| ProductNumber | nvarchar(25) | | | 唯一产品编号 |
| MakeFlag | bit | | 1 | 0=外购, 1=自制 |
| FinishedGoodsFlag | bit | | 1 | 1=可销售 |
| Color | nvarchar(15) | ✓ | | |
| SafetyStockLevel | smallint | | | 安全库存 |
| ReorderPoint | smallint | | | 再订货点 |
| StandardCost | money | | | 标准成本 |
| ListPrice | money | | | 标价 |
| Size | nvarchar(5) | ✓ | | |
| SizeUnitMeasureCode | nchar(3) | ✓ | | FK → UnitMeasure |
| WeightUnitMeasureCode | nchar(3) | ✓ | | FK → UnitMeasure |
| Weight | decimal(8,2) | ✓ | | |
| DaysToManufacture | int | | | 制造天数 |
| ProductLine | nchar(2) | ✓ | | R/M/T/S = Road/Mountain/Touring/Standard |
| Class | nchar(2) | ✓ | | H/M/L |
| Style | nchar(2) | ✓ | | W/M/U = Women/Men/Universal |
| ProductSubcategoryID | int | ✓ | | FK → ProductSubcategory |
| ProductModelID | int | ✓ | | FK → ProductModel |
| SellStartDate | datetime | | | 开售日 |
| SellEndDate | datetime | ✓ | | 停售日 |
| DiscontinuedDate | datetime | ✓ | | 停产日 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**PK**: ProductID
**FK**: ProductModelID → ProductModel; ProductSubcategoryID → ProductSubcategory; SizeUnitMeasureCode, WeightUnitMeasureCode → UnitMeasure
**AK**: Name, ProductNumber
**Linked from (主要)**: BillOfMaterials (ProductAssemblyID + ComponentID 自连接), ProductCostHistory, ProductDocument, ProductInventory, ProductListPriceHistory, ProductReview, TransactionHistory, WorkOrder, ProductVendor, PurchaseOrderDetail, SalesOrderDetail, ShoppingCartItem, SpecialOfferProduct

### 4.5 `Production.ProductCategory` — 产品大类

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductCategoryID | int | | identity | PK |
| Name | nvarchar(50) | | | Bikes/Components/Clothing/Accessories |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 4.6 `Production.ProductDescription` — 产品描述（多语言）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductDescriptionID | int | | identity | PK |
| Description | nvarchar(400) | | | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 4.7 `Production.ProductDocument` — 产品↔文档

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductID | int | | PK / FK → Product |
| DocumentNode | hierarchyid | | PK / FK → Document |
| ModifiedDate | datetime | | |

### 4.8 `Production.ProductModel` — 产品型号

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductModelID | int | | PK / identity |
| Name | nvarchar(50) | | 型号名 |
| CatalogDescription | xml | ✓ | 目录描述 XML |
| Instructions | xml | ✓ | **制造说明 XML**（含工艺步骤）|
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 4.9 `Production.ProductModelIllustration` — 型号↔装配图

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductModelID | int | | PK / FK |
| IllustrationID | int | | PK / FK |
| ModifiedDate | datetime | | |

### 4.10 `Production.ProductModelProductDescriptionCulture` — 型号↔描述↔语言

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductModelID | int | | PK / FK |
| ProductDescriptionID | int | | PK / FK |
| CultureID | nchar(6) | | PK / FK |
| ModifiedDate | datetime | | |

### 4.11 `Production.ProductPhoto` — 产品照片

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductPhotoID | int | | PK / identity |
| ThumbNailPhoto | varbinary(MAX) | ✓ | 缩略图 |
| ThumbnailPhotoFileName | nvarchar(50) | ✓ | |
| LargePhoto | varbinary(MAX) | ✓ | 大图 |
| LargePhotoFileName | nvarchar(50) | ✓ | |
| ModifiedDate | datetime | | |

### 4.12 `Production.ProductProductPhoto` — 产品↔照片

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductID | int | | | PK / FK |
| ProductPhotoID | int | | | PK / FK |
| Primary | bit | | 0 | 1=主图 |
| ModifiedDate | datetime | | | |

### 4.13 `Production.ProductReview` — 产品评价

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductReviewID | int | | identity | PK |
| ProductID | int | | | FK → Product |
| ReviewerName | nvarchar(50) | | | |
| ReviewDate | datetime | | getdate() | |
| EmailAddress | nvarchar(50) | | | |
| Rating | int | | | 1-5 |
| Comments | nvarchar(3850) | ✓ | | |
| ModifiedDate | datetime | | | |

### 4.14 `Production.ProductSubcategory` — 产品子类

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductSubcategoryID | int | | PK / identity |
| ProductCategoryID | int | | FK → ProductCategory |
| Name | nvarchar(50) | | |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 4.15 `Production.UnitMeasure` — 计量单位

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| UnitMeasureCode | nchar(3) | | PK |
| Name | nvarchar(50) | | |
| ModifiedDate | datetime | | |

### 4.16 视图、存储过程、函数

- 视图: `vProductAndDescription`, `vProductModelCatalogDescription`, `vProductModelInstructions`（**从 ProductModel.Instructions XML 中展开 LocationID/SetupHours/MachineHours/LaborHours/LotSize/Step**，这是工艺路线的关键源）
- 存储过程: `uspGetBillOfMaterials` (递归 BOM 展开), `uspGetWhereUsedProductID` (反向 where-used)
- 函数: `ufnGetDocumentStatusText`, `ufnGetProductDealerPrice`, `ufnGetProductListPrice`, `ufnGetProductStandardCost`, `ufnGetStock`

---

## 模块 5 — Manufacturing（Production schema 业务事务部分）

### 5.1 `Production.BillOfMaterials` — BOM（物料清单）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BillOfMaterialsID | int | | identity | PK |
| ProductAssemblyID | int | ✓ | | FK → Product，**父件** |
| ComponentID | int | | | FK → Product，**子件** |
| StartDate | datetime | | getdate() | 生效起 |
| EndDate | datetime | ✓ | | 生效止 |
| UnitMeasureCode | nchar(3) | | | FK → UnitMeasure |
| BOMLevel | smallint | | | 层级（0=顶层装配, 1=Lv1 组件…）|
| PerAssemblyQty | decimal(8,2) | | 1.00 | 每件父件需要数量 |
| ModifiedDate | datetime | | getdate() | |

**PK**: BillOfMaterialsID
**AK**: (ProductAssemblyID, ComponentID, StartDate) clustered index
**FK**: ProductAssemblyID → Product; ComponentID → Product; UnitMeasureCode → UnitMeasure

### 5.2 `Production.ProductCostHistory` — 产品成本历史

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductID | int | | PK / FK |
| StartDate | datetime | | PK，生效起 |
| EndDate | datetime | ✓ | 生效止 |
| StandardCost | money | | |
| ModifiedDate | datetime | | |

### 5.3 `Production.ProductListPriceHistory` — 产品标价历史

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductID | int | | PK / FK |
| StartDate | datetime | | PK |
| EndDate | datetime | ✓ | |
| ListPrice | money | | |
| ModifiedDate | datetime | | |

### 5.4 `Production.ScrapReason` — 报废原因

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ScrapReasonID | smallint | | PK / identity |
| Name | nvarchar(50) | | 报废原因描述 |
| ModifiedDate | datetime | | |

### 5.5 `Production.TransactionHistory` — 当年业务交易流水

> 统一记录 PurchaseOrder / SalesOrder / WorkOrder 三类交易。

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| TransactionID | int | | identity | PK |
| ProductID | int | | | FK → Product |
| ReferenceOrderID | int | | | 关联 PO/SO/WO 的 ID |
| ReferenceOrderLineID | int | | 0 | 关联订单行号 |
| TransactionDate | datetime | | getdate() | |
| TransactionType | nchar(1) | | | **W=WorkOrder, S=SalesOrder, P=PurchaseOrder** |
| Quantity | int | | | |
| ActualCost | money | | | |
| ModifiedDate | datetime | | getdate() | |

### 5.6 `Production.TransactionHistoryArchive` — 历史年度交易归档

字段同 TransactionHistory，但 TransactionID 不为 identity，存储跨年数据。

### 5.7 `Production.WorkOrder` — 制造工单

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| WorkOrderID | int | | identity | PK |
| ProductID | int | | | FK → Product |
| OrderQty | int | | | 计划生产数 |
| StockedQty | int | | Computed: `OrderQty-ScrappedQty` | 入库合格数 |
| ScrappedQty | smallint | | | 检验不合格数 |
| StartDate | datetime | | | 开工日 |
| EndDate | datetime | ✓ | | 完工日 |
| DueDate | datetime | | | 交期 |
| ScrapReasonID | smallint | ✓ | | FK → ScrapReason |
| ModifiedDate | datetime | | getdate() | |

**PK**: WorkOrderID
**Trigger**: iWorkOrder, uWorkOrder（写入 TransactionHistory）

### 5.8 `Production.WorkOrderRouting` — 工单工艺路线（**APS 关键表**）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| WorkOrderID | int | | | PK / FK → WorkOrder |
| ProductID | int | | | PK / FK → Product |
| OperationSequence | smallint | | | PK，工序序号 |
| LocationID | smallint | ✓ | | FK → Location，加工工位 |
| ScheduledStartDate | datetime | ✓ | | 计划开工 |
| ScheduledEndDate | datetime | ✓ | | 计划完工 |
| ActualStartDate | datetime | ✓ | | 实际开工 |
| ActualEndDate | datetime | ✓ | | 实际完工 |
| ActualResourceHrs | decimal(9,4) | ✓ | | 实际工时 |
| PlannedCost | money | ✓ | | 计划成本 |
| ActualCost | money | ✓ | | 实际成本 |
| ModifiedDate | datetime | | getdate() | |

**PK**: (WorkOrderID, ProductID, OperationSequence)
**FK**: LocationID → Location; WorkOrderID → WorkOrder

---

## 模块 6 — Purchasing

### 6.1 `Purchasing.ProductVendor` — 产品↔供应商

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| ProductID | int | | PK / FK → Product |
| BusinessEntityID | int | | PK / FK → Vendor |
| AverageLeadTime | int | | 平均交付周期（天）|
| StandardPrice | money | | 标准单价 |
| LastReceiptCost | money | ✓ | 上次实际收货成本 |
| LastReceiptDate | datetime | ✓ | 上次收货日期 |
| MinOrderQty | int | | 注释写 max 但实际是 min |
| MaxOrderQty | int | | |
| OnOrderQty | int | ✓ | 在途数量 |
| UnitMeasureCode | nchar(3) | | FK → UnitMeasure |
| ModifiedDate | datetime | | |

### 6.2 `Purchasing.PurchaseOrderDetail` — 采购订单明细

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| PurchaseOrderID | int | | | PK / FK → POHeader |
| PurchaseOrderDetailID | int | | identity | PK |
| DueDate | datetime | | | |
| OrderQty | smallint | | | |
| ProductID | int | | | FK → Product |
| UnitPrice | money | | | 单价 |
| LineTotal | money | | Computed: `OrderQty*UnitPrice` | 行小计 |
| ReceivedQty | decimal(8,2) | | | 已收数 |
| RejectedQty | decimal(8,2) | | | 拒收数 |
| StockedQty | decimal(9,2) | | Computed: `ReceivedQty-RejectedQty` | 入库数 |
| ModifiedDate | datetime | | getdate() | |

**Trigger**: iPurchaseOrderDetail, uPurchaseOrderDetail（写入 TransactionHistory，并更新 POHeader.SubTotal）

### 6.3 `Purchasing.PurchaseOrderHeader` — 采购订单头

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| PurchaseOrderID | int | | identity | PK |
| RevisionNumber | tinyint | | 0 | 修订次数 |
| Status | tinyint | | 1 | 1=Pending, 2=Approved, 3=Rejected, 4=Complete |
| EmployeeID | int | | | FK → Employee（采购员）|
| VendorID | int | | | FK → Vendor |
| ShipMethodID | int | | | FK → ShipMethod |
| OrderDate | datetime | | getdate() | |
| ShipDate | datetime | ✓ | | 供应商发货日 |
| SubTotal | money | | 0.00 | Σ PurchaseOrderDetail.LineTotal |
| TaxAmt | money | | 0.00 | |
| Freight | money | | 0.00 | |
| TotalDue | money | | Computed | SubTotal+TaxAmt+Freight |
| ModifiedDate | datetime | | getdate() | |

**Trigger**: uPurchaseOrderHeader

### 6.4 `Purchasing.ShipMethod` — 运输方式

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ShipMethodID | int | | identity | PK |
| Name | nvarchar(50) | | | XRQ-TRUCK GROUND 等 |
| ShipBase | money | | 0.00 | 起步运费 |
| ShipRate | money | | 0.00 | 每磅运费 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 6.5 `Purchasing.Vendor` — 供应商

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BusinessEntityID | int | | | PK / FK → BusinessEntity |
| AccountNumber | nvarchar(15) | | | 供应商账号 |
| Name | nvarchar(50) | | | |
| CreditRating | tinyint | | | 1=Superior … 5=Below avg |
| PreferredVendorStatus | bit | | 1 | 1=优先供应商 |
| ActiveFlag | bit | | 1 | |
| PurchasingWebServiceURL | nvarchar(1024) | ✓ | | |
| ModifiedDate | datetime | | getdate() | |

**Trigger**: dVendor (Instead Of Delete — 禁止删除)

### 6.6 视图与函数

- 视图: `vVendorWithAddresses`, `vVendorWithContacts`
- 函数: `ufnGetPurchaseOrderStatusText`

---

## 模块 7 — Inventory

### 7.1 `Production.Location` — 制造/库存位置

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| LocationID | smallint | | identity | PK |
| Name | nvarchar(50) | | | 工位/仓库名 |
| CostRate | smallmoney | ✓ | 0.00 | 标准时薪成本 |
| Availability | decimal(8,2) | ✓ | 0.00 | 可用产能（小时）|
| ModifiedDate | datetime | ✓ | getdate() | |

**默认数据 14 个位置**：Tool Crib, Sheet Metal Racks, Paint Shop, Paint Storage, Metal Storage, Miscellaneous Storage, Subassembly, Frame Forming, Frame Welding, Debur and Polish, Paint, Specialized Paint, Subassembly, Final Assembly, Finished Goods Storage（部分名称重复使用）。

### 7.2 `Production.ProductInventory` — 产品库存

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ProductID | int | | | PK / FK |
| LocationID | smallint | | | PK / FK |
| Shelf | nvarchar(10) | | | 货架 |
| Bin | tinyint | | | 储位 |
| Quantity | smallint | | 0 | 数量 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

---

## 模块 8 — Sales

### 8.1 `Sales.CountryRegionCurrency` — 国家↔货币

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CountryRegionCode | nvarchar(3) | | PK / FK → CountryRegion |
| CurrencyCode | nchar(3) | | PK / FK → Currency |
| ModifiedDate | datetime | | |

### 8.2 `Sales.CreditCard` — 信用卡

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CreditCardID | int | | PK / identity |
| CardType | nvarchar(50) | | Visa/Master 等 |
| CardNumber | nvarchar(25) | | |
| ExpMonth | tinyint | | |
| ExpYear | smallint | | |
| ModifiedDate | datetime | | |

### 8.3 `Sales.Currency` — 货币

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CurrencyCode | nchar(3) | | PK，ISO 货币代码 |
| Name | nvarchar(50) | | |
| ModifiedDate | datetime | | |

### 8.4 `Sales.CurrencyRate` — 汇率

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| CurrencyRateID | int | | PK / identity |
| CurrencyRateDate | datetime | | |
| FromCurrencyCode | nchar(3) | | FK → Currency |
| ToCurrencyCode | nchar(3) | | FK → Currency |
| AverageRate | money | | 日均汇率 |
| EndOfDayRate | money | | 日终汇率 |
| ModifiedDate | datetime | | |

### 8.5 `Sales.Customer` — 客户

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| CustomerID | int | | identity | PK |
| PersonID | int | ✓ | | FK → Person.Person（个人客户）|
| StoreID | int | ✓ | | FK → Store（B2B 客户）|
| TerritoryID | int | ✓ | | FK → SalesTerritory |
| AccountNumber | varchar(10) | | Computed: `'AW'+leadingZeros(CustomerID)` | 自动生成账号 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**说明**：PersonID 和 StoreID 二选一，决定是个人客户还是经销商。

### 8.6 `Sales.PersonCreditCard` — 个人↔信用卡

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → Person |
| CreditCardID | int | | PK / FK → CreditCard |
| ModifiedDate | datetime | | |

### 8.7 `Sales.SalesOrderDetail` — 销售订单明细

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| SalesOrderID | int | | | PK / FK → SOHeader |
| SalesOrderDetailID | int | | identity | PK |
| CarrierTrackingNumber | nvarchar(25) | ✓ | | 运单号 |
| OrderQty | smallint | | | 订购数 |
| ProductID | int | | | FK → Product |
| SpecialOfferID | int | | | FK → SpecialOffer |
| UnitPrice | money | | | |
| UnitPriceDiscount | money | | 0.0 | |
| LineTotal | numeric(38,6) | | Computed: `UnitPrice*(1-Discount)*OrderQty` | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**Trigger**: iduSalesOrderDetail（写入 TransactionHistory，更新 SOHeader.SubTotal）

### 8.8 `Sales.SalesOrderHeader` — 销售订单头（核心事务表）

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| SalesOrderID | int | | identity | PK |
| RevisionNumber | tinyint | | 0 | |
| OrderDate | datetime | | getdate() | |
| DueDate | datetime | | | |
| ShipDate | datetime | ✓ | | |
| Status | tinyint | | 1 | 1=In process, 2=Approved, 3=Backordered, 4=Rejected, 5=Shipped, 6=Cancelled |
| OnlineOrderFlag | bit | | 1 | 1=在线下单 |
| SalesOrderNumber | nvarchar(25) | | Computed: `'SO'+SalesOrderID` | |
| PurchaseOrderNumber | nvarchar(25) | ✓ | | 客户的 PO 号 |
| AccountNumber | nvarchar(15) | ✓ | | |
| CustomerID | int | | | FK → Customer |
| SalesPersonID | int | ✓ | | FK → SalesPerson |
| TerritoryID | int | ✓ | | FK → SalesTerritory |
| BillToAddressID | int | | | FK → Address |
| ShipToAddressID | int | | | FK → Address |
| ShipMethodID | int | | | FK → ShipMethod |
| CreditCardID | int | ✓ | | FK → CreditCard |
| CreditCardApprovalCode | varchar(15) | ✓ | | |
| CurrencyRateID | int | ✓ | | FK → CurrencyRate |
| SubTotal | money | | 0.00 | Σ SalesOrderDetail.LineTotal |
| TaxAmt | money | | 0.00 | |
| Freight | money | | 0.00 | |
| TotalDue | money | | Computed | SubTotal+TaxAmt+Freight |
| Comment | nvarchar(128) | ✓ | | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

**Trigger**: uSalesOrderHeader（更新 SalesPerson.SalesYTD 和 SalesTerritory.SalesYTD）

### 8.9 `Sales.SalesOrderHeaderSalesReason` — 订单↔购买原因

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| SalesOrderID | int | | PK / FK |
| SalesReasonID | int | | PK / FK |
| ModifiedDate | datetime | | |

### 8.10 `Sales.SalesPerson` — 销售员

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| BusinessEntityID | int | | | PK / FK → Employee |
| TerritoryID | int | ✓ | | FK → SalesTerritory |
| SalesQuota | money | ✓ | | 年度配额 |
| Bonus | money | | 0.00 | 达标奖金 |
| CommissionPct | smallmoney | | 0.00 | 佣金比例 |
| SalesYTD | money | | 0.00 | 本年累计销售 |
| SalesLastYear | money | | 0.00 | 上年累计销售 |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 8.11 `Sales.SalesPersonQuotaHistory` — 销售配额历史

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK |
| QuotaDate | datetime | | PK |
| SalesQuota | money | | |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 8.12 `Sales.SalesReason` — 购买原因查找表

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| SalesReasonID | int | | PK / identity |
| Name | nvarchar(50) | | |
| ReasonType | nvarchar(50) | | 类别 |
| ModifiedDate | datetime | | |

### 8.13 `Sales.SalesTaxRate` — 销售税率

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| SalesTaxRateID | int | | identity | PK |
| StateProvinceID | int | | | FK |
| TaxType | tinyint | | | 1=Retail, 2=Wholesale, 3=All |
| TaxRate | smallmoney | | 0.00 | |
| Name | nvarchar(50) | | | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 8.14 `Sales.SalesTerritory` — 销售区域

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| TerritoryID | int | | identity | PK |
| Name | nvarchar(50) | | | Northwest/Southwest/Central/... |
| CountryRegionCode | nvarchar(3) | | | FK → CountryRegion |
| Group | nvarchar(50) | | | North America/Europe/Pacific |
| SalesYTD | money | | 0.00 | |
| SalesLastYear | money | | 0.00 | |
| CostYTD | money | | 0.00 | |
| CostLastYear | money | | 0.00 | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 8.15 `Sales.SalesTerritoryHistory` — 销售员区域调整历史

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK |
| TerritoryID | int | | PK / FK |
| StartDate | datetime | | PK |
| EndDate | datetime | ✓ | |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 8.16 `Sales.ShoppingCartItem` — 购物车

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| ShoppingCartItemID | int | | identity | PK |
| ShoppingCartID | nvarchar(50) | | | 购物车 ID（用户会话）|
| Quantity | int | | 1 | |
| ProductID | int | | | FK → Product |
| DateCreated | datetime | | getdate() | |
| ModifiedDate | datetime | | getdate() | |

### 8.17 `Sales.SpecialOffer` — 特价促销

| 列名 | 类型 | N | 默认 | 说明 |
|---|---|---|---|---|
| SpecialOfferID | int | | identity | PK |
| Description | nvarchar(255) | | | |
| DiscountPct | smallmoney | | 0.00 | |
| Type | nvarchar(50) | | | |
| Category | nvarchar(50) | | | Reseller/Customer |
| StartDate | datetime | | | |
| EndDate | datetime | | | |
| MinQty | int | | 0 | |
| MaxQty | int | ✓ | | |
| rowguid | uniqueidentifier | | newid() | |
| ModifiedDate | datetime | | getdate() | |

### 8.18 `Sales.SpecialOfferProduct` — 特价↔产品

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| SpecialOfferID | int | | PK / FK |
| ProductID | int | | PK / FK |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 8.19 `Sales.Store` — 零售商客户

| 列名 | 类型 | N | 说明 |
|---|---|---|---|
| BusinessEntityID | int | | PK / FK → BusinessEntity |
| Name | nvarchar(50) | | 店名 |
| SalesPersonID | int | ✓ | FK → SalesPerson |
| Demographics | xml | ✓ | 店铺画像 XML |
| rowguid | uniqueidentifier | | |
| ModifiedDate | datetime | | |

### 8.20 Sales 视图、函数

- 视图: `vIndividualCustomer`, `vPersonDemographics`, `vSalesPerson`, `vSalesPersonSalesByFiscalYears` (PIVOT 按财年汇总), `vStoreWithAddresses`, `vStoreWithContacts`, `vStoreWithDemographics`
- 函数: `ufnGetAccountingStartDate`, `ufnGetAccountingEndDate`, `ufnGetSalesOrderStatusText`, `ufnLeadingZeros`

---

## 模块 9 — Admin (dbo)

### 9.1 `dbo.AWBuildVersion` — 数据库版本

| 列名 | 类型 | 说明 |
|---|---|---|
| SystemInformationID | tinyint | PK / identity |
| Database Version | nvarchar(25) | 格式 9.yy.mm.dd.00 |
| VersionDate | datetime | |
| ModifiedDate | datetime | |

### 9.2 `dbo.DatabaseLog` — DDL 审计

由触发器 `ddlDatabaseTriggerLog` 写入。

| 列名 | 类型 | 说明 |
|---|---|---|
| DatabaseLogID | int | PK |
| PostTime | datetime | DDL 发生时间 |
| DatabaseUser | nvarchar(128) | |
| Event | nvarchar(128) | DDL 类型 |
| Schema | nvarchar(128) | |
| Object | nvarchar(128) | |
| TSQL | nvarchar(MAX) | 实际语句 |
| XmlEvent | xml | |

### 9.3 `dbo.ErrorLog` — 错误审计

由 `dbo.uspLogError` 在 CATCH 块中写入。

| 列名 | 类型 | 说明 |
|---|---|---|
| ErrorLogID | int | PK |
| ErrorTime | datetime | |
| UserName | nvarchar(128) | |
| ErrorNumber | int | |
| ErrorSeverity | int | |
| ErrorState | int | |
| ErrorProcedure | nvarchar(126) | |
| ErrorLine | int | |
| ErrorMessage | nvarchar(4000) | |

### 9.4 存储过程

- `dbo.uspLogError` — 输出参数 `@ErrorLogID`
- `dbo.uspPrintError` — 打印 CATCH 块捕获的错误

---

## 3. 全局触发器与计算列摘要

| 触发器 | 表 | 时机 | 作用 |
|---|---|---|---|
| iuPerson | Person.Person | After Insert/Update | 同步 ModifiedDate；阻止已是 Store 的 Customer 再插 Individual |
| dEmployee | HumanResources.Employee | Instead Of Delete | 禁止删除员工 |
| iWorkOrder | Production.WorkOrder | After Insert | 写入 TransactionHistory(W) |
| uWorkOrder | Production.WorkOrder | After Update | 写入 TransactionHistory(W) + ModifiedDate |
| iPurchaseOrderDetail | Purchasing.PurchaseOrderDetail | After Insert | 写入 TransactionHistory(P)；更新 POHeader.SubTotal |
| uPurchaseOrderDetail | Purchasing.PurchaseOrderDetail | After Update | 同上 |
| uPurchaseOrderHeader | Purchasing.PurchaseOrderHeader | After Update | RevisionNumber++ |
| dVendor | Purchasing.Vendor | Instead Of Delete | 禁止删除供应商 |
| iduSalesOrderDetail | Sales.SalesOrderDetail | After IUD | 写入 TransactionHistory(S)；更新 SOHeader.SubTotal |
| uSalesOrderHeader | Sales.SalesOrderHeader | After Update | 同步 SalesPerson.SalesYTD、SalesTerritory.SalesYTD |
| ddlDatabaseTriggerLog | (database-level) | DDL | 写入 dbo.DatabaseLog |

**典型计算列**：
- `WorkOrder.StockedQty = OrderQty - ScrappedQty`
- `PurchaseOrderDetail.LineTotal = OrderQty * UnitPrice`
- `PurchaseOrderDetail.StockedQty = ReceivedQty - RejectedQty`
- `PurchaseOrderHeader.TotalDue = SubTotal + TaxAmt + Freight`
- `SalesOrderDetail.LineTotal = UnitPrice*(1-Discount)*OrderQty`
- `SalesOrderHeader.TotalDue` 同上
- `SalesOrderHeader.SalesOrderNumber = 'SO' + SalesOrderID`
- `Customer.AccountNumber = 'AW' + leadingZeros(CustomerID)`

---

## 4. 数据规模（典型 AdventureWorks2017/2019 实例）

| 表 | 行数（近似）|
|---|---|
| Person.Person | ~19,972 |
| Sales.Customer | ~19,820 |
| Sales.SalesOrderHeader | ~31,465 |
| Sales.SalesOrderDetail | ~121,317 |
| Production.Product | 504 |
| Production.BillOfMaterials | 2,679 |
| Production.WorkOrder | 72,591 |
| Production.WorkOrderRouting | 67,131 |
| Production.Location | 14 |
| Production.ProductInventory | 1,069 |
| Purchasing.PurchaseOrderHeader | ~4,012 |
| Purchasing.PurchaseOrderDetail | ~8,845 |
| Purchasing.Vendor | 104 |
| Production.TransactionHistory | ~113,443 |

---

## 5. 对接 Palantir Ontology 的对象类型映射建议

| Palantir Object Type | 来源表 | 说明 |
|---|---|---|
| **Customer** | `Sales.Customer` + `Person.Person` / `Sales.Store` | 个人/B2B 统一 |
| **Person** | `Person.Person` | 联系人 |
| **Employee** | `HumanResources.Employee` | 关联到 Person |
| **Department** | `HumanResources.Department` | |
| **Shift** | `HumanResources.Shift` | |
| **Vendor** | `Purchasing.Vendor` | |
| **Product** | `Production.Product` | 含 Make/Buy 标志 |
| **ProductModel / Category / Subcategory** | `Production.Product*` | 分类树 |
| **BillOfMaterials (Link)** | `Production.BillOfMaterials` | 自连接为 Product→Product 的 Component Link |
| **WorkOrder** | `Production.WorkOrder` | 制造工单 |
| **WorkOperation** | `Production.WorkOrderRouting` | 工序，连到 Location |
| **Location / WorkCenter** | `Production.Location` | 工位/库位 |
| **Inventory** | `Production.ProductInventory` | Product×Location 库存 |
| **SalesOrder** | `Sales.SalesOrderHeader` | 头 |
| **SalesOrderLine** | `Sales.SalesOrderDetail` | 行 |
| **PurchaseOrder** | `Purchasing.PurchaseOrderHeader` | |
| **PurchaseOrderLine** | `Purchasing.PurchaseOrderDetail` | |
| **SalesTerritory** | `Sales.SalesTerritory` | |
| **SalesPerson** | `Sales.SalesPerson` | 派生自 Employee |
| **Promotion / SpecialOffer** | `Sales.SpecialOffer` | |
| **ScrapReason** | `Production.ScrapReason` | |
| **Transaction** | `Production.TransactionHistory` | 跨 PO/SO/WO 统一交易流水（W/S/P 三型）|
| **Address** | `Person.Address` | |
| **Document** | `Production.Document` | 含 hierarchyid 层级 |

**典型 Link Type**（基于 FK 推导）：
- `Customer ──places──> SalesOrder`
- `SalesOrder ──contains──> SalesOrderLine ──forProduct──> Product`
- `Product ──hasComponent──> Product` (via BillOfMaterials, 含 PerAssemblyQty/UnitMeasure/BOMLevel)
- `Product ──suppliedBy──> Vendor` (via ProductVendor)
- `Vendor ──fulfills──> PurchaseOrder ──contains──> PurchaseOrderLine ──forProduct──> Product`
- `WorkOrder ──produces──> Product`
- `WorkOrder ──hasOperation──> WorkOperation ──at──> Location`
- `Product ──storedAt──> Location` (via ProductInventory)
- `Employee ──worksIn──> Department`
- `Employee ──onShift──> Shift` (via EmployeeDepartmentHistory)
- `SalesPerson ──assignedTo──> SalesTerritory`
- `WorkOrder ──scrappedFor──> ScrapReason`
- `Transaction ──about──> Product / SalesOrder / PurchaseOrder / WorkOrder`

**已缺失的概念（需要扩展）**：
- 没有 **APS 排程方案**（`WorkOrderRouting` 只有单一计划/实际时间）→ 需新增 `ScheduleRun` / `ScheduledOperation`
- 没有 **MES 实时执行 / 传感器 / 测点 / 工序状态**（仅有静态工艺路线）→ 需挂接 Bosch 等数据集
- 没有 **质量检验明细**（只有 ScrapReason + ScrappedQty 数量）
- 没有 **CRM 商机/Lead/Opportunity/活动**（仅有客户与订单）
- 没有 **设备维护 / 故障 / 备件**

---

## 6. 资源链接

### 6.1 数据字典与文档

- **Dataedo 在线数据字典（本文档来源）**: <https://dataedo.com/samples/html2/AdventureWorks/index.html>
- **Dataedo HTML 老版本（每张表独立详情页）**: <https://dataedo.com/samples/html/AdventureWorks/doc/AdventureWorks_2/>
- **Microsoft Learn 官方安装文档**: <https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure>
- **ER 图（PDF）**: <https://blog.jpries.com/wp-content/uploads/2015/12/AdventureWorks2008_db_diagram.pdf>

### 6.2 数据下载（SQL Server 原生 .bak）

- **Release 总入口（所有版本）**: <https://github.com/microsoft/sql-server-samples/releases/tag/adventureworks>
- **2019 OLTP（推荐）**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2019.bak>
- **2022 OLTP（最新）**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2022.bak>
- **2017 OLTP**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks2017.bak>
- **LT 轻量版（仅 Sales 12 张表）**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksLT2019.bak>
- **DW 数仓星型版本**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksDW2019.bak>
- **原始 OLTP CSV + DDL 脚本（用于跨平台移植）**: <https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorks-oltp-install-script.zip>

### 6.3 非 SQL Server 部署

- **Docker（SQL Server + AW 预装）**: <https://github.com/chriseaton/docker-adventureworks>
  ```bash
  docker run -d -e ACCEPT_EULA=Y -e SA_PASSWORD='YourStrong@Passw0rd' \
    -p 1433:1433 chriseaton/adventureworks:latest
  ```
- **PostgreSQL 移植 (lorint)**：<https://github.com/lorint/AdventureWorks-for-Postgres> — 完整移植 68 张表 + 11 视图，含 hierarchyid → ltree 转换
- **PostgreSQL 预构建 dump (timchapman)**: <https://github.com/timchapman/postgresql-adventureworks> — `pg_restore AdventureWorksPG.gz` 一键导入
- **PostgreSQL CSV 已转换版本 (NorfolkDataSci)**: <https://github.com/NorfolkDataSci/adventure-works-postgres>

### 6.4 SQL Server 恢复命令示例

```sql
RESTORE DATABASE AdventureWorks2019
FROM DISK = '/var/opt/mssql/backup/AdventureWorks2019.bak'
WITH MOVE 'AdventureWorks2017'     TO '/var/opt/mssql/data/AdventureWorks2019.mdf',
     MOVE 'AdventureWorks2017_log' TO '/var/opt/mssql/data/AdventureWorks2019_log.ldf';
```

> 提示：逻辑文件名（MOVE 后的标识）保留了 2017 字样属于 Microsoft 官方 .bak 包装习惯，不影响数据库本身。可通过 `RESTORE FILELISTONLY FROM DISK = '...'` 查看确切的逻辑文件名。

---

*本文档基于 Dataedo 2017-05-30 生成的 AdventureWorks Data Dictionary 整理；视图/存储过程的列定义仅列要点，完整字段请参考源链接。*
