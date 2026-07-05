# AdventureWorks Schema (Clean)

> 71 张表，按 schema 分组。每行格式：`键 | 列名 | 类型 | 可空 | 默认/计算 | → FK 目标`
> 标记：`PK`=主键, `FK`=外键, `UQ`=唯一索引, `ID`=identity, `CP`=computed

---

## Schema: Person  (13 tables)

```
Person.Address
─────────────────────────────────────────────────────────────────
 PK  AddressID                 int                                 ID
     AddressLine1              nvarchar(60)
     AddressLine2              nvarchar(60)   NULL
     City                      nvarchar(30)
 FK  StateProvinceID           int                                 → Person.StateProvince
     PostalCode                nvarchar(15)
     SpatialLocation           geography      NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Person.AddressType
─────────────────────────────────────────────────────────────────
 PK  AddressTypeID             int                                 ID
 UQ  Name                      nvarchar(50)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Person.BusinessEntity
─────────────────────────────────────────────────────────────────
 PK  BusinessEntityID          int                                 ID
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Person.BusinessEntityAddress
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.BusinessEntity
 PK/FK  AddressID              int                                 → Person.Address
 PK/FK  AddressTypeID          int                                 → Person.AddressType
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Person.BusinessEntityContact
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.BusinessEntity
 PK/FK  PersonID               int                                 → Person.Person
 PK/FK  ContactTypeID          int                                 → Person.ContactType
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Person.ContactType
─────────────────────────────────────────────────────────────────
 PK  ContactTypeID             int                                 ID
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Person.CountryRegion
─────────────────────────────────────────────────────────────────
 PK  CountryRegionCode         nvarchar(3)
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Person.EmailAddress
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.Person
 PK     EmailAddressID         int                                 ID
        EmailAddress           nvarchar(50)   NULL
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Person.Password
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.Person
        PasswordHash           varchar(128)
        PasswordSalt           varchar(10)
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Person.Person
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.BusinessEntity
        PersonType             nchar(2)                         -- SC|IN|SP|EM|VC|GC
        NameStyle              bit                            0
        Title                  nvarchar(8)    NULL
        FirstName              nvarchar(50)
        MiddleName             nvarchar(50)   NULL
        LastName               nvarchar(50)
        Suffix                 nvarchar(10)   NULL
        EmailPromotion         int                            0
        AdditionalContactInfo  xml            NULL
        Demographics           xml            NULL
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Person.PersonPhone
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.Person
 PK     PhoneNumber            nvarchar(25)
 PK/FK  PhoneNumberTypeID      int                                 → Person.PhoneNumberType
        ModifiedDate           datetime                       getdate()

Person.PhoneNumberType
─────────────────────────────────────────────────────────────────
 PK  PhoneNumberTypeID         int                                 ID
     Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Person.StateProvince
─────────────────────────────────────────────────────────────────
 PK  StateProvinceID           int                                 ID
     StateProvinceCode         nchar(3)
 FK  CountryRegionCode         nvarchar(3)                         → Person.CountryRegion
     IsOnlyStateProvinceFlag   bit                            1
 UQ  Name                      nvarchar(50)
 FK  TerritoryID               int                                 → Sales.SalesTerritory
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()
```

---

## Schema: HumanResources  (6 tables)

```
HumanResources.Department
─────────────────────────────────────────────────────────────────
 PK  DepartmentID              smallint                            ID
 UQ  Name                      nvarchar(50)
     GroupName                 nvarchar(50)
     ModifiedDate              datetime                       getdate()

HumanResources.Employee
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.Person
 UQ     NationalIDNumber       nvarchar(15)
 UQ     LoginID                nvarchar(256)
        OrganizationNode       hierarchyid    NULL
        OrganizationLevel      smallint       NULL              CP: GetLevel()
        JobTitle               nvarchar(50)
        BirthDate              date
        MaritalStatus          nchar(1)
        Gender                 nchar(1)
        HireDate               date
        SalariedFlag           bit                            1
        VacationHours          smallint                       0
        SickLeaveHours         smallint                       0
        CurrentFlag            bit                            1
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

HumanResources.EmployeeDepartmentHistory
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → HumanResources.Employee
 PK/FK  DepartmentID           smallint                            → HumanResources.Department
 PK/FK  ShiftID                tinyint                             → HumanResources.Shift
 PK     StartDate              date
        EndDate                date           NULL
        ModifiedDate           datetime                       getdate()

HumanResources.EmployeePayHistory
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → HumanResources.Employee
 PK     RateChangeDate         datetime
        Rate                   money
        PayFrequency           tinyint                          -- 1=monthly, 2=biweekly
        ModifiedDate           datetime                       getdate()

HumanResources.JobCandidate
─────────────────────────────────────────────────────────────────
 PK     JobCandidateID         int                                 ID
 FK     BusinessEntityID       int            NULL                 → HumanResources.Employee
        Resume                 xml            NULL
        ModifiedDate           datetime                       getdate()

HumanResources.Shift
─────────────────────────────────────────────────────────────────
 PK  ShiftID                   tinyint                             ID
 UQ  Name                      nvarchar(50)
 UQ  StartTime                 time(7)
 UQ  EndTime                   time(7)
     ModifiedDate              datetime                       getdate()
```

---

## Schema: Production  (25 tables)

```
Production.BillOfMaterials
─────────────────────────────────────────────────────────────────
 PK     BillOfMaterialsID      int                                 ID
 FK     ProductAssemblyID      int            NULL                 → Production.Product
 FK     ComponentID            int                                 → Production.Product
        StartDate              datetime                       getdate()
        EndDate                datetime       NULL
 FK     UnitMeasureCode        nchar(3)                            → Production.UnitMeasure
        BOMLevel               smallint
        PerAssemblyQty         decimal(8,2)                   1.00
        ModifiedDate           datetime                       getdate()

Production.Culture
─────────────────────────────────────────────────────────────────
 PK  CultureID                 nchar(6)
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Production.Document
─────────────────────────────────────────────────────────────────
 PK  DocumentNode              hierarchyid
     DocumentLevel             smallint       NULL              CP: GetLevel()
     Title                     nvarchar(50)
 FK  Owner                     int                                 → HumanResources.Employee
     FolderFlag                bit                            0
     FileName                  nvarchar(400)
     FileExtension             nvarchar(8)
     Revision                  nchar(5)
     ChangeNumber              int                            0
     Status                    tinyint                          -- 1=Pending, 2=Approved, 3=Obsolete
     DocumentSummary           nvarchar(MAX)  NULL
     Document                  varbinary(MAX) NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.Illustration
─────────────────────────────────────────────────────────────────
 PK  IllustrationID            int                                 ID
     Diagram                   xml            NULL
     ModifiedDate              datetime                       getdate()

Production.Location
─────────────────────────────────────────────────────────────────
 PK  LocationID                smallint                            ID
 UQ  Name                      nvarchar(50)
     CostRate                  smallmoney     NULL           0.00
     Availability              decimal(8,2)   NULL           0.00
     ModifiedDate              datetime       NULL           getdate()

Production.Product
─────────────────────────────────────────────────────────────────
 PK  ProductID                 int                                 ID
 UQ  Name                      nvarchar(50)
 UQ  ProductNumber             nvarchar(25)
     MakeFlag                  bit                            1
     FinishedGoodsFlag         bit                            1
     Color                     nvarchar(15)   NULL
     SafetyStockLevel          smallint
     ReorderPoint              smallint
     StandardCost              money
     ListPrice                 money
     Size                      nvarchar(5)    NULL
 FK  SizeUnitMeasureCode       nchar(3)       NULL                 → Production.UnitMeasure
 FK  WeightUnitMeasureCode     nchar(3)       NULL                 → Production.UnitMeasure
     Weight                    decimal(8,2)   NULL
     DaysToManufacture         int
     ProductLine               nchar(2)       NULL              -- R|M|T|S
     Class                     nchar(2)       NULL              -- H|M|L
     Style                     nchar(2)       NULL              -- W|M|U
 FK  ProductSubcategoryID      int            NULL                 → Production.ProductSubcategory
 FK  ProductModelID            int            NULL                 → Production.ProductModel
     SellStartDate             datetime
     SellEndDate               datetime       NULL
     DiscontinuedDate          datetime       NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.ProductCategory
─────────────────────────────────────────────────────────────────
 PK  ProductCategoryID         int                                 ID
 UQ  Name                      nvarchar(50)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.ProductCostHistory
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK     StartDate              datetime
        EndDate                datetime       NULL
        StandardCost           money
        ModifiedDate           datetime                       getdate()

Production.ProductDescription
─────────────────────────────────────────────────────────────────
 PK  ProductDescriptionID      int                                 ID
     Description               nvarchar(400)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.ProductDocument
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK/FK  DocumentNode           hierarchyid                         → Production.Document
        ModifiedDate           datetime                       getdate()

Production.ProductInventory
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK/FK  LocationID             smallint                            → Production.Location
        Shelf                  nvarchar(10)
        Bin                    tinyint
        Quantity               smallint                       0
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Production.ProductListPriceHistory
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK     StartDate              datetime
        EndDate                datetime       NULL
        ListPrice              money
        ModifiedDate           datetime                       getdate()

Production.ProductModel
─────────────────────────────────────────────────────────────────
 PK  ProductModelID            int                                 ID
 UQ  Name                      nvarchar(50)
     CatalogDescription        xml            NULL
     Instructions              xml            NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.ProductModelIllustration
─────────────────────────────────────────────────────────────────
 PK/FK  ProductModelID         int                                 → Production.ProductModel
 PK/FK  IllustrationID         int                                 → Production.Illustration
        ModifiedDate           datetime                       getdate()

Production.ProductModelProductDescriptionCulture
─────────────────────────────────────────────────────────────────
 PK/FK  ProductModelID         int                                 → Production.ProductModel
 PK/FK  ProductDescriptionID   int                                 → Production.ProductDescription
 PK/FK  CultureID              nchar(6)                            → Production.Culture
        ModifiedDate           datetime                       getdate()

Production.ProductPhoto
─────────────────────────────────────────────────────────────────
 PK  ProductPhotoID            int                                 ID
     ThumbNailPhoto            varbinary(MAX) NULL
     ThumbnailPhotoFileName    nvarchar(50)   NULL
     LargePhoto                varbinary(MAX) NULL
     LargePhotoFileName        nvarchar(50)   NULL
     ModifiedDate              datetime                       getdate()

Production.ProductProductPhoto
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK/FK  ProductPhotoID         int                                 → Production.ProductPhoto
        Primary                bit                            0
        ModifiedDate           datetime                       getdate()

Production.ProductReview
─────────────────────────────────────────────────────────────────
 PK  ProductReviewID           int                                 ID
 FK  ProductID                 int                                 → Production.Product
     ReviewerName              nvarchar(50)
     ReviewDate                datetime                       getdate()
     EmailAddress              nvarchar(50)
     Rating                    int                              -- 1..5
     Comments                  nvarchar(3850) NULL
     ModifiedDate              datetime                       getdate()

Production.ProductSubcategory
─────────────────────────────────────────────────────────────────
 PK  ProductSubcategoryID      int                                 ID
 FK  ProductCategoryID         int                                 → Production.ProductCategory
 UQ  Name                      nvarchar(50)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Production.ScrapReason
─────────────────────────────────────────────────────────────────
 PK  ScrapReasonID             smallint                            ID
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Production.TransactionHistory
─────────────────────────────────────────────────────────────────
 PK  TransactionID             int                                 ID
 FK  ProductID                 int                                 → Production.Product
     ReferenceOrderID          int
     ReferenceOrderLineID      int                            0
     TransactionDate           datetime                       getdate()
     TransactionType           nchar(1)                         -- W|S|P
     Quantity                  int
     ActualCost                money
     ModifiedDate              datetime                       getdate()

Production.TransactionHistoryArchive
─────────────────────────────────────────────────────────────────
 PK  TransactionID             int
 FK  ProductID                 int                                 → Production.Product (user-defined)
     ReferenceOrderID          int
     ReferenceOrderLineID      int                            0
     TransactionDate           datetime                       getdate()
     TransactionType           nchar(1)
     Quantity                  int
     ActualCost                money
     ModifiedDate              datetime                       getdate()

Production.UnitMeasure
─────────────────────────────────────────────────────────────────
 PK  UnitMeasureCode           nchar(3)
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Production.WorkOrder
─────────────────────────────────────────────────────────────────
 PK  WorkOrderID               int                                 ID
 FK  ProductID                 int                                 → Production.Product
     OrderQty                  int
     StockedQty                int                            CP: OrderQty - ScrappedQty
     ScrappedQty               smallint
     StartDate                 datetime
     EndDate                   datetime       NULL
     DueDate                   datetime
 FK  ScrapReasonID             smallint       NULL                 → Production.ScrapReason
     ModifiedDate              datetime                       getdate()

Production.WorkOrderRouting
─────────────────────────────────────────────────────────────────
 PK/FK  WorkOrderID            int                                 → Production.WorkOrder
 PK/FK  ProductID              int                                 → Production.Product
 PK     OperationSequence      smallint
 FK     LocationID             smallint       NULL                 → Production.Location
        ScheduledStartDate     datetime       NULL
        ScheduledEndDate       datetime       NULL
        ActualStartDate        datetime       NULL
        ActualEndDate          datetime       NULL
        ActualResourceHrs      decimal(9,4)   NULL
        PlannedCost            money          NULL
        ActualCost             money          NULL
        ModifiedDate           datetime                       getdate()
```

---

## Schema: Purchasing  (5 tables)

```
Purchasing.ProductVendor
─────────────────────────────────────────────────────────────────
 PK/FK  ProductID              int                                 → Production.Product
 PK/FK  BusinessEntityID       int                                 → Purchasing.Vendor
        AverageLeadTime        int
        StandardPrice          money
        LastReceiptCost        money          NULL
        LastReceiptDate        datetime       NULL
        MinOrderQty            int
        MaxOrderQty            int
        OnOrderQty             int            NULL
 FK     UnitMeasureCode        nchar(3)                            → Production.UnitMeasure
        ModifiedDate           datetime                       getdate()

Purchasing.PurchaseOrderDetail
─────────────────────────────────────────────────────────────────
 PK/FK  PurchaseOrderID        int                                 → Purchasing.PurchaseOrderHeader
 PK     PurchaseOrderDetailID  int                                 ID
        DueDate                datetime
        OrderQty               smallint
 FK     ProductID              int                                 → Production.Product
        UnitPrice              money
        LineTotal              money                          CP: OrderQty * UnitPrice
        ReceivedQty            decimal(8,2)
        RejectedQty            decimal(8,2)
        StockedQty             decimal(9,2)                   CP: ReceivedQty - RejectedQty
        ModifiedDate           datetime                       getdate()

Purchasing.PurchaseOrderHeader
─────────────────────────────────────────────────────────────────
 PK  PurchaseOrderID           int                                 ID
     RevisionNumber            tinyint                        0
     Status                    tinyint                        1  -- 1=Pending,2=Approved,3=Rejected,4=Complete
 FK  EmployeeID                int                                 → HumanResources.Employee
 FK  VendorID                  int                                 → Purchasing.Vendor
 FK  ShipMethodID              int                                 → Purchasing.ShipMethod
     OrderDate                 datetime                       getdate()
     ShipDate                  datetime       NULL
     SubTotal                  money                          0.00
     TaxAmt                    money                          0.00
     Freight                   money                          0.00
     TotalDue                  money                          CP: SubTotal+TaxAmt+Freight
     ModifiedDate              datetime                       getdate()

Purchasing.ShipMethod
─────────────────────────────────────────────────────────────────
 PK  ShipMethodID              int                                 ID
 UQ  Name                      nvarchar(50)
     ShipBase                  money                          0.00
     ShipRate                  money                          0.00
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Purchasing.Vendor
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.BusinessEntity
 UQ     AccountNumber          nvarchar(15)
        Name                   nvarchar(50)
        CreditRating           tinyint                          -- 1..5
        PreferredVendorStatus  bit                            1
        ActiveFlag             bit                            1
        PurchasingWebServiceURL nvarchar(1024) NULL
        ModifiedDate           datetime                       getdate()
```

---

## Schema: Sales  (19 tables)

```
Sales.CountryRegionCurrency
─────────────────────────────────────────────────────────────────
 PK/FK  CountryRegionCode      nvarchar(3)                         → Person.CountryRegion
 PK/FK  CurrencyCode           nchar(3)                            → Sales.Currency
        ModifiedDate           datetime                       getdate()

Sales.CreditCard
─────────────────────────────────────────────────────────────────
 PK  CreditCardID              int                                 ID
     CardType                  nvarchar(50)
 UQ  CardNumber                nvarchar(25)
     ExpMonth                  tinyint
     ExpYear                   smallint
     ModifiedDate              datetime                       getdate()

Sales.Currency
─────────────────────────────────────────────────────────────────
 PK  CurrencyCode              nchar(3)
 UQ  Name                      nvarchar(50)
     ModifiedDate              datetime                       getdate()

Sales.CurrencyRate
─────────────────────────────────────────────────────────────────
 PK  CurrencyRateID            int                                 ID
     CurrencyRateDate          datetime
 FK  FromCurrencyCode          nchar(3)                            → Sales.Currency
 FK  ToCurrencyCode            nchar(3)                            → Sales.Currency
     AverageRate               money
     EndOfDayRate              money
 UQ  (CurrencyRateDate, FromCurrencyCode, ToCurrencyCode)
     ModifiedDate              datetime                       getdate()

Sales.Customer
─────────────────────────────────────────────────────────────────
 PK  CustomerID                int                                 ID
 FK  PersonID                  int            NULL                 → Person.Person
 FK  StoreID                   int            NULL                 → Sales.Store
 FK  TerritoryID               int            NULL                 → Sales.SalesTerritory
 UQ  AccountNumber             varchar(10)                    CP: 'AW'+leadingZeros(CustomerID)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Sales.PersonCreditCard
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.Person
 PK/FK  CreditCardID           int                                 → Sales.CreditCard
        ModifiedDate           datetime                       getdate()

Sales.SalesOrderDetail
─────────────────────────────────────────────────────────────────
 PK/FK  SalesOrderID           int                                 → Sales.SalesOrderHeader
 PK     SalesOrderDetailID     int                                 ID
        CarrierTrackingNumber  nvarchar(25)   NULL
        OrderQty               smallint
 FK     ProductID              int                                 → Production.Product
 FK     SpecialOfferID         int                                 → Sales.SpecialOfferProduct
        UnitPrice              money
        UnitPriceDiscount      money                          0.0
        LineTotal              numeric(38,6)                  CP: UnitPrice*(1-Discount)*OrderQty
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Sales.SalesOrderHeader
─────────────────────────────────────────────────────────────────
 PK  SalesOrderID              int                                 ID
     RevisionNumber            tinyint                        0
     OrderDate                 datetime                       getdate()
     DueDate                   datetime
     ShipDate                  datetime       NULL
     Status                    tinyint                        1  -- 1=InProcess,2=Approved,3=Backorder,4=Reject,5=Ship,6=Cancel
     OnlineOrderFlag           bit                            1
 UQ  SalesOrderNumber          nvarchar(25)                   CP: 'SO'+SalesOrderID
     PurchaseOrderNumber       nvarchar(25)   NULL
     AccountNumber             nvarchar(15)   NULL
 FK  CustomerID                int                                 → Sales.Customer
 FK  SalesPersonID             int            NULL                 → Sales.SalesPerson
 FK  TerritoryID               int            NULL                 → Sales.SalesTerritory
 FK  BillToAddressID           int                                 → Person.Address
 FK  ShipToAddressID           int                                 → Person.Address
 FK  ShipMethodID              int                                 → Purchasing.ShipMethod
 FK  CreditCardID              int            NULL                 → Sales.CreditCard
     CreditCardApprovalCode    varchar(15)    NULL
 FK  CurrencyRateID            int            NULL                 → Sales.CurrencyRate
     SubTotal                  money                          0.00
     TaxAmt                    money                          0.00
     Freight                   money                          0.00
     TotalDue                  money                          CP: SubTotal+TaxAmt+Freight
     Comment                   nvarchar(128)  NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Sales.SalesOrderHeaderSalesReason
─────────────────────────────────────────────────────────────────
 PK/FK  SalesOrderID           int                                 → Sales.SalesOrderHeader
 PK/FK  SalesReasonID          int                                 → Sales.SalesReason
        ModifiedDate           datetime                       getdate()

Sales.SalesPerson
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → HumanResources.Employee
 FK     TerritoryID            int            NULL                 → Sales.SalesTerritory
        SalesQuota             money          NULL
        Bonus                  money                          0.00
        CommissionPct          smallmoney                     0.00
        SalesYTD               money                          0.00
        SalesLastYear          money                          0.00
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Sales.SalesPersonQuotaHistory
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Sales.SalesPerson
 PK     QuotaDate              datetime
        SalesQuota             money
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Sales.SalesReason
─────────────────────────────────────────────────────────────────
 PK  SalesReasonID             int                                 ID
     Name                      nvarchar(50)
     ReasonType                nvarchar(50)
     ModifiedDate              datetime                       getdate()

Sales.SalesTaxRate
─────────────────────────────────────────────────────────────────
 PK  SalesTaxRateID            int                                 ID
 FK  StateProvinceID           int                                 → Person.StateProvince
 UQ  (StateProvinceID, TaxType)
     TaxType                   tinyint                          -- 1=Retail,2=Wholesale,3=All
     TaxRate                   smallmoney                     0.00
     Name                      nvarchar(50)
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Sales.SalesTerritory
─────────────────────────────────────────────────────────────────
 PK  TerritoryID               int                                 ID
 UQ  Name                      nvarchar(50)
 FK  CountryRegionCode         nvarchar(3)                         → Person.CountryRegion
     Group                     nvarchar(50)
     SalesYTD                  money                          0.00
     SalesLastYear             money                          0.00
     CostYTD                   money                          0.00
     CostLastYear              money                          0.00
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Sales.SalesTerritoryHistory
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Sales.SalesPerson
 PK/FK  TerritoryID            int                                 → Sales.SalesTerritory
 PK     StartDate              datetime
        EndDate                datetime       NULL
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Sales.ShoppingCartItem
─────────────────────────────────────────────────────────────────
 PK  ShoppingCartItemID        int                                 ID
     ShoppingCartID            nvarchar(50)
     Quantity                  int                            1
 FK  ProductID                 int                                 → Production.Product
     DateCreated               datetime                       getdate()
     ModifiedDate              datetime                       getdate()

Sales.SpecialOffer
─────────────────────────────────────────────────────────────────
 PK  SpecialOfferID            int                                 ID
     Description               nvarchar(255)
     DiscountPct               smallmoney                     0.00
     Type                      nvarchar(50)
     Category                  nvarchar(50)
     StartDate                 datetime
     EndDate                   datetime
     MinQty                    int                            0
     MaxQty                    int            NULL
     rowguid                   uniqueidentifier              newid()
     ModifiedDate              datetime                       getdate()

Sales.SpecialOfferProduct
─────────────────────────────────────────────────────────────────
 PK/FK  SpecialOfferID         int                                 → Sales.SpecialOffer
 PK/FK  ProductID              int                                 → Production.Product
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()

Sales.Store
─────────────────────────────────────────────────────────────────
 PK/FK  BusinessEntityID       int                                 → Person.BusinessEntity
        Name                   nvarchar(50)
 FK     SalesPersonID          int            NULL                 → Sales.SalesPerson
        Demographics           xml            NULL
        rowguid                uniqueidentifier              newid()
        ModifiedDate           datetime                       getdate()
```

---

## Schema: dbo  (3 tables)

```
dbo.AWBuildVersion
─────────────────────────────────────────────────────────────────
 PK  SystemInformationID       tinyint                             ID
     Database Version          nvarchar(25)
     VersionDate               datetime
     ModifiedDate              datetime                       getdate()

dbo.DatabaseLog
─────────────────────────────────────────────────────────────────
 PK  DatabaseLogID             int                                 ID
     PostTime                  datetime
     DatabaseUser              nvarchar(128)
     Event                     nvarchar(128)
     Schema                    nvarchar(128)
     Object                    nvarchar(128)
     TSQL                      nvarchar(MAX)
     XmlEvent                  xml

dbo.ErrorLog
─────────────────────────────────────────────────────────────────
 PK  ErrorLogID                int                                 ID
     ErrorTime                 datetime                       getdate()
     UserName                  nvarchar(128)
     ErrorNumber               int
     ErrorSeverity             int            NULL
     ErrorState                int            NULL
     ErrorProcedure            nvarchar(126)  NULL
     ErrorLine                 int            NULL
     ErrorMessage              nvarchar(4000)
```

---

## 外键关系汇总（按目标表分组）

```
→ Person.BusinessEntity
   ├── Person.Person.BusinessEntityID
   ├── Person.BusinessEntityAddress.BusinessEntityID
   ├── Person.BusinessEntityContact.BusinessEntityID
   ├── Sales.Store.BusinessEntityID
   └── Purchasing.Vendor.BusinessEntityID

→ Person.Person
   ├── HumanResources.Employee.BusinessEntityID
   ├── Sales.Customer.PersonID
   ├── Sales.PersonCreditCard.BusinessEntityID
   ├── Person.EmailAddress.BusinessEntityID
   ├── Person.Password.BusinessEntityID
   ├── Person.PersonPhone.BusinessEntityID
   └── Person.BusinessEntityContact.PersonID

→ Person.Address
   ├── Person.BusinessEntityAddress.AddressID
   ├── Sales.SalesOrderHeader.BillToAddressID
   └── Sales.SalesOrderHeader.ShipToAddressID

→ HumanResources.Employee
   ├── HumanResources.EmployeeDepartmentHistory.BusinessEntityID
   ├── HumanResources.EmployeePayHistory.BusinessEntityID
   ├── HumanResources.JobCandidate.BusinessEntityID
   ├── Purchasing.PurchaseOrderHeader.EmployeeID
   ├── Sales.SalesPerson.BusinessEntityID
   └── Production.Document.Owner

→ Production.Product
   ├── Production.BillOfMaterials.ProductAssemblyID  (self, parent)
   ├── Production.BillOfMaterials.ComponentID        (self, child)
   ├── Production.ProductCostHistory.ProductID
   ├── Production.ProductDocument.ProductID
   ├── Production.ProductInventory.ProductID
   ├── Production.ProductListPriceHistory.ProductID
   ├── Production.ProductProductPhoto.ProductID
   ├── Production.ProductReview.ProductID
   ├── Production.TransactionHistory.ProductID
   ├── Production.WorkOrder.ProductID
   ├── Production.WorkOrderRouting.ProductID
   ├── Purchasing.ProductVendor.ProductID
   ├── Purchasing.PurchaseOrderDetail.ProductID
   ├── Sales.SalesOrderDetail.ProductID
   ├── Sales.ShoppingCartItem.ProductID
   └── Sales.SpecialOfferProduct.ProductID

→ Production.Location
   ├── Production.ProductInventory.LocationID
   └── Production.WorkOrderRouting.LocationID

→ Production.WorkOrder
   └── Production.WorkOrderRouting.WorkOrderID

→ Sales.SalesOrderHeader
   ├── Sales.SalesOrderDetail.SalesOrderID
   └── Sales.SalesOrderHeaderSalesReason.SalesOrderID

→ Purchasing.PurchaseOrderHeader
   └── Purchasing.PurchaseOrderDetail.PurchaseOrderID

→ Sales.Customer
   └── Sales.SalesOrderHeader.CustomerID

→ Sales.SalesPerson
   ├── Sales.SalesOrderHeader.SalesPersonID
   ├── Sales.SalesPersonQuotaHistory.BusinessEntityID
   ├── Sales.SalesTerritoryHistory.BusinessEntityID
   └── Sales.Store.SalesPersonID

→ Sales.SalesTerritory
   ├── Sales.Customer.TerritoryID
   ├── Sales.SalesOrderHeader.TerritoryID
   ├── Sales.SalesPerson.TerritoryID
   ├── Sales.SalesTerritoryHistory.TerritoryID
   └── Person.StateProvince.TerritoryID

→ Purchasing.Vendor
   ├── Purchasing.ProductVendor.BusinessEntityID
   └── Purchasing.PurchaseOrderHeader.VendorID
```

---

## 索引与触发器速查（仅非平凡的）

```
触发器
─────────────────────────────────────────────────────────────────
Person.Person                  AFTER INSERT,UPDATE   iuPerson
HumanResources.Employee        INSTEAD OF DELETE     dEmployee
Production.WorkOrder           AFTER INSERT          iWorkOrder           → TransactionHistory(W)
Production.WorkOrder           AFTER UPDATE          uWorkOrder
Purchasing.PurchaseOrderDetail AFTER INSERT          iPurchaseOrderDetail → TransactionHistory(P), POHeader.SubTotal
Purchasing.PurchaseOrderDetail AFTER UPDATE          uPurchaseOrderDetail
Purchasing.PurchaseOrderHeader AFTER UPDATE          uPurchaseOrderHeader → RevisionNumber++
Purchasing.Vendor              INSTEAD OF DELETE     dVendor
Sales.SalesOrderDetail         AFTER IUD             iduSalesOrderDetail  → TransactionHistory(S), SOHeader.SubTotal
Sales.SalesOrderHeader         AFTER UPDATE          uSalesOrderHeader    → SalesPerson.SalesYTD, Territory.SalesYTD
database-level                 DDL                   ddlDatabaseTriggerLog → dbo.DatabaseLog

计算列
─────────────────────────────────────────────────────────────────
HumanResources.Employee.OrganizationLevel        = OrganizationNode.GetLevel()
Production.Document.DocumentLevel                = DocumentNode.GetLevel()
Production.WorkOrder.StockedQty                  = OrderQty - ScrappedQty
Purchasing.PurchaseOrderDetail.LineTotal         = OrderQty * UnitPrice
Purchasing.PurchaseOrderDetail.StockedQty        = ReceivedQty - RejectedQty
Purchasing.PurchaseOrderHeader.TotalDue          = SubTotal + TaxAmt + Freight
Sales.Customer.AccountNumber                     = 'AW' + leadingZeros(CustomerID)
Sales.SalesOrderDetail.LineTotal                 = UnitPrice * (1 - UnitPriceDiscount) * OrderQty
Sales.SalesOrderHeader.SalesOrderNumber          = 'SO' + SalesOrderID
Sales.SalesOrderHeader.TotalDue                  = SubTotal + TaxAmt + Freight
```
