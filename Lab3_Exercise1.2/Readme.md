# Lab3 – Exercise 1.2: Shopping Cart

This page is a simple shopping cart built with plain HTML, CSS, and very simple JavaScript (no advanced features).

## 1. Idea of all functions

- Data structures
	- `products`: a fixed list of products with `{ id, name, price, image }`.
	- `cart`: an array that holds items the user added with `{ id, name, price, quantity }`.

- `addToCart(productId)`
	- Finds the product in `products` by `id`.
	- If the item already exists in `cart`, increase its `quantity` by 1; otherwise push a new item with `quantity = 1`.
	- Calls `renderCart()` and `calculateTotal()` to refresh the UI and totals.

- `removeFromCart(itemId)`
	- Finds the item in `cart` by `id` and removes it with `splice`.
	- Calls `renderCart()` and `calculateTotal()` after removal.

- `updateQuantity(productId, change)`
	- Looks for the matching cart item and adjusts `quantity` by `change` (either `+1` or `-1`).
	- If the quantity becomes `0` or less, the item is removed from the cart.
	- Calls `renderCart()` and `calculateTotal()` to update the display.

- `calculateTotal()`
	- Loops through `cart` to calculate the total price and total item count.
	- Updates `#cartTotal` (formatted to 2 decimals) and the badge `#cartCount`.

- `renderProducts()`
	- Builds product cards into `#productsGrid` using simple string concatenation.
	- Each card has an "Add to Cart" button that calls `addToCart(id)`.

- `renderCart()`
	- If `cart` is empty, shows a message: "Your cart is empty." in `#cartItems`.
	- Otherwise, outputs each cart item row with:
		- Name and unit price
		- `-` and `+` buttons (call `updateQuantity(id, -1)` and `updateQuantity(id, 1)`)
		- `Remove` button (calls `removeFromCart(id)`)
		- Line total for that row

- `toggleCart()`
	- Shows or hides the cart section by toggling the `display` style of `#cartSection`.

## 2. How the code run

1) When the page loads
	 - `renderProducts()` creates and shows all product cards.
	 - `renderCart()` prepares the cart area (empty message if nothing in the cart).
	 - `calculateTotal()` sets the initial total and cart count to `0`.

2) When the user clicks "Add to Cart"
	 - `addToCart(id)` adds or increments the item in `cart`.
	 - The cart list and totals update immediately.

3) When the user changes quantities
	 - `-` button calls `updateQuantity(id, -1)`; `+` button calls `updateQuantity(id, 1)`.
	 - If the quantity drops to 0, the item is removed.
	 - Totals and the cart count badge refresh after each change.

4) When the user removes an item
	 - `removeFromCart(id)` deletes it from `cart` and refreshes the UI and totals.

5) When the user toggles the cart
	 - Clicking the cart icon calls `toggleCart()` to show or hide the cart section.

UI elements used
- Products grid: `#productsGrid`
- Cart section wrapper: `#cartSection`
- Cart items container: `#cartItems`
- Cart count badge: `#cartCount`
- Cart grand total: `#cartTotal`

That’s it—the code uses simple loops and direct DOM updates so it’s easy to follow and modify.

