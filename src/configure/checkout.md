# Checkout

The **Checkout** screen decides whether shoppers can buy at all, whether guests can check out, what the cart page offers, whether customers can leave a note with their order, and how the mini cart behaves. These settings apply to the whole store, except **Order Note**, which is set per channel.

## Shopping cart

1. Go to **Configure >> Sales >> Checkout**.
2. If your store has more than one channel, choose the channel at the top of the screen. Only **Order Note** differs from one channel to another.
3. In **Shopping Cart**, switch each setting described below on or off.
4. Click **Save Configuration**.

<ImagePopup src="/images/configure/checkout-settings.png" alt="Shopping Cart and Mini Cart sections of the Checkout screen, with Order Note switched on" />

In a new store, **Order Note** is off and the other four settings are on.

| Setting | What it does |
|---|---|
| **Cart Page** | Turns buying on or off for the whole storefront. When it's off, the store works as a catalog: **Add To Cart**, **Buy Now** and the cart icon are hidden, product pages show a **Contact Us** button that opens a contact form, products can't be moved from the [wishlist](../customer/customer-account.md#wishlist) to the cart, and the cart and checkout pages can't be opened. |
| **Allow Guest Checkout** | Lets shoppers place an order without signing in. When it's off, shoppers who go to checkout are sent to sign in first, and return to checkout afterwards. |
| **Cross-Sell Products** | Shows cross-sell products on the cart page. How many are shown is set under [Cart View Page](./cart-view-page.md). |
| **Estimated Shipping** | Shows **Estimate Shipping and Tax** on the cart page, where shoppers enter their destination to see the shipping and tax before checkout. |
| **Order Note** | Adds an **Order Note** box at checkout, above the **Place Order** button, once the customer has chosen how to pay. Customers can write up to 1,000 characters, such as delivery instructions. The note shows on the order in the admin panel, in the new order email to the admin and on the customer's order page. Saved per channel. Available from Bagisto 2.5.3. |

<ImagePopup src="/images/configure/checkout-order-note-storefront.png" alt="Order Note box above the Place Order button at the storefront checkout" />

### Require an account for particular products

While **Allow Guest Checkout** is on, you can still require an account for particular products:

1. Go to **Catalog >> Products**.
2. Open the product.
3. Switch **Guest Checkout** off.
4. Click **Save Product**.

When the cart holds such a product, or any downloadable product, guests are sent to sign in before checkout. The product's **Guest Checkout** field is described in [Products](../product-types/products.md#shipping-and-settings).

## Mini cart

The mini cart is the drawer that opens from the cart icon in the storefront header.

1. Go to **Configure >> Sales >> Checkout**.
2. In **Mini Cart**, set the options described below.
3. Click **Save Configuration**.

| Setting | What it does |
|---|---|
| **Display Mini Cart** | Opens the mini cart when shoppers click the cart icon. When it's off, the cart icon takes shoppers straight to checkout. It's on in a new store. |
| **Summary** | What the number on the cart icon counts. **Display number of items in cart**, the default, counts the different items in the cart. **Display item quantities** counts the total quantity, so two units of one product count as two. It applies only while **Display Mini Cart** is on; while it's off, the number counts the total quantity. |
| **Mini Cart Offer Information** | A line of text under the mini cart's heading, such as a promotion. Up to 200 characters. The default is `Get Up To 30% OFF on your 1st order`. |

<ImagePopup src="/images/configure/checkout-mini-cart-storefront.png" alt="Mini cart on the storefront with the offer text under its heading" />

## Differences in Bagisto 2.4

In Bagisto 2.4, **Summary** is in its own **My Cart** section on this screen, and there is no **Order Note** setting.
