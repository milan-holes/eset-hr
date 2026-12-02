# Challenge 1: Shopping Cart Domain

## Goal

Implement a framework-independent `ShoppingCart` domain object that manages cart items and selections, and calculates the cart price. Demonstrate clear domain modelling, validation, automated testing, accurate money handling, and appropriate use of design patterns.

## Rules and Tooling

- **Language:** PHP 8.x
- **Testing:** PHPUnit. Use test-driven development (TDD): write a failing test before implementing each behavior, then make it pass and refactor.
- **Coverage:** Achieve 100% code coverage for the challenge implementation, verified with a PHPUnit coverage report.

## Core Requirements

The solution must use at least the following design patterns:

- The Repository pattern for product and variation lookup.
- The Strategy pattern for promotion eligibility and discount calculation.

### Shopping Cart Object

The cart object owns the cart's state and exposes operations for managing it. Exact method names and signatures are your decision. It should support:

- Adding an item using its product ID, variation ID, and quantity.
- Removing an item from the cart.
- Updating an item's quantity.
- Changing an item's variation.
- Selecting or changing shipping and payment methods.
- Applying or removing a promotion.
- Calculating the current price breakdown after cart state changes.

An illustrative usage flow:

```php
$cart->addItem('TSHIRT', 'TSHIRT-BLACK-XL', 2);
$cart->addItem('BOOK', 'BOOK-PAPERBACK', 1);
$cart->setShippingMethod('COURIER');
$cart->setPaymentMethod('CASH_ON_DELIVERY');
$cart->applyPromotion('TSHIRT20');

$priceBreakdown = $cart->calculate();
```

The cart should validate product and variation selections through the repository. Calculating the price should reflect the current cart state. All money values in the returned price breakdown are in cents.

**Example price breakdown returned by `calculate()`:**

```json
{
  "items": [
    {
      "productId": "TSHIRT",
      "variationId": "TSHIRT-BLACK-XL",
      "quantity": 2,
      "unitNetPrice": 2199,
      "netSubtotal": 4398,
      "discount": 880,
      "discountedNetSubtotal": 3518,
      "vatRate": 20,
      "vat": 704,
      "grossSubtotal": 4222
    },
    {
      "productId": "BOOK",
      "variationId": "BOOK-PAPERBACK",
      "quantity": 1,
      "unitNetPrice": 2500,
      "netSubtotal": 2500,
      "discount": 0,
      "discountedNetSubtotal": 2500,
      "vatRate": 10,
      "vat": 250,
      "grossSubtotal": 2750
    }
  ],
  "productsNetSubtotal": 6898,
  "productDiscount": 880,
  "discountedProductsNetSubtotal": 6018,
  "shippingNet": 499,
  "paymentNet": 250,
  "netTotal": 6767,
  "vatBreakdown": {
    "10": 250,
    "20": 854
  },
  "vatTotal": 1104,
  "grossTotal": 7871
}
```

### Money and VAT

All monetary values must be represented as integers in the smallest currency unit.

```php
100;  // EUR 1.00
1299; // EUR 12.99
```

All catalog prices are net prices, before VAT. The cart uses a single currency, EUR.
VAT is rounded to the nearest cent per line or charge using half-up rounding.

---

### Product Catalog and Repository

Products can have multiple variations. Each variation may have a different price and availability. Use the supplied [products.json](products.json) as the initial catalog fixture. Prices are net EUR amounts in cents; the file includes available and unavailable variations for testing.

The product and variation lookup must go through a repository abstraction. The `ShoppingCart` and pricing logic must not read the catalog JSON or array directly.

A possible interface is:

```php
interface ProductRepository
{
    public function getProduct(string $productId): Product;

    public function getVariation(
        string $productId,
        string $variationId,
    ): ProductVariation;
}
```

Provide an in-memory implementation for the exercise. It may load the JSON fixture or receive equivalent catalog records:

```php
final class InMemoryProductRepository implements ProductRepository
{
    public function __construct(private array $products)
    {
    }

    public function getProduct(string $productId): Product
    {
        // Find and return the product, or report that it does not exist.
    }

    public function getVariation(
        string $productId,
        string $variationId,
    ): ProductVariation {
        // Verify that the variation belongs to the requested product.
    }
}
```

The repository should explicitly handle:

- Unknown products.
- Unknown variations.
- A variation that belongs to a different product.
- Unavailable variations.

The design should allow the in-memory repository to be replaced later by a database or external catalog implementation without changing the pricing logic.

---

### Promotions

The initial promotion configuration is:

```php
$promotions = [
    [
        'code' => 'SAVE10',
        'type' => 'percentage',
        'value' => 10,
        'productIds' => null,
    ],
    [
        'code' => 'TSHIRT20',
        'type' => 'product_percentage',
        'value' => 20,
        'productIds' => ['TSHIRT'],
    ],
    [
        'code' => 'BOOK500',
        'type' => 'product_fixed',
        'value' => 500,
        'productIds' => ['BOOK'],
    ],
];
```

Only one promotion needs to be active on a cart at a time.

#### Promotion Strategy

Different promotion behaviors must be implemented as interchangeable strategies. Avoid placing all promotion rules in the `ShoppingCart` object or a growing `if/elseif` block in the price calculator.
A possible interface is:

```php
interface PromotionStrategy
{
    public function supports(Promotion $promotion): bool;

    public function isEligible(
        Promotion $promotion,
        Cart $cart,
    ): bool;

    public function calculateDiscount(
        Promotion $promotion,
        Cart $cart,
    ): Discount;
}
```

Possible implementations include:

```php
final class OrderPercentagePromotionStrategy
    implements PromotionStrategy
{
    // SAVE10: percentage discount from all eligible product lines.
}

final class ProductPercentagePromotionStrategy
    implements PromotionStrategy
{
    // TSHIRT20: percentage discount only from selected products.
}

final class ProductFixedPromotionStrategy
    implements PromotionStrategy
{
    // BOOK500: fixed discount only from selected products.
}
```

A resolver may choose the appropriate strategy:

```php
final class PromotionStrategyResolver
{
    /** @param iterable<PromotionStrategy> $strategies */
    public function __construct(private iterable $strategies)
    {
    }

    public function resolve(Promotion $promotion): PromotionStrategy
    {
        // Return a supporting strategy or report an unsupported type.
    }
}
```

The exact names and interface are your decision. The important requirements are:

- Promotion algorithms are separated from the `ShoppingCart` operations.
- Eligibility is evaluated by the selected strategy.
- A new promotion type can be added without modifying the core cart calculation.
- Strategies can be unit-tested independently.

#### Promotion Examples

`SAVE10`

```text
T-shirt subtotal: EUR 50.00
Book subtotal:    EUR 30.00
Eligible amount:  EUR 80.00
Discount:         EUR  8.00
```

`TSHIRT20`

```text
T-shirt subtotal: EUR 50.00
Book subtotal:    EUR 30.00
Eligible amount:  EUR 50.00
Discount:         EUR 10.00
```

The book must not be discounted.
`BOOK500`

```text
Book subtotal:    EUR  3.00
Configured value: EUR  5.00
Applied discount: EUR  3.00
```

A fixed discount cannot exceed the eligible product subtotal, and the order cannot become negative.
If a promotion is not eligible because the cart contains no applicable product, return a clear validation/domain error rather than silently applying a zero discount.

---

### Shipping Methods

```php
$shippingMethods = [
    [
        'code' => 'COURIER',
        'netPrice' => 499,
        'vatRate' => 20,
        'freeFrom' => 10000,
    ],
    [
        'code' => 'EXPRESS',
        'netPrice' => 999,
        'vatRate' => 20,
        'freeFrom' => null,
    ],
    [
        'code' => 'PICKUP',
        'netPrice' => 199,
        'vatRate' => 20,
        'freeFrom' => 5000,
    ],
];
```

`freeFrom` is the minimum discounted net product subtotal required for free shipping. `null` means that the method is never free.
The threshold is inclusive:

```text
EUR 99.99  -> shipping is charged
EUR 100.00 -> shipping is free
EUR 100.01 -> shipping is free
```

Free-shipping eligibility is calculated after product promotions, using:

```text
product net subtotal - product discount
```

VAT, shipping, and payment charges do not count toward the threshold.
Example:

```text
Product net subtotal:          EUR 110.00
Promotion:                    -EUR  20.00
Discounted product subtotal:   EUR  90.00
Free shipping from:            EUR 100.00
Result: shipping is charged
```

---

### Payment Methods

```php
$paymentMethods = [
    [
        'code' => 'CARD',
        'netPrice' => 0,
        'vatRate' => 20,
    ],
    [
        'code' => 'BANK_TRANSFER',
        'netPrice' => 0,
        'vatRate' => 20,
    ],
    [
        'code' => 'CASH_ON_DELIVERY',
        'netPrice' => 250,
        'vatRate' => 20,
    ],
];
```

The selected payment method may add a charge to the order. The payment charge is not affected by product promotions and does not count toward free shipping.

### Calculation Order

1. Load and validate products and variations through `ProductRepository`.
2. Calculate each product line's net subtotal.
3. Resolve the appropriate `PromotionStrategy`.
4. Check promotion eligibility and calculate the product discount.
5. Allocate the discount to eligible product lines.
6. Calculate the discounted net product subtotal.
7. Determine whether shipping is free.
8. Add shipping and payment charges.
9. Calculate VAT for discounted product lines, shipping, and payment.
10. Return the final price breakdown.

If a discount covers lines with different VAT rates, allocate it proportionally before calculating VAT. Any rounding remainder must be allocated deterministically, and allocated discounts must add up to the exact total discount.

---

### Validation and Domain Errors

- Product and variation IDs are non-empty strings.
- Quantity is a positive integer when adding an item or updating its quantity.
- The product exists.
- The variation exists, belongs to the product, and is available.
- The shipping method exists.
- The payment method exists.
- The promotion code exists and is valid for at least one cart line.
- Prices are not negative.
- VAT rates are valid.

Report invalid operations and selections using consistent domain-level errors, such as exceptions or result objects.

### Testing Expectations

Use PHPUnit and follow the TDD cycle for the implementation: write a failing test, implement the behavior, and refactor while keeping the tests green. The challenge implementation must reach 100% code coverage, verified with a PHPUnit coverage report.

### Worked Example

Cart:

```text
2 x TSHIRT-BLACK-XL at EUR 21.99 net, VAT 20%
1 x BOOK-PAPERBACK at EUR 25.00 net, VAT 10%
```

Options:

```text
Promotion: TSHIRT20
Shipping:  COURIER, EUR 4.99 net, free from EUR 100.00
Payment:   CASH_ON_DELIVERY, EUR 2.50 net
```

Calculation:

```text
T-shirt subtotal:                       EUR 43.98
Book subtotal:                          EUR 25.00
Product net subtotal:                   EUR 68.98

TSHIRT20 discount, 20% of EUR 43.98:   -EUR  8.80
Discounted product net subtotal:        EUR 60.18

Shipping is charged because EUR 60.18 is below EUR 100.00.

Shipping net:                           EUR  4.99
Payment net:                            EUR  2.50
Net total:                              EUR 67.67
```

VAT:

```text
Discounted T-shirt: EUR 35.18 x 20% = EUR 7.04
Book:               EUR 25.00 x 10% = EUR 2.50
Shipping:           EUR  4.99 x 20% = EUR 1.00
Payment:            EUR  2.50 x 20% = EUR 0.50

VAT at 10%: EUR 2.50
VAT at 20%: EUR 8.54
VAT total:  EUR 11.04
Gross total: EUR 78.71
```

---

## Deliverable

- A working `ShoppingCart` object that supports adding, removing, and updating items; changing variations; selecting shipping/payment methods; applying promotions; and calculating a price breakdown.
- Product and variation lookup through a repository abstraction.
- Promotion eligibility and calculations implemented as strategies.
- Automated PHPUnit tests written using TDD, with 100% code coverage for the challenge implementation.
- A short description of what you would improve for production use.
