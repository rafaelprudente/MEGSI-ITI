# Diagramas de Atividades - XCommerce Microservices

## Indice
1. [Autenticacao](#1-autenticacao)
2. [Gestao de Utilizadores](#2-gestao-de-utilizadores)
3. [Catalogo de Produtos](#3-catalogo-de-produtos)
4. [Gestao de Marcas e Categorias](#4-gestao-de-marcas-e-categorias)
5. [Carrinho de Compras](#5-carrinho-de-compras)
6. [Encomendas](#6-encomendas)
7. [Inventario](#7-inventario)
8. [Pagamentos](#8-pagamentos)
9. [Notificacoes](#9-notificacoes)
10. [API Gateway](#10-api-gateway)

---

## 1. Autenticacao

### 1.1 Registo de Utilizador

```mermaid
flowchart TD
    A([Inicio]) --> B[Utilizador submete dados de registo\nusername, email, password, firstName, lastName, address]
    B --> C{Username ja existe?}
    C -->|Sim| D[Retorna erro: Username ja existe]
    D --> Z([Fim])
    C -->|Nao| E{Email ja existe?}
    E -->|Sim| F[Retorna erro: Email ja existe]
    F --> Z
    E -->|Nao| G[Codificar password com BCrypt]
    G --> H[Criar entidade User com role CUSTOMER\ne active = true]
    H --> I[Guardar User na base de dados Auth Service]
    I --> J[Sincronizar utilizador com User Service\nvia UserSyncService]
    J --> K[Retorna 201 CREATED]
    K --> Z
```

### 1.2 Login de Utilizador

```mermaid
flowchart TD
    A([Inicio]) --> B[Utilizador submete credenciais\nusername/email + password]
    B --> C[Procurar utilizador por username ou email]
    C --> D{Utilizador encontrado?}
    D -->|Nao| E[Retorna erro: Credenciais invalidas]
    E --> Z([Fim])
    D -->|Sim| F{Password valida?\nBCrypt match}
    F -->|Nao| E
    F -->|Sim| G{Utilizador ativo?}
    G -->|Nao| H[Retorna erro: Conta desativada]
    H --> Z
    G -->|Sim| I[Gerar token JWT\nAlgoritmo: HMAC256\nExpiracao: 2 horas\nClaims: username + role]
    I --> J[Publicar evento no Kafka\nTopico: user-events]
    J --> K[Retorna LoginResponse com token JWT]
    K --> Z
```

---

## 2. Gestao de Utilizadores

### 2.1 Criar Utilizador Customer

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido POST /users\ncom UserRequest]
    B --> C[Criar entidade User com role CUSTOMER]
    C --> D[Codificar password com BCrypt]
    D --> E[Guardar User na base de dados]
    E --> F[Sincronizar com Auth Service\nPOST /auth/internal/sync]
    F --> G[Publicar evento Kafka\nTopico: user-created]
    G --> H[Retorna 201 CREATED com UserResponse]
    H --> Z([Fim])
```

### 2.2 Criar Utilizador Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido POST /users/admin\ncom header X-User-Role]
    B --> C{Role do requisitante\ne ADMIN ou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Criar entidade User com role ADMIN]
    E --> F[Codificar password com BCrypt]
    F --> G[Guardar User na base de dados]
    G --> H[Sincronizar com Auth Service]
    H --> I[Publicar evento Kafka\nTopico: user-created]
    I --> J[Retorna 201 CREATED com UserResponse]
    J --> Z
```

### 2.3 Criar Utilizador Super Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido POST /users/super-admin\ncom header X-User-Role]
    B --> C{Role do requisitante\ne SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Criar entidade User com role SUPERADMIN]
    E --> F[Codificar password com BCrypt]
    F --> G[Guardar User na base de dados]
    G --> H[Sincronizar com Auth Service]
    H --> I[Publicar evento Kafka\nTopico: user-created]
    I --> J[Retorna 201 CREATED com UserResponse]
    J --> Z
```

### 2.4 Listar Utilizadores

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido GET /users\ncom header X-User-Role]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Consultar todos os utilizadores\nna base de dados]
    E --> F[Converter para lista de UserResponse]
    F --> G[Retorna 200 OK com lista]
    G --> Z
```

### 2.5 Consultar Utilizador por ID

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido GET /users/id\ncom headers X-User-Name e X-User-Role]
    B --> C[Procurar utilizador por ID]
    C --> D{Utilizador encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F{Requisitante e o proprio\nou e Admin?}
    F -->|Nao| G[Retorna 403 Forbidden]
    G --> Z
    F -->|Sim| H[Retorna 200 OK com UserResponse]
    H --> Z
```

### 2.6 Atualizar Perfil de Utilizador

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber pedido PATCH /users/id\ncom UserRequest parcial]
    B --> C{Requisitante e o proprio\nou e Admin?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E{Requisitante e Admin?}
    E -->|Nao| F[Ignorar campos role e active\ndo pedido]
    F --> G[Atualizar campos permitidos\nnome, email, password, endereco]
    E -->|Sim| G2[Atualizar todos os campos\nincluindo role e active]
    G --> H[Guardar alteracoes na BD]
    G2 --> H
    H --> I[Sincronizar com Auth Service]
    I --> J[Retorna 200 OK com UserResponse atualizado]
    J --> Z
```

### 2.7 Sincronizacao Auth Service <-> User Service

```mermaid
flowchart TD
    A([Inicio]) --> B{Origem do evento?}
    B -->|Registo no Auth Service| C[Auth Service cria utilizador]
    C --> D[Auth Service chama\nPOST /users/internal/sync]
    D --> E[User Service cria/atualiza\nutilizador local]
    E --> Z([Fim])
    B -->|Criacao no User Service| F[User Service cria utilizador]
    F --> G[User Service chama\nPOST /auth/internal/sync]
    G --> H[Auth Service cria/atualiza\ncredenciais locais]
    H --> Z
    B -->|Atualizacao no User Service| I[User Service atualiza utilizador]
    I --> J[User Service chama\nPOST /auth/internal/sync]
    J --> K[Auth Service atualiza\ncredenciais locais]
    K --> Z
```

---

## 3. Catalogo de Produtos

### 3.1 Listar e Pesquisar Produtos

```mermaid
flowchart TD
    A([Inicio]) --> B{Tipo de consulta?}
    B -->|GET /products| C[Consultar todos os produtos\nna base de dados]
    C --> D[Converter para lista ProductResponse]
    D --> Z2[Retorna 200 OK com lista]
    Z2 --> Z([Fim])
    B -->|GET /products/search| E[Receber parametros de pesquisa\nname, category, brand, minPrice, maxPrice]
    E --> F[Consultar todos os produtos]
    F --> G{Filtro por nome?}
    G -->|Sim| H[Filtrar por nome\ncase-insensitive contains]
    G -->|Nao| I{Filtro por categoria?}
    H --> I
    I -->|Sim| J[Filtrar por categoryId\nou categoryName]
    I -->|Nao| K{Filtro por marca?}
    J --> K
    K -->|Sim| L[Filtrar por brandId\nou brandName]
    K -->|Nao| M{Filtro por preco?}
    L --> M
    M -->|Sim| N[Filtrar por minPrice\ne/ou maxPrice]
    M -->|Nao| O[Converter resultados\npara ProductResponse]
    N --> O
    O --> Z2
```

### 3.2 Consultar Produto por ID

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /products/id]
    B --> C[Procurar produto por ID]
    C --> D{Produto encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F[Converter para ProductResponse\ncom detalhes completos]
    F --> G[Retorna 200 OK]
    G --> Z
```

### 3.3 Criar Produto - Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /products\ncom header X-User-Role]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Criar entidade Product\ncom dados do ProductRequest]
    E --> F{BrandId fornecido?}
    F -->|Sim| G[Associar Brand existente]
    F -->|Nao| G2[Criar nova Brand]
    G --> H{CategoryId fornecido?}
    G2 --> H
    H -->|Sim| I[Associar Category existente]
    H -->|Nao| I2[Criar nova Category]
    I --> J{Quantidade fornecida?}
    I2 --> J
    J -->|Nao| K[Definir quantidade = 100\nvalor por defeito]
    J -->|Sim| L[Usar quantidade fornecida]
    K --> M[Guardar produto na BD]
    L --> M
    M --> N[Sincronizar com Inventory Service\nPOST /inventory/sync]
    N --> O[Publicar evento Kafka\nTopico: product-events\nMensagem: productId:quantity]
    O --> P[Retorna 201 CREATED\ncom ProductResponse]
    P --> Z
```

### 3.4 Atualizar Produto - Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber PUT /products/id\ncom header X-User-Role]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Procurar produto por ID]
    E --> F{Produto encontrado?}
    F -->|Nao| G[Retorna 404 Not Found]
    G --> Z
    F -->|Sim| H[Atualizar campos do produto\nnome, preco, descricao, imagem, etc.]
    H --> I[Atualizar Brand e Category\nse fornecidos]
    I --> J[Guardar alteracoes na BD]
    J --> K[Sincronizar com Inventory Service]
    K --> L[Publicar evento Kafka\nTopico: product-events]
    L --> M[Retorna 200 OK\ncom ProductResponse atualizado]
    M --> Z
```

### 3.5 Eliminar Produto - Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber DELETE /products/id\ncom header X-User-Role]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Procurar produto por ID]
    E --> F{Produto encontrado?}
    F -->|Nao| G[Retorna 404 Not Found]
    G --> Z
    F -->|Sim| H[Eliminar todas as reviews\nassociadas ao produto]
    H --> I[Eliminar produto da BD]
    I --> J[Retorna 200 OK]
    J --> Z
```

### 3.6 Criar Review de Produto

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /products/id/reviews\ncom Review: rating, comment, username]
    B --> C[Procurar produto por ID]
    C --> D{Produto encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F[Criar entidade Review\nassociada ao produto]
    F --> G[Guardar review na BD]
    G --> H[Retorna 201 CREATED\ncom ReviewResponse]
    H --> Z
```

### 3.7 Consultar Reviews de Produto

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /products/id/reviews]
    B --> C[Procurar produto por ID]
    C --> D{Produto encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F[Consultar todas as reviews\ndo produto]
    F --> G[Converter para lista ReviewResponse]
    G --> H[Retorna 200 OK com lista]
    H --> Z
```

---

## 4. Gestao de Marcas e Categorias

### 4.1 CRUD de Marcas

```mermaid
flowchart TD
    A([Inicio]) --> B{Operacao?}
    B -->|GET /brands| C[Consultar todas as marcas]
    C --> D[Retorna 200 OK com lista BrandResponse]
    D --> Z([Fim])

    B -->|POST /brands| E{Role e ADMIN/SUPERADMIN?}
    E -->|Nao| F[Retorna 403 Forbidden]
    F --> Z
    E -->|Sim| G[Criar Brand com nome e active=true]
    G --> H[Guardar na BD]
    H --> I[Retorna 201 CREATED]
    I --> Z

    B -->|PUT /brands/id| J{Role e ADMIN/SUPERADMIN?}
    J -->|Nao| F
    J -->|Sim| K[Procurar Brand por ID]
    K --> L{Encontrada?}
    L -->|Nao| M[Retorna 404]
    M --> Z
    L -->|Sim| N[Atualizar nome e active]
    N --> O[Guardar na BD]
    O --> P[Retorna 200 OK]
    P --> Z

    B -->|PATCH /brands/id/deactivate| Q{Role e ADMIN/SUPERADMIN?}
    Q -->|Nao| F
    Q -->|Sim| R[Definir active = false]
    R --> S[Guardar na BD]
    S --> T[Retorna 200 OK]
    T --> Z
```

### 4.2 CRUD de Categorias

```mermaid
flowchart TD
    A([Inicio]) --> B{Operacao?}
    B -->|GET /categories| C[Consultar todas as categorias]
    C --> D[Retorna 200 OK com lista CategoryResponse]
    D --> Z([Fim])

    B -->|POST /categories| E{Role e ADMIN/SUPERADMIN?}
    E -->|Nao| F[Retorna 403 Forbidden]
    F --> Z
    E -->|Sim| G{parentCategoryId fornecido?}
    G -->|Sim| H[Resolver categoria pai]
    G -->|Nao| I[Categoria sem pai]
    H --> J[Criar Category com nome, pai e active=true]
    I --> J
    J --> K[Guardar na BD]
    K --> L[Retorna 201 CREATED]
    L --> Z

    B -->|PUT /categories/id| M{Role e ADMIN/SUPERADMIN?}
    M -->|Nao| F
    M -->|Sim| N[Procurar Category por ID]
    N --> O{Encontrada?}
    O -->|Nao| P[Retorna 404]
    P --> Z
    O -->|Sim| Q[Atualizar nome, pai e active]
    Q --> R[Guardar na BD]
    R --> S[Retorna 200 OK]
    S --> Z

    B -->|PATCH /categories/id/deactivate| T{Role e ADMIN/SUPERADMIN?}
    T -->|Nao| F
    T -->|Sim| U[Definir active = false]
    U --> V[Guardar na BD]
    V --> W[Retorna 200 OK]
    W --> Z
```

---

## 5. Carrinho de Compras

### 5.1 Consultar Carrinho

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /cart\ncom header X-User-Name]
    B --> C{X-User-Name presente?}
    C -->|Nao| D[Retorna 401 Unauthorized]
    D --> Z([Fim])
    C -->|Sim| E[Consultar todos os CartItems\ndo utilizador]
    E --> F[Converter para lista CartItemResponse]
    F --> G[Retorna 200 OK com lista]
    G --> Z
```

### 5.2 Adicionar Item ao Carrinho

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /cart\ncom CartItemRequest: productId, quantity\ne header X-User-Name]
    B --> C{X-User-Name presente?}
    C -->|Nao| D[Retorna 401 Unauthorized]
    D --> Z([Fim])
    C -->|Sim| E[Procurar CartItem existente\npara username + productId]
    E --> F{Item ja existe no carrinho?}
    F -->|Sim| G[Incrementar quantidade existente]
    G --> H[Guardar CartItem atualizado]
    F -->|Nao| I[Criar novo CartItem\ncom username, productId, quantity]
    I --> J[Guardar novo CartItem na BD]
    H --> K[Publicar evento Kafka\nTopico: cart-events]
    J --> K
    K --> L[Retorna 200 OK com CartItemResponse]
    L --> Z
```

### 5.3 Diminuir Quantidade no Carrinho

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber PATCH /cart/decreaseProductQuantity\ncom CartProductRequest: productId, quantity\ne header X-User-Name]
    B --> C[Procurar CartItem\npor username + productId]
    C --> D{Item encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F[Calcular nova quantidade\nnewQty = atual - pedido]
    F --> G{newQty <= 0?}
    G -->|Sim| H[Eliminar CartItem da BD]
    H --> I[Retorna carrinho atualizado]
    G -->|Nao| J[Atualizar quantidade do CartItem]
    J --> K[Guardar na BD]
    K --> I
    I --> Z
```

### 5.4 Remover Item do Carrinho

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber PATCH /cart/removeProduct\ncom CartProductRequest: productId\ne header X-User-Name]
    B --> C[Procurar CartItem\npor username + productId]
    C --> D{Item encontrado?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F[Eliminar CartItem da BD]
    F --> G[Retorna carrinho atualizado]
    G --> Z
```

### 5.5 Limpar Carrinho

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber DELETE /cart\ncom header X-User-Name]
    B --> C[Eliminar todos os CartItems\ndo utilizador]
    C --> D[Retorna 200 OK]
    D --> Z([Fim])
```

### 5.6 Limpar Carrinho Automatico - Evento Login

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: user-events\nMensagem: username]
    B --> C[Procurar todos os CartItems\ndo username]
    C --> D{Existem items?}
    D -->|Nao| E[Nenhuma acao necessaria]
    E --> Z([Fim])
    D -->|Sim| F[Eliminar todos os CartItems\ndo utilizador]
    F --> Z
```

---

## 6. Encomendas

### 6.1 Checkout - Carrinho para Encomenda

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /order/checkout\ncom header X-User-Name]
    B --> C[Chamar Cart Service\nGET /cart para obter items]
    C --> D{Carrinho vazio?}
    D -->|Sim| E[Retorna 400 Bad Request\nCarrinho vazio]
    E --> Z([Fim])
    D -->|Nao| F[Para cada item do carrinho:\nVerificar stock no Inventory Service\nGET /inventory/check]
    F --> G{Todos os items\ntem stock suficiente?}
    G -->|Nao| H[Retorna 400 Bad Request\nStock insuficiente]
    H --> Z
    G -->|Sim| I[Criar entidade Order\ncom status = HANDLING]
    I --> J[Para cada item do carrinho:\nObter preco do Catalog Service\nGET /products/id/price]
    J --> K[Criar OrderItems\ncom productId, quantity, price]
    K --> L[Calcular totalAmount\nsoma de todos os items]
    L --> M[Guardar Order na BD]
    M --> N[Para cada item:\nDiminuir stock no Inventory Service\nPOST /inventory/decrease]
    N --> O[Limpar carrinho do utilizador\nDELETE /cart]
    O --> P[Publicar evento Kafka\nTopico: order-placed\nMensagem: username]
    P --> Q[Publicar evento Kafka\nTopico: order-placed-events\nMensagem: productId:quantity]
    Q --> R[Retorna 201 CREATED\ncom OrderResponse]
    R --> Z
```

### 6.2 Criar Encomenda Direta

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /order\ncom CreateOrderRequest:\nusername, productId, quantity]
    B --> C[Determinar username\ndo header ou body]
    C --> D{Username valido?}
    D -->|Nao| E[Retorna 400 Bad Request]
    E --> Z([Fim])
    D -->|Sim| F[Verificar stock no Inventory Service\nGET /inventory/check]
    F --> G{Stock suficiente?}
    G -->|Nao| H[Retorna 400 Bad Request\nStock insuficiente]
    H --> Z
    G -->|Sim| I[Criar Order com status HANDLING]
    I --> J[Criar OrderItem com preco\nobtido do Catalog Service]
    J --> K[Guardar Order na BD]
    K --> L[Diminuir stock no Inventory Service]
    L --> M[Publicar eventos Kafka]
    M --> N[Retorna 201 CREATED]
    N --> Z
```

### 6.3 Consultar Encomenda por ID

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /order/id\ncom headers X-User-Name e X-User-Role]
    B --> C[Procurar Order por ID]
    C --> D{Order encontrada?}
    D -->|Nao| E[Retorna 404 Not Found]
    E --> Z([Fim])
    D -->|Sim| F{Requisitante e o dono\nou e Admin?}
    F -->|Nao| G[Retorna 403 Forbidden]
    G --> Z
    F -->|Sim| H[Retorna 200 OK com OrderResponse]
    H --> Z
```

### 6.4 Listar Encomendas do Cliente

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /order/list\ncom header X-User-Name]
    B --> C[Consultar todas as Orders\ndo username, ordenadas por data DESC]
    C --> D[Converter para lista OrderResponse]
    D --> E[Retorna 200 OK com lista]
    E --> Z([Fim])
```

### 6.5 Listar Todas as Encomendas - Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /order/backOffice/list\ncom header X-User-Role]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E{Filtros fornecidos?\nusername ou customerId}
    E -->|Sim| F[Filtrar orders pelo\nusername/customerId]
    E -->|Nao| G[Consultar todas as orders]
    F --> H[Converter para lista OrderResponse]
    G --> H
    H --> I[Retorna 200 OK com lista]
    I --> Z
```

### 6.6 Atualizar Estado da Encomenda - Admin

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber PATCH /order/id/status\ncom header X-User-Role e newStatus]
    B --> C{Role e ADMIN\nou SUPERADMIN?}
    C -->|Nao| D[Retorna 403 Forbidden]
    D --> Z([Fim])
    C -->|Sim| E[Procurar Order por ID]
    E --> F{Order encontrada?}
    F -->|Nao| G[Retorna 404 Not Found]
    G --> Z
    F -->|Sim| H{Novo estado valido?\n1=SHIPPED, 2=DELIVERED\n3=ONHOLD, 4=CANCELED}
    H -->|Nao| I[Retorna 400 Bad Request\nEstado invalido]
    I --> Z
    H -->|Sim| J[Atualizar status da Order]
    J --> K[Guardar alteracao na BD]
    K --> L[Retorna 200 OK com Order atualizada]
    L --> Z
```

---

## 7. Inventario

### 7.1 Verificar Stock

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber GET /inventory/check\ncom productId e quantity]
    B --> C[Procurar registo de inventario\npor productId]
    C --> D{Registo encontrado?}
    D -->|Nao| E[Retorna false\nProduto nao existe no inventario]
    E --> Z([Fim])
    D -->|Sim| F{quantity disponivel\n>= quantity pedida?}
    F -->|Sim| G[Retorna true\nStock suficiente]
    F -->|Nao| H[Retorna false\nStock insuficiente]
    G --> Z
    H --> Z
```

### 7.2 Diminuir Stock

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /inventory/decrease\ncom productId e quantity]
    B --> C[Procurar registo de inventario\npor productId]
    C --> D{Registo encontrado?}
    D -->|Nao| E[Lanca excecao:\nProduto nao encontrado]
    E --> Z([Fim])
    D -->|Sim| F{Stock atual >= quantity?}
    F -->|Nao| G[Lanca excecao:\nStock insuficiente]
    G --> Z
    F -->|Sim| H[Subtrair quantity do stock]
    H --> I[Guardar registo atualizado]
    I --> J[Retorna 200 OK]
    J --> Z
```

### 7.3 Sincronizar Stock

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /inventory/sync\ncom productId e quantity]
    B --> C[Procurar registo existente\npor productId]
    C --> D{Registo existe?}
    D -->|Sim| E[Atualizar quantity]
    D -->|Nao| F[Criar novo registo\ncom productId e quantity]
    E --> G[Guardar na BD]
    F --> G
    G --> H[Retorna 200 OK]
    H --> Z([Fim])
```

### 7.4 Consumo de Eventos Kafka - Inventory

```mermaid
flowchart TD
    A([Inicio]) --> B{Topico do evento?}
    B -->|product-events| C[Receber mensagem\nproductId:quantity]
    C --> D[Criar registo de inventario\ncom stock inicial]
    D --> Z([Fim])
    B -->|order-placed-events| E[Receber mensagem\nproductId:quantity]
    E --> F[Diminuir stock do produto]
    F --> Z
```

---

## 8. Pagamentos

### 8.1 Processar Pagamento

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /payments/process\ncom PaymentRequest:\namount, cardNumber, customerId, orderId]
    B --> C{Request e null?}
    C -->|Sim| D[Retorna FAILED:\nInvalid request]
    D --> Z([Fim])
    C -->|Nao| E{Amount > 0?}
    E -->|Nao| F[Retorna FAILED:\nInvalid amount]
    F --> Z
    E -->|Sim| G{Amount <= 1000?}
    G -->|Nao| H[Retorna FAILED:\nLimit exceeded]
    H --> Z
    G -->|Sim| I[Gerar Transaction ID\nUUID aleatorio]
    I --> J[Publicar evento Kafka\nTopico: payment-events\nMensagem: PAYMENT_SUCCESSFUL]
    J --> K[Retorna SUCCESS:\nTransaction-UUID]
    K --> Z
```

---

## 9. Notificacoes

### 9.1 Enviar Notificacao Manual

```mermaid
flowchart TD
    A([Inicio]) --> B[Receber POST /notifications/send\ncom NotificationRequest:\nemail, subject, message]
    B --> C[Registar notificacao no log]
    C --> D[Retorna 200 OK\nNotification sent successfully to email]
    D --> Z([Fim])
```

### 9.2 Notificacao de Login

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: user-events\nMensagem: username]
    B --> C[Construir notificacao:\nAssunto: Login confirmado\nMensagem: Bem-vindo username]
    C --> D[Enviar notificacao ao utilizador]
    D --> Z([Fim])
```

### 9.3 Notificacao de Novo Produto

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: product-events\nMensagem: productId:quantity]
    B --> C[Construir notificacao:\nAssunto: Novo produto disponivel\nMensagem: Newsletter com detalhes]
    C --> D[Enviar notificacao/newsletter]
    D --> Z([Fim])
```

### 9.4 Notificacao de Encomenda

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: order-placed-events\nMensagem: productId:quantity]
    B --> C[Construir notificacao:\nAssunto: Confirmacao de encomenda\nMensagem: Detalhes da encomenda]
    C --> D[Enviar notificacao ao cliente]
    D --> Z([Fim])
```

### 9.5 Notificacao de Pagamento

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: payment-events]
    B --> C{Tipo de evento?}
    C -->|PAYMENT_SUCCESSFUL| D[Construir notificacao:\nAssunto: Pagamento confirmado\nMensagem: Transacao bem-sucedida]
    D --> E[Enviar notificacao de sucesso]
    E --> Z([Fim])
    C -->|PAYMENT_FAILED| F[Construir notificacao:\nAssunto: Pagamento falhado\nMensagem: Alerta de falha]
    F --> G[Enviar alerta de falha]
    G --> Z
```

### 9.6 Notificacao de Confirmacao de Encomenda - Pos-Pagamento

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: order-confirmed-events\nMensagem: orderId]
    B --> C[Construir notificacao:\nAssunto: Encomenda confirmada\nMensagem: A encomenda orderId foi confirmada]
    C --> D[Enviar notificacao ao cliente]
    D --> Z([Fim])
```

### 9.7 Notificacao de Cancelamento de Encomenda

```mermaid
flowchart TD
    A([Inicio]) --> B[Kafka Consumer recebe evento\nTopico: order-cancelled-events\nMensagem: orderId]
    B --> C[Construir notificacao:\nAssunto: Encomenda cancelada\nMensagem: A encomenda orderId foi cancelada]
    C --> D[Enviar notificacao ao cliente]
    D --> Z([Fim])
```

---

## 10. API Gateway

### 10.1 Routing e Autenticacao de Pedidos

```mermaid
flowchart TD
    A([Inicio]) --> B[Cliente envia pedido HTTP\npara API Gateway porta 9000]
    B --> C{Path e publico?\n/auth/login, /auth/register\nGET /products, GET /brands\nGET /categories, /swagger-ui]
    C -->|Sim| D[Encaminhar pedido diretamente\npara o microservico destino]
    D --> Z2[Retorna resposta do servico]
    Z2 --> Z([Fim])
    C -->|Nao| E{Header Authorization\ncom Bearer token presente?}
    E -->|Nao| F[Retorna 401 Unauthorized\nMissing Authorization header]
    F --> Z
    E -->|Sim| G[Extrair token JWT do header]
    G --> H[Verificar assinatura JWT\nAlgoritmo: HMAC256\nSecret: my-secret-key]
    H --> I{Token valido?\nAssinatura + Issuer = auth-api}
    I -->|Nao| J[Retorna 401 Unauthorized\nInvalid token]
    J --> Z
    I -->|Sim| K[Extrair username e role\ndos claims do JWT]
    K --> L{Path requer SUPERADMIN?\nPOST /users/super-admin}
    L -->|Sim| M{Role e SUPERADMIN?}
    M -->|Nao| N[Retorna 403 Forbidden\nInsufficient permissions]
    N --> Z
    M -->|Sim| O[Adicionar headers:\nX-User-Name e X-User-Role]
    L -->|Nao| P{Path requer ADMIN?\n/users, /backOffice\nPOST-PUT-DELETE /products\nPOST-PUT-DELETE /brands\nPOST-PUT-DELETE /categories}
    P -->|Sim| Q{Role e ADMIN\nou SUPERADMIN?}
    Q -->|Nao| N
    Q -->|Sim| O
    P -->|Nao| O
    O --> R[Encaminhar pedido para\nmicroservico destino com headers]
    R --> S{Servico disponivel?}
    S -->|Sim| Z2
    S -->|Nao| T[Circuit Breaker ativado\nRetorna 503 Service Unavailable\ncom fallback message]
    T --> Z
```

---

## Diagrama Geral - Fluxo Completo de Compra E2E

```mermaid
flowchart TD
    A([Cliente]) --> B[POST /auth/register\nRegisto de conta]
    B --> C[POST /auth/login\nObter token JWT]
    C --> D[GET /products\nNavegar catalogo]
    D --> E[GET /products/search\nPesquisar produtos]
    E --> F[POST /cart\nAdicionar items ao carrinho]
    F --> G[GET /cart\nRever carrinho]
    G --> H{Pronto para comprar?}
    H -->|Nao| I[PATCH /cart/decreaseProductQuantity\nou PATCH /cart/removeProduct\nAjustar carrinho]
    I --> G
    H -->|Sim| J[POST /order/checkout\nFinalizar encomenda]
    J --> K[Order Service verifica stock\nvia Inventory Service]
    K --> L[Order Service obtem precos\nvia Catalog Service]
    L --> M[Criar Order com status HANDLING]
    M --> N[Diminuir stock no Inventory]
    N --> O[Limpar carrinho]
    O --> P[Kafka: order-placed-events]
    P --> Q[Notification Service\nenvia confirmacao]
    P --> R[POST /payments/process\nProcessar pagamento]
    R --> S{Pagamento aprovado?}
    S -->|Sim| T[Kafka: payment-events\nPAYMENT_SUCCESSFUL]
    T --> U[Notification Service\nenvia recibo]
    S -->|Nao| V[Kafka: payment-events\nPAYMENT_FAILED]
    V --> W[Notification Service\nenvia alerta falha]
    U --> X[GET /order/list\nCliente consulta encomendas]
    W --> X
    X --> Z([Fim])
```
