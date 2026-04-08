# Diagramas ER, Classes e Sequencia - XCommerce Microservices

## Indice
1. [Diagrama ER (Entity-Relationship)](#1-diagrama-er)
2. [Diagrama de Classes](#2-diagrama-de-classes)
3. [Diagramas de Sequencia](#3-diagramas-de-sequencia)

---

## 1. Diagrama ER

### 1.1 ER Global - Todos os Microservicos

```mermaid
erDiagram
    %% ===== AUTH SERVICE DATABASE (xcommerce_auth) =====
    AUTH_USER {
        Long id PK
        String username UK
        String email UK
        String password
        String role
        Boolean active
    }

    %% ===== USER SERVICE DATABASE (xcommerce_users) =====
    USER {
        Long id PK
        String username UK
        String email UK
        String password
        String firstName
        String lastName
        String address
        String role
        Boolean active
    }

    %% ===== CATALOG SERVICE DATABASE (xcommerce_catalog) =====
    BRAND {
        Long id PK
        String name UK
        Boolean active
    }

    CATEGORY {
        Long id PK
        String name UK
        Long parent_category_id FK
        Boolean active
    }

    PRODUCT {
        Long id PK
        String name
        String barcode
        String description
        String image
        BigDecimal price
        BigDecimal discount
        Integer quantity
        BigDecimal weight
        Boolean active
        Long brand_id FK
        Long category_id FK
    }

    REVIEW {
        Long id PK
        Long product_id FK
        String eval
        Float grade
    }

    %% ===== CART SERVICE DATABASE (xcommerce_cart) =====
    CART_ITEM {
        Long id PK
        String username
        Long product_id
        Integer quantity
    }

    %% ===== ORDER SERVICE DATABASE (xcommerce_orders) =====
    ORDER {
        Long id PK
        String username
        Long productId
        Integer quantity
        LocalDateTime orderDate
        Double totalAmount
        OrderStatus status
    }

    ORDER_ITEM {
        Long id PK
        Long productId
        Integer quantity
        Double price
    }

    %% ===== INVENTORY SERVICE DATABASE (xcommerce_inventory) =====
    INVENTORY {
        Long id PK
        Long productId
        Integer quantity
    }

    %% ===== RELATIONSHIPS =====
    BRAND ||--o{ PRODUCT : "tem"
    CATEGORY ||--o{ PRODUCT : "contem"
    CATEGORY ||--o{ CATEGORY : "subcategoria"
    PRODUCT ||--o{ REVIEW : "tem"
    ORDER ||--o{ ORDER_ITEM : "contem"

    %% Cross-service logical references (not FK)
    CART_ITEM }o..|| PRODUCT : "referencia productId"
    ORDER }o..|| USER : "referencia username"
    INVENTORY }o..|| PRODUCT : "referencia productId"
    AUTH_USER ||..|| USER : "sincronizado"
```

### 1.2 ER - Catalog Service (Detalhe)

```mermaid
erDiagram
    BRAND {
        Long id PK "GeneratedValue IDENTITY"
        String name UK "NOT NULL"
        Boolean active "DEFAULT true"
    }

    CATEGORY {
        Long id PK "GeneratedValue IDENTITY"
        String name UK "NOT NULL"
        Long parent_category_id FK "NULLABLE - auto-referencia"
        Boolean active "DEFAULT true"
    }

    PRODUCT {
        Long id PK "GeneratedValue IDENTITY"
        String name "NOT NULL"
        String barcode "NULLABLE"
        String description "length 1000"
        String image "NULLABLE"
        BigDecimal price "NOT NULL"
        BigDecimal discount "NULLABLE"
        Integer quantity "NULLABLE"
        BigDecimal weight "NULLABLE"
        Boolean active "DEFAULT true"
        Long brand_id FK "ManyToOne EAGER"
        Long category_id FK "ManyToOne EAGER"
    }

    REVIEW {
        Long id PK "GeneratedValue IDENTITY"
        Long product_id FK "NOT NULL - ManyToOne LAZY"
        String eval "NOT NULL, length 2000"
        Float grade "NULLABLE"
    }

    BRAND ||--o{ PRODUCT : "brandEntity"
    CATEGORY ||--o{ PRODUCT : "categoryEntity"
    CATEGORY ||--o{ CATEGORY : "parentCategory -> subCategories"
    PRODUCT ||--o{ REVIEW : "product -> reviews (CASCADE ALL, orphanRemoval)"
```

### 1.3 ER - Order Service (Detalhe)

```mermaid
erDiagram
    ORDER {
        Long id PK "GeneratedValue IDENTITY"
        String username "utilizador que fez a encomenda"
        Long productId "produto principal (legacy)"
        Integer quantity "quantidade principal (legacy)"
        LocalDateTime orderDate "data da encomenda"
        Double totalAmount "valor total"
        OrderStatus status "HANDLING|SHIPPED|DELIVERED|ONHOLD|CANCELED"
    }

    ORDER_ITEM {
        Long id PK "GeneratedValue IDENTITY"
        Long productId "referencia ao produto"
        Integer quantity "quantidade do item"
        Double price "preco unitario"
    }

    ORDER ||--o{ ORDER_ITEM : "items (CASCADE ALL)"
```

---

## 2. Diagrama de Classes

### 2.1 Diagrama de Classes Global - Entidades e DTOs

```mermaid
classDiagram
    direction TB

    %% ===== AUTH SERVICE =====
    namespace AuthService {
        class AuthUser {
            -Long id
            -String username
            -String email
            -String password
            -String role
            -Boolean active
        }

        class AuthController {
            +register(RegisterRequest) ResponseEntity
            +login(LoginRequest) ResponseEntity
            +authenticate(LoginRequest) ResponseEntity
            +syncInternal(UserSyncRequest) ResponseEntity
        }

        class TokenService {
            -String secret
            +generateToken(String username, String role) String
        }

        class AuthProducer {
            -KafkaTemplate kafkaTemplate
            +sendLoginEvent(String username) void
        }

        class UserSyncService {
            +sync(UserSyncRequest request) void
        }

        class LoginRequest {
            +String username
            +String password
        }

        class LoginResponse {
            +String token
        }

        class RegisterRequest {
            +String username
            +String password
            +String email
            +String firstName
            +String lastName
            +String address
        }

        class UserSyncRequest {
            +String username
            +String email
            +String passwordHash
            +String role
            +Boolean active
            +String firstName
            +String lastName
            +String address
        }
    }

    AuthController --> TokenService : usa
    AuthController --> AuthProducer : usa
    AuthController --> UserSyncService : usa
    AuthController --> AuthUser : gere
    AuthController ..> LoginRequest : recebe
    AuthController ..> LoginResponse : retorna
    AuthController ..> RegisterRequest : recebe

    %% ===== USER SERVICE =====
    namespace UserService {
        class User {
            -Long id
            -String username
            -String email
            -String password
            -String newPassword
            -String firstName
            -String lastName
            -String address
            -String role
            -Boolean active
        }

        class UserController {
            +createUser(UserRequest) ResponseEntity
            +createAdmin(UserRequest) ResponseEntity
            +createSuperAdmin(UserRequest) ResponseEntity
            +getAllUsers() ResponseEntity
            +getUserById(Long id) ResponseEntity
            +getUserByUsername(String username) ResponseEntity
            +updateUser(Long id, UserRequest) ResponseEntity
            +syncInternal(AuthUserSyncRequest) ResponseEntity
        }

        class UserProducer {
            -KafkaTemplate kafkaTemplate
            +sendUserCreatedEvent(String username) void
        }

        class AuthSyncService {
            +sync(AuthUserSyncRequest request) void
        }

        class UserRequest {
            +String username
            +String email
            +String password
            +String firstName
            +String lastName
            +String address
            +String role
            +Boolean active
        }

        class UserResponse {
            +Long id
            +String username
            +String email
            +String firstName
            +String lastName
            +String address
            +String role
            +Boolean active
            +from(User user)$ UserResponse
        }
    }

    UserController --> UserProducer : usa
    UserController --> AuthSyncService : usa
    UserController --> User : gere
    UserController ..> UserRequest : recebe
    UserController ..> UserResponse : retorna

    %% ===== CATALOG SERVICE =====
    namespace CatalogService {
        class Brand {
            -Long id
            -String name
            -Boolean active
            -List~Product~ products
        }

        class Category {
            -Long id
            -String name
            -Category parentCategory
            -Boolean active
            -List~Category~ subCategories
            -List~Product~ products
        }

        class Product {
            -Long id
            -String name
            -String barcode
            -String description
            -String image
            -BigDecimal price
            -BigDecimal discount
            -Integer quantity
            -BigDecimal weight
            -Boolean active
            -Brand brandEntity
            -Category categoryEntity
            -List~Review~ reviews
            +getCategory() String
            +getBrand() String
            +getBrandId() Long
            +getCategoryId() Long
        }

        class Review {
            -Long id
            -Product product
            -String eval
            -Float grade
        }

        class ProductController {
            +getAllProducts() ResponseEntity
            +searchProducts(params) ResponseEntity
            +getProductById(Long id) ResponseEntity
            +createProduct(ProductRequest) ResponseEntity
            +updateProduct(Long id, ProductRequest) ResponseEntity
            +deleteProduct(Long id) ResponseEntity
            +getProductPrice(Long id) ResponseEntity
            +getReviews(Long id) ResponseEntity
            +createReview(Long id, Review) ResponseEntity
        }

        class BrandController {
            +getAllBrands() ResponseEntity
            +createBrand(Brand) ResponseEntity
            +updateBrand(Long id, Brand) ResponseEntity
            +deactivateBrand(Long id) ResponseEntity
        }

        class CategoryController {
            +getAllCategories() ResponseEntity
            +createCategory(CategoryRequest) ResponseEntity
            +updateCategory(Long id, CategoryRequest) ResponseEntity
            +deactivateCategory(Long id) ResponseEntity
        }

        class CatalogProducer {
            -KafkaTemplate kafkaTemplate
            +sendProductCreatedEvent(Product product) void
        }

        class InventorySyncService {
            +syncProduct(Product product) void
        }

        class ProductRequest {
            +String name
            +String barcode
            +String description
            +String image
            +BigDecimal price
            +BigDecimal discount
            +Integer quantity
            +BigDecimal weight
            +Boolean active
            +String brand
            +Long brandId
            +String category
            +Long categoryId
        }

        class ProductResponse {
            +Long id
            +String name
            +String barcode
            +String description
            +String image
            +BigDecimal price
            +BigDecimal discount
            +Integer quantity
            +BigDecimal weight
            +Boolean active
            +String brand
            +Long brandId
            +String category
            +Long categoryId
            +from(Product product)$ ProductResponse
        }

        class CategoryRequest {
            +String name
            +Long parentCategoryId
            +Boolean active
        }

        class ReviewResponse {
            +Long id
            +String comment
            +Float rating
            +from(Review review)$ ReviewResponse
        }
    }

    Brand "1" --> "*" Product : products
    Category "1" --> "*" Product : products
    Category "1" --> "*" Category : subCategories
    Product "1" --> "*" Review : reviews
    Product "*" --> "1" Brand : brandEntity
    Product "*" --> "1" Category : categoryEntity
    ProductController --> CatalogProducer : usa
    ProductController --> InventorySyncService : usa
    ProductController --> Product : gere
    ProductController ..> ProductRequest : recebe
    ProductController ..> ProductResponse : retorna

    %% ===== CART SERVICE =====
    namespace CartService {
        class CartItem {
            -Long id
            -String username
            -Long productId
            -Integer quantity
        }

        class CartController {
            +getMyCart(String username) ResponseEntity
            +addToCart(String username, CartItemRequest) ResponseEntity
            +decreaseProductQuantity(String username, CartProductRequest) ResponseEntity
            +removeProduct(String username, CartProductRequest) ResponseEntity
            +clearMyCart(String username) ResponseEntity
        }

        class CartConsumer {
            +handleUserEvent(String message) void
        }

        class CartItemRequest {
            +Long productId
            +Integer quantity
        }

        class CartItemResponse {
            +Long id
            +String username
            +Long productId
            +Integer quantity
            +from(CartItem item)$ CartItemResponse
        }

        class CartProductRequest {
            +Long productId
            +Integer quantity
        }
    }

    CartController --> CartItem : gere
    CartController ..> CartItemRequest : recebe
    CartController ..> CartItemResponse : retorna

    %% ===== ORDER SERVICE =====
    namespace OrderService {
        class Order {
            -Long id
            -String username
            -Long productId
            -Integer quantity
            -LocalDateTime orderDate
            -Double totalAmount
            -OrderStatus status
            -List~OrderItem~ items
        }

        class OrderItem {
            -Long id
            -Long productId
            -Integer quantity
            -Double price
        }

        class OrderStatus {
            <<enumeration>>
            HANDLING
            SHIPPED
            DELIVERED
            ONHOLD
            CANCELED
        }

        class OrderController {
            +createOrder(CreateOrderRequest) ResponseEntity
            +checkout(String username) ResponseEntity
            +getOrder(Long id) ResponseEntity
            +getOrdersByCustomer(String username) ResponseEntity
            +getOrdersBackOffice(params) ResponseEntity
            +updateStatus(Long id, OrderStatus) ResponseEntity
        }

        class OrderServiceClass {
            +createOrder(String username) Order
            +createDirectOrder(String username, CreateOrderRequest) Order
            +getOrdersByCustomer(String username) List~Order~
            +updateOrderStatus(Long id, OrderStatus) Order
        }

        class OrderRemoteService {
            +getCartItems(String username) List~CartItemDTO~
            +clearCart(String username) void
            +checkStock(Long productId, Integer qty) Boolean
            +decreaseStock(Long productId, Integer qty) void
            +getProductPrice(Long productId) BigDecimal
        }

        class CartClient {
            <<interface>>
            +getCartItems(String username) List~CartItemDTO~
            +clearCart(String username) void
        }

        class InventoryClient {
            <<interface>>
            +checkStock(Long productId, Integer qty) Boolean
            +decreaseStock(Long productId, Integer qty) void
        }

        class CatalogClient {
            <<interface>>
            +getProductPrice(Long productId) BigDecimal
        }

        class OrderProducer {
            -KafkaTemplate kafkaTemplate
            +sendOrderEvents(String username, Long productId, Integer qty) void
        }

        class OrderPaymentListener {
            +handlePaymentEvent(String message) void
        }

        class OrderResponse {
            +Long id
            +String username
            +Long productId
            +Integer quantity
            +LocalDateTime orderDate
            +Double totalAmount
            +OrderStatus status
            +List~OrderItemResponse~ items
            +from(Order order)$ OrderResponse
        }

        class CreateOrderRequest {
            +String username
            +Long productId
            +Integer quantity
        }
    }

    Order "1" --> "*" OrderItem : items
    Order --> OrderStatus : status
    OrderController --> OrderServiceClass : usa
    OrderServiceClass --> OrderRemoteService : usa
    OrderServiceClass --> OrderProducer : usa
    OrderRemoteService --> CartClient : usa
    OrderRemoteService --> InventoryClient : usa
    OrderRemoteService --> CatalogClient : usa
    OrderController ..> CreateOrderRequest : recebe
    OrderController ..> OrderResponse : retorna

    %% ===== INVENTORY SERVICE =====
    namespace InventoryService {
        class Inventory {
            -Long id
            -Long productId
            -Integer quantity
        }

        class InventoryController {
            +checkStock(Long productId, Integer qty) ResponseEntity
            +decrease(Long productId, Integer qty) ResponseEntity
            +sync(Long productId, Integer qty) ResponseEntity
        }

        class InventoryServiceClass {
            +isInStock(Long productId, Integer qty) Boolean
            +decreaseStock(Long productId, Integer qty) void
            +syncStock(Long productId, Integer qty) void
        }

        class InventoryConsumer {
            +handleProductEvent(String message) void
            +handleOrderEvent(String message) void
        }
    }

    InventoryController --> InventoryServiceClass : usa
    InventoryController --> Inventory : gere

    %% ===== PAYMENT SERVICE =====
    namespace PaymentService {
        class PaymentRequest {
            +Long orderId
            +Double amount
            +String cardNumber
            +String method
        }

        class PaymentController {
            +processPayment(PaymentRequest) ResponseEntity
        }

        class PaymentServiceClass {
            +process(PaymentRequest) String
        }
    }

    PaymentController --> PaymentServiceClass : usa
    PaymentController ..> PaymentRequest : recebe

    %% ===== NOTIFICATION SERVICE =====
    namespace NotificationService {
        class NotificationRequest {
            +String email
            +String message
            +String type
        }

        class NotificationController {
            +sendNotification(NotificationRequest) ResponseEntity
        }

        class NotificationConsumer {
            +handleUserEvent(String message) void
            +handleProductEvent(String message) void
            +handleOrderEvent(String message) void
            +handlePaymentEvent(String message) void
            +handleOrderConfirmed(String message) void
            +handleOrderCancelled(String message) void
        }
    }

    NotificationController ..> NotificationRequest : recebe

    %% ===== API GATEWAY =====
    namespace ApiGateway {
        class AuthenticationFilter {
            -String secret
            +apply(Config config) GatewayFilter
            -isPublicPath(String path, String method) Boolean
            -isAdminPath(String path) Boolean
            -isSuperAdminPath(String path) Boolean
        }

        class FallbackController {
            +authFallback() ResponseEntity
            +catalogFallback() ResponseEntity
            +cartFallback() ResponseEntity
            +orderFallback() ResponseEntity
            +inventoryFallback() ResponseEntity
            +usersFallback() ResponseEntity
            +paymentsFallback() ResponseEntity
            +notificationsFallback() ResponseEntity
        }
    }
```

### 2.2 Diagrama de Classes - Comunicacao entre Servicos

```mermaid
classDiagram
    direction LR

    class APIGateway {
        +port: 9000
        +AuthenticationFilter
        +routeToServices()
    }

    class AuthService {
        +port: 8081
        +register()
        +login()
        +syncInternal()
    }

    class UserService {
        +port: 8086
        +createUser()
        +updateUser()
        +syncInternal()
    }

    class CatalogService {
        +port: 8082
        +products CRUD
        +brands CRUD
        +categories CRUD
    }

    class CartService {
        +port: 8083
        +addToCart()
        +getCart()
        +clearCart()
    }

    class OrderService {
        +port: 8084
        +checkout()
        +createOrder()
        +updateStatus()
    }

    class InventoryService {
        +port: 8085
        +checkStock()
        +decreaseStock()
        +syncStock()
    }

    class PaymentService {
        +port: 8087
        +processPayment()
    }

    class NotificationService {
        +port: 8088
        +sendNotification()
    }

    class Kafka {
        <<message broker>>
        +user-events
        +product-events
        +order-placed
        +order-placed-events
        +payment-events
        +order-confirmed-events
        +order-cancelled-events
    }

    APIGateway --> AuthService : REST route
    APIGateway --> UserService : REST route
    APIGateway --> CatalogService : REST route
    APIGateway --> CartService : REST route
    APIGateway --> OrderService : REST route
    APIGateway --> InventoryService : REST route
    APIGateway --> PaymentService : REST route
    APIGateway --> NotificationService : REST route

    AuthService --> UserService : REST sync
    UserService --> AuthService : REST sync
    CatalogService --> InventoryService : REST sync
    OrderService --> CartService : Feign client
    OrderService --> InventoryService : Feign client
    OrderService --> CatalogService : Feign client

    AuthService --> Kafka : publica user-events
    UserService --> Kafka : publica user-events
    CatalogService --> Kafka : publica product-events
    OrderService --> Kafka : publica order-placed-events
    OrderService --> Kafka : publica order-confirmed/cancelled

    Kafka --> CartService : consome user-events
    Kafka --> InventoryService : consome product-events, order-placed-events
    Kafka --> NotificationService : consome todos os topicos
    Kafka --> OrderService : consome payment-events
```

---

## 3. Diagramas de Sequencia

### 3.1 Registo de Utilizador

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Auth as Auth Service
    participant AuthDB as Auth DB
    participant US as User Service
    participant UserDB as User DB

    Cliente->>GW: POST /auth/register (RegisterRequest)
    Note over GW: Path publico - sem autenticacao
    GW->>Auth: POST /auth/register

    Auth->>AuthDB: findByUsername(username)
    AuthDB-->>Auth: null (nao existe)
    Auth->>AuthDB: findByEmail(email)
    AuthDB-->>Auth: null (nao existe)

    Auth->>Auth: BCrypt.encode(password)
    Auth->>AuthDB: save(User: username, email, encodedPwd, role=CUSTOMER, active=true)
    AuthDB-->>Auth: User guardado

    Auth->>US: POST /users/internal/sync (UserSyncRequest)
    Note over Auth,US: REST call com Resilience4j (CircuitBreaker + Retry + Bulkhead)
    US->>UserDB: save(User: username, email, passwordHash, firstName, lastName, address, role, active)
    UserDB-->>US: User guardado
    US-->>Auth: 200 OK

    Auth-->>GW: 201 CREATED
    GW-->>Cliente: 201 CREATED
```

### 3.2 Login de Utilizador

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Auth as Auth Service
    participant AuthDB as Auth DB
    participant Kafka as Kafka
    participant Cart as Cart Service
    participant CartDB as Cart DB
    participant Notif as Notification Service

    Cliente->>GW: POST /auth/login (username, password)
    Note over GW: Path publico - sem autenticacao
    GW->>Auth: POST /auth/login

    Auth->>AuthDB: findByUsername(username)
    AuthDB-->>Auth: User encontrado

    Auth->>Auth: BCrypt.matches(password, user.password)
    Note over Auth: Password valida

    Auth->>Auth: Verificar user.active == true

    Auth->>Auth: TokenService.generateToken(username, role)
    Note over Auth: JWT: HMAC256, issuer=auth-api, exp=2h

    Auth->>Kafka: publish("user-events", username)

    par Consumidores Kafka
        Kafka->>Cart: consume("user-events")
        Cart->>CartDB: deleteAllByUsername(username)
        Note over Cart: Limpa carrinho no login
    and
        Kafka->>Notif: consume("user-events")
        Notif->>Notif: Log: notificacao de login
    end

    Auth-->>GW: 200 OK (LoginResponse: token)
    GW-->>Cliente: 200 OK {token: "eyJ..."}
```

### 3.3 Criacao de Utilizador (User Service)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant US as User Service
    participant UserDB as User DB
    participant Kafka as Kafka
    participant Auth as Auth Service
    participant AuthDB as Auth DB

    Admin->>GW: POST /users (UserRequest) + Bearer token
    GW->>GW: Validar JWT, extrair role
    Note over GW: Verifica role ADMIN/SUPERADMIN
    GW->>US: POST /users + headers (X-User-Name, X-User-Role)

    US->>US: BCrypt.encode(password)
    US->>UserDB: save(User: username, email, encodedPwd, firstName, lastName, address, role=CUSTOMER, active=true)
    UserDB-->>US: User guardado

    US->>Kafka: publish("user-events", "USER_CREATED")

    US->>Auth: POST /auth/internal/sync (AuthUserSyncRequest)
    Note over US,Auth: REST call com Resilience4j
    Auth->>AuthDB: save/update(User com credenciais)
    AuthDB-->>Auth: OK
    Auth-->>US: 200 OK

    US-->>GW: 201 CREATED (UserResponse)
    GW-->>Admin: 201 CREATED
```

### 3.4 Criacao de Produto (Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB
    participant Inv as Inventory Service
    participant InvDB as Inventory DB
    participant Kafka as Kafka
    participant Notif as Notification Service

    Admin->>GW: POST /products (ProductRequest) + Bearer token
    GW->>GW: Validar JWT, verificar role ADMIN/SUPERADMIN
    GW->>Cat: POST /products + headers

    Cat->>CatDB: findBrandById(brandId)
    CatDB-->>Cat: Brand encontrada
    Cat->>CatDB: findCategoryById(categoryId)
    CatDB-->>Cat: Category encontrada

    Cat->>Cat: Criar Product entity
    Note over Cat: Se quantity == null, definir 100

    Cat->>CatDB: save(Product)
    CatDB-->>Cat: Product guardado (com id)

    Cat->>Inv: POST /inventory/sync?productId={id}&quantity={qty}
    Note over Cat,Inv: REST call com Resilience4j
    Inv->>InvDB: save(Inventory: productId, quantity)
    InvDB-->>Inv: OK
    Inv-->>Cat: 200 OK

    Cat->>Kafka: publish("product-events", "productId:quantity")

    par Consumidores Kafka
        Kafka->>Inv: consume("product-events")
        Inv->>InvDB: createOrUpdate(Inventory: productId, quantity)
    and
        Kafka->>Notif: consume("product-events")
        Notif->>Notif: Log: newsletter novo produto
    end

    Cat-->>GW: 201 CREATED (ProductResponse)
    GW-->>Admin: 201 CREATED
```

### 3.5 Pesquisa de Produtos

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB

    Cliente->>GW: GET /products/search?name=X&brand=Y&minPrice=10&maxPrice=100
    Note over GW: Path publico - sem autenticacao
    GW->>Cat: GET /products/search?name=X&brand=Y&minPrice=10&maxPrice=100

    Cat->>CatDB: findAll()
    CatDB-->>Cat: Lista de todos os Products

    Cat->>Cat: Filtrar por nome (case-insensitive contains)
    Cat->>Cat: Filtrar por brand name ou brandId
    Cat->>Cat: Filtrar por category name ou categoryId
    Cat->>Cat: Filtrar por price range (min/max)

    Cat->>Cat: Converter para List<ProductResponse>

    Cat-->>GW: 200 OK (List<ProductResponse>)
    GW-->>Cliente: 200 OK
```

### 3.6 Adicionar Item ao Carrinho

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cart as Cart Service
    participant CartDB as Cart DB

    Cliente->>GW: POST /cart (CartItemRequest: productId, quantity) + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Cart: POST /cart + header X-User-Name

    Cart->>CartDB: findByUsernameAndProductId(username, productId)

    alt Item ja existe no carrinho
        CartDB-->>Cart: CartItem existente
        Cart->>Cart: item.quantity += request.quantity
        Cart->>CartDB: save(CartItem atualizado)
    else Item novo
        CartDB-->>Cart: null
        Cart->>Cart: Criar CartItem(username, productId, quantity)
        Cart->>CartDB: save(novo CartItem)
    end

    CartDB-->>Cart: CartItem guardado

    Cart-->>GW: 200 OK (CartItemResponse)
    GW-->>Cliente: 200 OK
```

### 3.7 Diminuir Quantidade no Carrinho

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cart as Cart Service
    participant CartDB as Cart DB

    Cliente->>GW: PATCH /cart/decreaseProductQuantity (productId, quantity) + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Cart: PATCH /cart/decreaseProductQuantity + header X-User-Name

    Cart->>CartDB: findByUsernameAndProductId(username, productId)
    CartDB-->>Cart: CartItem encontrado

    Cart->>Cart: newQty = item.quantity - request.quantity

    alt newQty <= 0
        Cart->>CartDB: delete(CartItem)
        Note over Cart: Item removido do carrinho
    else newQty > 0
        Cart->>Cart: item.quantity = newQty
        Cart->>CartDB: save(CartItem atualizado)
    end

    Cart->>CartDB: findAllByUsername(username)
    CartDB-->>Cart: Lista atualizada

    Cart-->>GW: 200 OK (List<CartItemResponse>)
    GW-->>Cliente: 200 OK
```

### 3.8 Checkout - Carrinho para Encomenda (Fluxo Principal)

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB
    participant ORS as OrderRemoteService
    participant Cart as Cart Service
    participant Inv as Inventory Service
    participant Cat as Catalog Service
    participant Kafka as Kafka
    participant Notif as Notification Service

    Cliente->>GW: POST /order/checkout + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Ord: POST /order/checkout + header X-User-Name

    %% 1. Obter items do carrinho
    Ord->>ORS: getCartItems(username)
    ORS->>Cart: GET /cart (Feign: CartClient)
    Cart-->>ORS: List<CartItemDTO>
    ORS-->>Ord: cartItems

    Note over Ord: Verificar carrinho nao vazio

    %% 2. Verificar stock para cada item
    loop Para cada item do carrinho
        Ord->>ORS: checkStock(productId, quantity)
        ORS->>Inv: GET /inventory/check?productId=X&quantity=Y (Feign)
        Inv-->>ORS: true (stock disponivel)
        ORS-->>Ord: true
    end

    %% 3. Criar Order
    Ord->>Ord: Criar Order (status=HANDLING, orderDate=now)

    %% 4. Obter precos e criar OrderItems
    loop Para cada item do carrinho
        Ord->>ORS: getProductPrice(productId)
        ORS->>Cat: GET /products/{id}/price (Feign: CatalogClient)
        Cat-->>ORS: BigDecimal price
        ORS-->>Ord: price

        Ord->>Ord: Criar OrderItem(productId, quantity, price)
    end

    Ord->>Ord: Calcular totalAmount = sum(item.price * item.quantity)

    %% 5. Diminuir stock
    loop Para cada item do carrinho
        Ord->>ORS: decreaseStock(productId, quantity)
        ORS->>Inv: POST /inventory/decrease?productId=X&quantity=Y (Feign)
        Inv-->>ORS: OK
        ORS-->>Ord: OK
    end

    %% 6. Guardar Order
    Ord->>OrdDB: save(Order com items)
    OrdDB-->>Ord: Order guardada (com id)

    %% 7. Limpar carrinho
    Ord->>ORS: clearCart(username)
    ORS->>Cart: DELETE /cart (Feign: CartClient)
    Cart-->>ORS: OK

    %% 8. Publicar eventos Kafka
    Ord->>Kafka: publish("order-placed", username)
    Ord->>Kafka: publish("order-placed-events", "productId:quantity")

    par Consumidores Kafka
        Kafka->>Inv: consume("order-placed-events")
        Inv->>Inv: decreaseStock (redundante com chamada sincrona)
    and
        Kafka->>Notif: consume("order-placed-events")
        Notif->>Notif: Log: confirmacao de encomenda
    end

    Ord-->>GW: 201 CREATED (OrderResponse)
    GW-->>Cliente: 201 CREATED {id, status=HANDLING, totalAmount, items}
```

### 3.9 Criar Encomenda Direta

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB
    participant ORS as OrderRemoteService
    participant Inv as Inventory Service
    participant Cat as Catalog Service
    participant Kafka as Kafka

    Cliente->>GW: POST /order (CreateOrderRequest: username, productId, quantity) + Bearer token
    GW->>GW: Validar JWT
    GW->>Ord: POST /order + headers

    Ord->>Ord: Determinar username (header ou body)

    Ord->>ORS: checkStock(productId, quantity)
    ORS->>Inv: GET /inventory/check (Feign)
    Inv-->>ORS: true
    ORS-->>Ord: true

    Ord->>ORS: getProductPrice(productId)
    ORS->>Cat: GET /products/{id}/price (Feign)
    Cat-->>ORS: price
    ORS-->>Ord: price

    Ord->>Ord: Criar Order(status=HANDLING) + OrderItem(productId, qty, price)
    Ord->>Ord: totalAmount = price * quantity

    Ord->>ORS: decreaseStock(productId, quantity)
    ORS->>Inv: POST /inventory/decrease (Feign)
    Inv-->>ORS: OK

    Ord->>OrdDB: save(Order)
    OrdDB-->>Ord: Order guardada

    Ord->>Kafka: publish("order-placed", username)
    Ord->>Kafka: publish("order-placed-events", "productId:quantity")

    Ord-->>GW: 201 CREATED (OrderResponse)
    GW-->>Cliente: 201 CREATED
```

### 3.10 Consultar Encomenda por ID

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB

    Cliente->>GW: GET /order/{id} + Bearer token
    GW->>GW: Validar JWT, extrair username e role
    GW->>Ord: GET /order/{id} + headers X-User-Name, X-User-Role

    Ord->>OrdDB: findById(id)
    OrdDB-->>Ord: Order encontrada

    alt Cliente e dono da encomenda OU e Admin
        Ord->>Ord: Converter para OrderResponse
        Ord-->>GW: 200 OK (OrderResponse)
        GW-->>Cliente: 200 OK
    else Cliente nao e dono e nao e Admin
        Ord-->>GW: 403 Forbidden
        GW-->>Cliente: 403 Forbidden
    end
```

### 3.11 Listar Encomendas do Cliente

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB

    Cliente->>GW: GET /order/list + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Ord: GET /order/list + header X-User-Name

    Ord->>OrdDB: findByUsernameOrderByOrderDateDesc(username)
    OrdDB-->>Ord: List<Order>

    Ord->>Ord: Converter para List<OrderResponse>

    Ord-->>GW: 200 OK (List<OrderResponse>)
    GW-->>Cliente: 200 OK
```

### 3.12 Listar Todas as Encomendas (Back Office - Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB

    Admin->>GW: GET /order/backOffice/list?username=X + Bearer token
    GW->>GW: Validar JWT, verificar role ADMIN/SUPERADMIN
    GW->>Ord: GET /order/backOffice/list + headers

    alt Filtro username fornecido
        Ord->>OrdDB: findByUsername(username)
    else Sem filtro
        Ord->>OrdDB: findAll()
    end

    OrdDB-->>Ord: List<Order>
    Ord->>Ord: Converter para List<OrderResponse>

    Ord-->>GW: 200 OK (List<OrderResponse>)
    GW-->>Admin: 200 OK
```

### 3.13 Atualizar Estado da Encomenda (Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Ord as Order Service
    participant OrdDB as Order DB

    Admin->>GW: PATCH /order/{id}/status?status=SHIPPED + Bearer token
    GW->>GW: Validar JWT, verificar role ADMIN/SUPERADMIN
    GW->>Ord: PATCH /order/{id}/status + headers

    Ord->>OrdDB: findById(id)
    OrdDB-->>Ord: Order encontrada

    Ord->>Ord: Validar novo status (SHIPPED/DELIVERED/ONHOLD/CANCELED)
    Ord->>Ord: order.setStatus(newStatus)
    Ord->>OrdDB: save(Order)
    OrdDB-->>Ord: Order atualizada

    Ord-->>GW: 200 OK (Order atualizada)
    GW-->>Admin: 200 OK
```

### 3.14 Processar Pagamento

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Pay as Payment Service
    participant Kafka as Kafka
    participant Ord as Order Service
    participant Notif as Notification Service

    Cliente->>GW: POST /payments/process (PaymentRequest) + Bearer token
    GW->>GW: Validar JWT
    GW->>Pay: POST /payments/process

    Pay->>Pay: Validar request != null
    Pay->>Pay: Validar amount > 0
    Pay->>Pay: Validar amount <= 1000

    alt Validacao OK
        Pay->>Pay: Gerar transactionId = UUID.randomUUID()
        Pay->>Kafka: publish("payment-events", "PAYMENT_SUCCESSFUL")

        par Consumidores Kafka
            Kafka->>Ord: consume("payment-events")
            Note over Ord: OrderPaymentListener
            Ord->>Kafka: publish("order-confirmed-events", "ORDER_CONFIRMED:{paymentId}")
            Kafka->>Notif: consume("order-confirmed-events")
            Notif->>Notif: Log: encomenda confirmada
        and
            Kafka->>Notif: consume("payment-events")
            Notif->>Notif: Log: pagamento bem-sucedido
        end

        Pay-->>GW: 200 OK "SUCCESS: Transaction-{UUID}"
    else Validacao falhou
        Pay->>Kafka: publish("payment-events", "PAYMENT_FAILED")

        par Consumidores Kafka
            Kafka->>Ord: consume("payment-events")
            Ord->>Kafka: publish("order-cancelled-events", "ORDER_CANCELLED:{paymentId}")
            Kafka->>Notif: consume("order-cancelled-events")
            Notif->>Notif: Log: encomenda cancelada
        and
            Kafka->>Notif: consume("payment-events")
            Notif->>Notif: Log: alerta pagamento falhado
        end

        Pay-->>GW: 200 OK "FAILED: {motivo}"
    end

    GW-->>Cliente: 200 OK
```

### 3.15 Gestao de Marcas (CRUD)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB

    Note over Admin,CatDB: === Criar Marca ===
    Admin->>GW: POST /brands (name, active) + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: POST /brands + headers
    Cat->>CatDB: save(Brand: name, active=true)
    CatDB-->>Cat: Brand guardada
    Cat-->>GW: 201 CREATED
    GW-->>Admin: 201 CREATED

    Note over Admin,CatDB: === Listar Marcas ===
    Admin->>GW: GET /brands
    Note over GW: Path publico
    GW->>Cat: GET /brands
    Cat->>CatDB: findAll()
    CatDB-->>Cat: List<Brand>
    Cat-->>GW: 200 OK (List<BrandResponse>)
    GW-->>Admin: 200 OK

    Note over Admin,CatDB: === Atualizar Marca ===
    Admin->>GW: PUT /brands/{id} (name, active) + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: PUT /brands/{id}
    Cat->>CatDB: findById(id)
    CatDB-->>Cat: Brand encontrada
    Cat->>Cat: Atualizar name e active
    Cat->>CatDB: save(Brand atualizada)
    Cat-->>GW: 200 OK
    GW-->>Admin: 200 OK

    Note over Admin,CatDB: === Desativar Marca ===
    Admin->>GW: PATCH /brands/{id}/deactivate + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: PATCH /brands/{id}/deactivate
    Cat->>CatDB: findById(id)
    Cat->>Cat: brand.active = false
    Cat->>CatDB: save(Brand)
    Cat-->>GW: 200 OK
    GW-->>Admin: 200 OK
```

### 3.16 Gestao de Categorias (CRUD)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB

    Note over Admin,CatDB: === Criar Categoria ===
    Admin->>GW: POST /categories (name, parentCategoryId, active) + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: POST /categories + headers

    alt parentCategoryId fornecido
        Cat->>CatDB: findById(parentCategoryId)
        CatDB-->>Cat: Categoria pai encontrada
    end

    Cat->>CatDB: save(Category: name, parentCategory, active)
    CatDB-->>Cat: Category guardada
    Cat-->>GW: 201 CREATED
    GW-->>Admin: 201 CREATED

    Note over Admin,CatDB: === Atualizar Categoria ===
    Admin->>GW: PUT /categories/{id} (CategoryRequest) + Bearer token
    GW->>GW: Validar JWT
    GW->>Cat: PUT /categories/{id}
    Cat->>CatDB: findById(id)
    CatDB-->>Cat: Category encontrada
    Cat->>Cat: Atualizar name, parentCategory, active
    Cat->>CatDB: save(Category atualizada)
    Cat-->>GW: 200 OK
    GW-->>Admin: 200 OK
```

### 3.17 Review de Produto

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB

    Note over Cliente,CatDB: === Consultar Reviews ===
    Cliente->>GW: GET /products/{id}/reviews
    Note over GW: Path publico
    GW->>Cat: GET /products/{id}/reviews
    Cat->>CatDB: findById(productId)
    CatDB-->>Cat: Product encontrado
    Cat->>CatDB: findReviewsByProduct(product)
    CatDB-->>Cat: List<Review>
    Cat->>Cat: Converter para List<ReviewResponse>
    Cat-->>GW: 200 OK (List<ReviewResponse>)
    GW-->>Cliente: 200 OK

    Note over Cliente,CatDB: === Criar Review ===
    Cliente->>GW: POST /products/{id}/reviews (eval, grade) + Bearer token
    GW->>GW: Validar JWT
    GW->>Cat: POST /products/{id}/reviews
    Cat->>CatDB: findById(productId)
    CatDB-->>Cat: Product encontrado
    Cat->>Cat: Criar Review(product, eval, grade)
    Cat->>CatDB: save(Review)
    CatDB-->>Cat: Review guardada
    Cat-->>GW: 201 CREATED (ReviewResponse)
    GW-->>Cliente: 201 CREATED
```

### 3.18 Atualizar Produto (Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB
    participant Inv as Inventory Service
    participant Kafka as Kafka

    Admin->>GW: PUT /products/{id} (ProductRequest) + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: PUT /products/{id} + headers

    Cat->>CatDB: findById(id)
    CatDB-->>Cat: Product encontrado

    Cat->>Cat: Atualizar campos (name, price, description, etc.)

    alt brandId fornecido
        Cat->>CatDB: findBrandById(brandId)
        Cat->>Cat: product.setBrandEntity(brand)
    end

    alt categoryId fornecido
        Cat->>CatDB: findCategoryById(categoryId)
        Cat->>Cat: product.setCategoryEntity(category)
    end

    Cat->>CatDB: save(Product atualizado)
    CatDB-->>Cat: Product guardado

    Cat->>Inv: POST /inventory/sync?productId={id}&quantity={qty}
    Inv-->>Cat: 200 OK

    Cat->>Kafka: publish("product-events", "productId:quantity")

    Cat-->>GW: 200 OK (ProductResponse)
    GW-->>Admin: 200 OK
```

### 3.19 Eliminar Produto (Admin)

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Cat as Catalog Service
    participant CatDB as Catalog DB

    Admin->>GW: DELETE /products/{id} + Bearer token
    GW->>GW: Validar JWT, verificar ADMIN/SUPERADMIN
    GW->>Cat: DELETE /products/{id} + headers

    Cat->>CatDB: findById(id)
    CatDB-->>Cat: Product encontrado (com reviews)

    Cat->>CatDB: deleteAllReviews(product.reviews)
    Note over Cat: CASCADE ALL + orphanRemoval
    Cat->>CatDB: delete(Product)
    CatDB-->>Cat: OK

    Cat-->>GW: 200 OK
    GW-->>Admin: 200 OK
```

### 3.20 Remover Item do Carrinho

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cart as Cart Service
    participant CartDB as Cart DB

    Cliente->>GW: PATCH /cart/removeProduct (productId) + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Cart: PATCH /cart/removeProduct + header X-User-Name

    Cart->>CartDB: findByUsernameAndProductId(username, productId)

    alt Item encontrado
        CartDB-->>Cart: CartItem
        Cart->>CartDB: delete(CartItem)
        Cart->>CartDB: findAllByUsername(username)
        CartDB-->>Cart: Lista atualizada
        Cart-->>GW: 200 OK (List<CartItemResponse>)
    else Item nao encontrado
        CartDB-->>Cart: null
        Cart-->>GW: 404 Not Found
    end

    GW-->>Cliente: Resposta
```

### 3.21 Limpar Carrinho

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Cart as Cart Service
    participant CartDB as Cart DB

    Cliente->>GW: DELETE /cart + Bearer token
    GW->>GW: Validar JWT, extrair username
    GW->>Cart: DELETE /cart + header X-User-Name

    Cart->>CartDB: deleteAllByUsername(username)
    CartDB-->>Cart: OK

    Cart-->>GW: 200 OK
    GW-->>Cliente: 200 OK
```

### 3.22 Verificar Stock (Inventario)

```mermaid
sequenceDiagram
    participant Caller as Servico Chamador
    participant Inv as Inventory Service
    participant InvDB as Inventory DB

    Caller->>Inv: GET /inventory/check?productId=X&quantity=Y

    Inv->>InvDB: findByProductId(productId)

    alt Produto encontrado no inventario
        InvDB-->>Inv: Inventory(productId, currentQty)
        Inv->>Inv: currentQty >= requestedQty ?

        alt Stock suficiente
            Inv-->>Caller: true
        else Stock insuficiente
            Inv-->>Caller: false
        end
    else Produto nao encontrado
        InvDB-->>Inv: null
        Inv-->>Caller: false
    end
```

### 3.23 Sincronizar Stock (via Kafka)

```mermaid
sequenceDiagram
    participant Cat as Catalog Service
    participant Kafka as Kafka
    participant InvConsumer as Inventory Consumer
    participant InvDB as Inventory DB

    Note over Cat,InvDB: === Evento: Produto Criado ===
    Cat->>Kafka: publish("product-events", "productId:quantity")
    Kafka->>InvConsumer: consume("product-events", groupId=inventory-group)
    InvConsumer->>InvConsumer: Parse "productId:quantity"
    InvConsumer->>InvDB: findByProductId(productId)

    alt Registo existe
        InvDB-->>InvConsumer: Inventory existente
        InvConsumer->>InvConsumer: inventory.quantity = quantity
        InvConsumer->>InvDB: save(Inventory atualizado)
    else Registo nao existe
        InvDB-->>InvConsumer: null
        InvConsumer->>InvDB: save(new Inventory(productId, quantity))
    end

    Note over Cat,InvDB: === Evento: Encomenda Criada ===
    participant Ord as Order Service
    Ord->>Kafka: publish("order-placed-events", "productId:quantity")
    Kafka->>InvConsumer: consume("order-placed-events", groupId=inventory-group)
    InvConsumer->>InvConsumer: Parse "productId:quantity"
    InvConsumer->>InvDB: findByProductId(productId)
    InvDB-->>InvConsumer: Inventory existente
    InvConsumer->>InvConsumer: inventory.quantity -= quantity
    InvConsumer->>InvDB: save(Inventory atualizado)
```

### 3.24 Atualizar Perfil de Utilizador

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant US as User Service
    participant UserDB as User DB
    participant Auth as Auth Service
    participant AuthDB as Auth DB

    Cliente->>GW: PATCH /users/{id} (UserRequest) + Bearer token
    GW->>GW: Validar JWT, extrair username e role
    GW->>US: PATCH /users/{id} + headers X-User-Name, X-User-Role

    US->>UserDB: findById(id)
    UserDB-->>US: User encontrado

    US->>US: Verificar: requisitante e o proprio OU e Admin

    alt Requisitante nao e Admin
        US->>US: Ignorar campos role e active do pedido
        US->>US: Atualizar apenas: firstName, lastName, email, address, password
    else Requisitante e Admin
        US->>US: Atualizar todos os campos incluindo role e active
    end

    alt Password alterada
        US->>US: BCrypt.encode(newPassword)
    end

    US->>UserDB: save(User atualizado)
    UserDB-->>US: OK

    US->>Auth: POST /auth/internal/sync (AuthUserSyncRequest)
    Auth->>AuthDB: save/update(User com novas credenciais)
    AuthDB-->>Auth: OK
    Auth-->>US: 200 OK

    US-->>GW: 200 OK (UserResponse)
    GW-->>Cliente: 200 OK
```

### 3.25 API Gateway - Autenticacao e Routing

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as API Gateway
    participant Filter as AuthenticationFilter
    participant Service as Microservico Destino
    participant FB as FallbackController

    Cliente->>GW: HTTP Request + Authorization: Bearer {token}

    GW->>Filter: Aplicar filtro global

    Filter->>Filter: isPublicPath(path, method)?

    alt Path publico
        Filter->>GW: Continuar sem validacao
    else Path protegido
        Filter->>Filter: Extrair Bearer token do header

        alt Token ausente
            Filter-->>Cliente: 401 Unauthorized "Missing Authorization header"
        else Token presente
            Filter->>Filter: JWT.require(HMAC256("my-secret-key"))\n.withIssuer("auth-api").verify(token)

            alt Token invalido
                Filter-->>Cliente: 401 Unauthorized "Invalid token"
            else Token valido
                Filter->>Filter: username = token.getSubject()
                Filter->>Filter: role = token.getClaim("role")

                alt Path requer SUPERADMIN
                    alt Role != SUPERADMIN
                        Filter-->>Cliente: 403 Forbidden
                    end
                else Path requer ADMIN
                    alt Role != ADMIN && Role != SUPERADMIN
                        Filter-->>Cliente: 403 Forbidden
                    end
                end

                Filter->>GW: Adicionar headers:\nX-User-Name: {username}\nX-User-Role: {role}
            end
        end
    end

    GW->>Service: Forward request + headers

    alt Servico disponivel
        Service-->>GW: Response
        GW-->>Cliente: Response
    else Servico indisponivel (Circuit Breaker)
        GW->>FB: Fallback route
        FB-->>GW: 503 Service Unavailable "{service} is temporarily unavailable"
        GW-->>Cliente: 503 Service Unavailable
    end
```

### 3.26 Fluxo Completo E2E - Compra com Pagamento

```mermaid
sequenceDiagram
    actor C as Cliente
    participant GW as API Gateway
    participant Auth as Auth Service
    participant Cat as Catalog Service
    participant Cart as Cart Service
    participant Ord as Order Service
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Kafka as Kafka
    participant Notif as Notification Service

    Note over C,Notif: 1. REGISTO
    C->>GW: POST /auth/register
    GW->>Auth: Criar conta
    Auth-->>C: 201 CREATED

    Note over C,Notif: 2. LOGIN
    C->>GW: POST /auth/login
    GW->>Auth: Autenticar
    Auth->>Kafka: user-events
    Auth-->>C: 200 OK {token}

    Note over C,Notif: 3. NAVEGAR CATALOGO
    C->>GW: GET /products
    GW->>Cat: Listar produtos
    Cat-->>C: 200 OK [produtos]

    Note over C,Notif: 4. ADICIONAR AO CARRINHO
    C->>GW: POST /cart {productId, qty}
    GW->>Cart: Adicionar item
    Cart-->>C: 200 OK

    C->>GW: POST /cart {productId2, qty2}
    GW->>Cart: Adicionar segundo item
    Cart-->>C: 200 OK

    Note over C,Notif: 5. CHECKOUT
    C->>GW: POST /order/checkout
    GW->>Ord: Criar encomenda

    Ord->>Cart: GET /cart (Feign)
    Cart-->>Ord: [items]

    loop Cada item
        Ord->>Inv: checkStock (Feign)
        Inv-->>Ord: true
        Ord->>Cat: getPrice (Feign)
        Cat-->>Ord: price
        Ord->>Inv: decreaseStock (Feign)
        Inv-->>Ord: OK
    end

    Ord->>Cart: clearCart (Feign)
    Ord->>Kafka: order-placed-events
    Kafka->>Notif: Confirmacao encomenda

    Ord-->>C: 201 {orderId, status=HANDLING}

    Note over C,Notif: 6. PAGAMENTO
    C->>GW: POST /payments/process {amount, orderId}
    GW->>Pay: Processar
    Pay->>Kafka: payment-events (SUCCESS)

    Kafka->>Ord: OrderPaymentListener
    Ord->>Kafka: order-confirmed-events
    Kafka->>Notif: Encomenda confirmada
    Kafka->>Notif: Pagamento confirmado

    Pay-->>C: SUCCESS: Transaction-{UUID}

    Note over C,Notif: 7. CONSULTAR ENCOMENDAS
    C->>GW: GET /order/list
    GW->>Ord: Listar
    Ord-->>C: 200 OK [encomendas]

    Note over C,Notif: 8. ADMIN ATUALIZA ESTADO
    actor A as Admin
    A->>GW: PATCH /order/{id}/status?status=SHIPPED
    GW->>Ord: Atualizar estado
    Ord-->>A: 200 OK {status=SHIPPED}
```

### 3.27 Enviar Notificacao Manual

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Notif as Notification Service

    Admin->>GW: POST /notifications/send (email, message, type) + Bearer token
    GW->>GW: Validar JWT
    GW->>Notif: POST /notifications/send

    Notif->>Notif: Log: "Notification sent to {email}"

    Notif-->>GW: 200 OK "Notification sent successfully to {email}"
    GW-->>Admin: 200 OK
```

### 3.28 Fluxo de Notificacoes via Kafka

```mermaid
sequenceDiagram
    participant Auth as Auth Service
    participant US as User Service
    participant Cat as Catalog Service
    participant Ord as Order Service
    participant Pay as Payment Service
    participant Kafka as Kafka
    participant Notif as Notification Service

    Note over Auth,Notif: Evento: User Login
    Auth->>Kafka: publish("user-events", username)
    Kafka->>Notif: consume("user-events")
    Notif->>Notif: Log: "User login notification: {username}"

    Note over Auth,Notif: Evento: User Created
    US->>Kafka: publish("user-events", "USER_CREATED")
    Kafka->>Notif: consume("user-events")
    Notif->>Notif: Log: "User created notification"

    Note over Auth,Notif: Evento: Produto Criado
    Cat->>Kafka: publish("product-events", "productId:qty")
    Kafka->>Notif: consume("product-events")
    Notif->>Notif: Log: "New product newsletter: {productId}"

    Note over Auth,Notif: Evento: Encomenda Criada
    Ord->>Kafka: publish("order-placed-events", "productId:qty")
    Kafka->>Notif: consume("order-placed-events")
    Notif->>Notif: Log: "Order confirmation: {details}"

    Note over Auth,Notif: Evento: Pagamento Sucesso
    Pay->>Kafka: publish("payment-events", "PAYMENT_SUCCESSFUL")
    Kafka->>Notif: consume("payment-events")
    Notif->>Notif: Log: "Payment success notification"

    Note over Auth,Notif: Evento: Pagamento Falhado
    Pay->>Kafka: publish("payment-events", "PAYMENT_FAILED")
    Kafka->>Notif: consume("payment-events")
    Notif->>Notif: Log: "ALERT: Payment failed!"

    Note over Auth,Notif: Evento: Encomenda Confirmada
    Ord->>Kafka: publish("order-confirmed-events", "ORDER_CONFIRMED:{id}")
    Kafka->>Notif: consume("order-confirmed-events")
    Notif->>Notif: Log: "Order confirmed notification"

    Note over Auth,Notif: Evento: Encomenda Cancelada
    Ord->>Kafka: publish("order-cancelled-events", "ORDER_CANCELLED:{id}")
    Kafka->>Notif: consume("order-cancelled-events")
    Notif->>Notif: Log: "WARNING: Order cancelled"
```
