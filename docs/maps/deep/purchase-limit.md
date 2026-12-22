# Purchase limit: happy path and gotchas (synthetic)

Read once, after the topic matched. Then use the console and the database only to confirm the current state.

## Happy path

1. An admin opens a product and sets *Purchase limit* to 5. The editor confirms with a toast.
2. `products.purchase_limit` holds 5 for the product.
3. A buyer adds 6 pieces to the cart. The cart refuses and names the limit.
4. A buyer adds 5 pieces. The cart accepts.

## Gotchas

- An empty field means "no limit"; 0 is refused in the editor.
- The storefront caches a product for 60 seconds: a new limit applies to the cart after the cache expires.
- CSV import accepts the limit column but skips the row silently when the value is not a whole number.
