# Java Exception Handling — Shopping Cart System

An object-oriented shopping cart system demonstrating custom exception design (ProductNotFoundException, InvalidOperationException) integrated with modular discount strategies.

## Key Components

- **Custom Exceptions**: Lib/ProductNotFoundException.java, Lib/InvalidOperationException.java
- **Pricing & Discounts** (Lib/Discount/): DiscountStrategy, DefaultPricingStrategy, BogoDiscountStrategy, BulkDiscountStrategy
- **Core Domain** (Lib/): Product, ProductCatalog, CartItem, ShoppingCart, PricingService

## Project Structure

```text
Exception/
├── App.java
└── Lib/
    ├── CartItem.java
    ├── InvalidOperationException.java
    ├── PricingService.java
    ├── Product.java
    ├── ProductCatalog.java
    ├── ProductNotFoundException.java
    ├── ShoppingCart.java
    └── Discount/
        ├── BogoDiscountStrategy.java
        ├── BulkDiscountStrategy.java
        ├── DefaultPricingStrategy.java
        └── DiscountStrategy.java
```

## How to Run

```bash
javac App.java Lib/*.java Lib/Discount/*.java
java App
```