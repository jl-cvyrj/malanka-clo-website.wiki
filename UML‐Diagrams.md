# Use Case Diagram

```UML
@startuml
left to right direction

actor "Customer" as Customer
actor "Administrator /\nManager" as Admin

rectangle "MALANKA.clo" {

usecase "View\ncatalog" as UC_Catalog
usecase "Filter products\nby category" as UC_Category
usecase "View\nproduct" as UC_Product
usecase "Select size" as UC_Size
usecase "Add product\nto cart" as UC_Cart
usecase "Edit cart" as UC_EditCart

usecase "Place\nstandard order" as UC_Order
usecase "Place international\norder" as UC_International

usecase "Enter\ncontact details" as UC_Contacts
usecase "Select delivery\nmethod" as UC_Delivery
usecase "Select payment\nterms" as UC_Payment

usecase "Receive\norder number" as UC_OrderNumber

usecase "Log in to\nadmin panel" as UC_Login

usecase "Manage\nproducts" as UC_Products
usecase "Add product" as UC_AddProduct
usecase "Edit product" as UC_EditProduct
usecase "Hide product" as UC_DeleteProduct

usecase "Manage\ncategories" as UC_Categories
usecase "Manage\nsizes" as UC_Sizes
usecase "Manage\nphotos" as UC_Images

usecase "View\norders" as UC_Orders
usecase "Change order\nstatus" as UC_OrderStatus
usecase "Change payment\nstatus" as UC_PaymentStatus
}

Customer --> UC_Catalog
Customer --> UC_Category
Customer --> UC_Product
Customer --> UC_Cart
Customer --> UC_EditCart
Customer --> UC_Order
Customer --> UC_International

UC_Cart .> UC_Product : <<include>>
UC_Cart .> UC_Size : <<include>>

UC_Order .> UC_Contacts : <<include>>
UC_Order .> UC_Delivery : <<include>>
UC_Order .> UC_Payment : <<include>>
UC_Order .> UC_OrderNumber : <<include>>

UC_International .> UC_Contacts : <<include>>
UC_International .> UC_OrderNumber : <<include>>


Admin -->UC_Login
Admin --> UC_Products
Admin -->UC_Categories
Admin -->UC_Sizes
Admin -->UC_Images
Admin --> UC_Orders

UC_Products .> UC_AddProduct : <<include>>
UC_Products .> UC_EditProduct : <<include>>
UC_Products .> UC_DeleteProduct : <<include>>

Admin --> UC_OrderStatus
Admin --> UC_PaymentStatus

@enduml
```

# Class Diagram

```UML
@startuml

class Category {
    +id: Long
    +name: String
    +slug: String
    +sortOrder: Integer
    +active: Boolean
}

class Product {
    +id: Long
    +name: String
    +slug: String
    +description: String
    +price: BigDecimal
    +currency: String
    +active: Boolean
    +createdAt: Instant
    +updatedAt: Instant
}

class ProductImage {
    +id: Long
    +url: String
    +altText: String
    +sortOrder: Integer
}

class ProductSize {
    +id: Long
    +sizeCode: String
    +available: Boolean
}

class Order {
    +id: Long
    +orderNumber: String
    +type: OrderType
    +status: OrderStatus

    +customerName: String
    +phone: String
    +email: String

    +country: String
    +city: String
    +address: String

    +deliveryMethod: DeliveryMethod
    +paymentMethod: PaymentMethod
    +paymentStatus: PaymentStatus

    +totalAmount: BigDecimal
    +currency: String

    +comment: String
    +createdAt: Instant
    +updatedAt: Instant
}

class OrderItem {
    +id: Long

    +productName: String
    +size: String
    +quantity: Integer
    +unitPrice: BigDecimal
}

class AdminUser {
    +id: Long
    +username: String
    +passwordHash: String
    +role: String
    +enabled: Boolean
}

enum OrderType {
    DOMESTIC
    INTERNATIONAL
}

enum OrderStatus {
    NEW
    CONFIRMED
    IN_PRODUCTION
    READY
    SENT
    COMPLETED
    CANCELLED
}

enum PaymentStatus {
    UNPAID
    PARTIALLY_PAID
    PAID
}

enum DeliveryMethod {
    BELPOST
    EUROPOST
    MANAGER
}

enum PaymentMethod {
    FULL_PREPAYMENT
    PARTIAL_PREPAYMENT
    PAY_ON_RECEIPT
}

Category "1" -- "*" Product
Product "1" -- "*" ProductImage
Product "1" -- "*" ProductSize

Order "1" -- "*" OrderItem
Product "1" -- "*" OrderItem

@enduml
```