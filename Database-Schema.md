# Схема базы данных

``` mermaid
erDiagram
    Brokers {
        integer broker_id PK
        text surname
        text address
        integer birth_year
    }

    Firms {
        integer firm_id PK 
        text name
        integer is_supplier
    }

    Products {
        integer product_id PK
        text name
        text type
        real unit_price
        integer supplier_id FK
        text shelf_life
        integer quantity_supplied
    }

    Deals {
        integer deal_id PK
        text deal_date
        integer product_id FK
        integer quantity_sold
        integer broker_id FK
        integer buyer_id FK
    }

    BrokerStats {
        integer broker_id PK,FK
        integer total_units_sold
        real total_sales_amount
    }

    Users {
        integer user_id PK
        text username
        text password 
        integer broker_id FK
        boolean is_admin
    }

    Firms ||--o{ Products : supplies
    Products ||--o{ Deals : involves
    Brokers ||--o{ Deals : handles
    Firms ||--o{ Deals : buys
    Brokers ||--|| BrokerStats : has
    Brokers ||--o{ Users : has
```