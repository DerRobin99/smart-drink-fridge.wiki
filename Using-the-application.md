# Using the application

## Correct a forgotten scan

Open the product, expand **Correct counted stock**, select the fridge location and enter the actual number of units. If accounts are enabled, sign in as an administrator. The correction records the location, previous count and new count in booking history. Earlier bookings remain intact, and corrections do not count as purchases or consumption.

## Products and barcodes

A product contains a name, brand, packaging information, current stock, minimum stock, target stock, price, and currency. Multiple EAN/barcodes can point to the same product.

Each barcode can represent:

- A single drink
- A multipack quantity
- An add-to-stock action
- A remove-from-stock action

The barcode form can look up product details through Open Food Facts or accept manual data.

## Prices and currencies

Prices can be entered while stocking drinks. The unit price and currency are stored with each booking so historical financial statistics remain meaningful after a product price changes.

Currencies are reported separately. The application does not invent exchange rates or combine incompatible currencies into one total.

The default currency for new products and prices can be selected globally in
**Settings**. Existing products keep their recorded currency, and every form
still allows an explicit currency where appropriate.

## Checkout home screen

When user accounts are enabled, administrators can optionally replace the
management dashboard as the default start page with a touch-friendly checkout.
Users identify themselves by PIN/password or NFC, select a drink tile and a
quantity, and confirm the removal. Each tile shows the available product image,
name, and stock. The original dashboard remains accessible.

## Statistics

The statistics page includes:

- Consumption totals for common periods
- Consumption ranking per product
- Daily consumption
- Inventory, purchase, and consumption value per currency
- Per-product consumption forecast

Forecasts use up to the last 30 days and require at least seven days of history. Days without consumption are included. Empty products, no recent consumption, and insufficient history are shown as separate states.

## Minimum and target stock

Minimum stock controls low-stock behavior and Home Assistant synchronization. Target stock describes the desired refill level.

## Cancelling scanner bookings

Scanner transactions can be cancelled using the configured `STORNO_PASSWORT`. The application prevents a cancellation when it would create invalid negative stock.
