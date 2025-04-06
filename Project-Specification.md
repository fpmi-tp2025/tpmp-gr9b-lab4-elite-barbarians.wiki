# Спецификация проекта

## Архитектура системы

Проект реализован на C++ с использованием SQLite для хранения данных.

### Основные компоненты:

1. Пользовательский интерфейс (консольное приложение)
2. Модуль работы с базой данных (SQLite)
3. Модуль бизнес-логики
4. Модуль тестирования (Google Test)

## Диаграммы

### Диаграмма классов

``` mermaid
classDiagram
    class User {
        -int user_id
        -string username
        -string password
        -bool is_admin
        -int broker_id
        +login()
        +register()
    }
    
    class Broker {
        -int broker_id
        -string surname
        -string address
        -int birth_year
        +showDealsOnDate()
        +showTopProductTypeSales()
    }
    
    class Product {
        -int product_id
        -string name
        -string type
        -double unit_price
        -int supplier_id
        -date shelf_life
        -int quantity_supplied
    }
    
    class Deal {
        -int deal_id
        -date deal_date
        -int product_id
        -int quantity_sold
        -int broker_id
        -int buyer_id
    }
    
    class Firm {
        -int firm_id
        -string name
        -bool is_supplier
    }
    
    class BrokerStats {
        -int broker_id
        -int total_units_sold
        -double total_sales_amount
    }
    
    User "1" -- "0..1" Broker
    Broker "1" -- "*" Deal
    Product "1" -- "*" Deal
    Firm "1" -- "*" Product
    Firm "1" -- "*" Deal
    Broker "1" -- "1" BrokerStats
```


### Диаграмма последовательности

``` mermaid
sequenceDiagram
    participant A as Администратор
    participant S as Система
    participant D as База данных
    participant B as Статистика маклера
    
    A->>S: Запрос на добавление сделки
    S->>D: Проверка наличия товара
    D-->>S: Подтверждение наличия
    S->>D: Создание записи о сделке
    D-->>S: Подтверждение создания
    S->>D: Обновление количества товара
    S->>B: Обновление статистики маклера
    B-->>S: Подтверждение обновления
    S-->>A: Подтверждение выполнения
```

### Диаграмма компонентов

``` mermaid
graph TB
    UI[Пользовательский интерфейс]
    BL[Бизнес-логика]
    DB[(База данных SQLite)]
    Stats[Модуль статистики]
    Auth[Модуль аутентификации]
    
    UI --> BL
    BL --> DB
    BL --> Stats
    BL --> Auth
    Stats --> DB
    Auth --> DB
```

### Диаграмма размещения

``` mermaid
graph TB
    subgraph Client
        UI[Клиентское приложение]
    end
    
    subgraph Server
        App[Серверное приложение]
        DB[(База данных SQLite)]
    end
    
    UI -->|TCP/IP| App
    App --> DB
```