# Storefront

The **Storefront** section decides how products are listed on category and search pages when a shopper first opens them. This page also covers the [Category view page configuration](#category-view-page) section that follows it on the screen.

1. Go to **Configure >> Catalog >> Products**.
2. If your store has more than one channel, choose the channel at the top of the screen.
3. In **Storefront**, choose the **Default List Mode**.
4. Enter the **Products Per Page**.
5. Choose the **Sort By** order.
6. Click **Save Configuration**.

<ImagePopup src="/images/configure/products-storefront.png" alt="Storefront section of the Products screen" />

All three settings are per channel.

**Default List Mode:** Whether products are first shown as a **Grid** of cards or a **List** of rows. Shoppers can switch between the two on the page. If it's not set, **Grid** is used.

**Products Per Page:** The page sizes shoppers can choose from, separated by commas, such as `12,24,36`. The first value is used until a shopper chooses another. If it's empty, shoppers choose from 12, 24, 36 and 48.

**Sort By:** The order products are listed in until a shopper chooses another: **From A-Z**, **From Z-A**, **Newest First**, **Oldest First**, **Cheapest First** or **Expensive First**. If it's not set, **Expensive First** is used.

<ImagePopup src="/images/configure/products-storefront-listing.png" alt="Category page on the storefront with the sort order, page size and the list and grid buttons" />

## Category view page

The **Category view page configuration** section decides where a category's description appears on the category page, and whether a long one is shortened. It is available from Bagisto 2.5.3.

1. Go to **Configure >> Catalog >> Products**.
2. If your store has more than one channel, choose the channel at the top of the screen.
3. In **Category view page configuration**, choose the **Description Position**.
4. Switch **Collapsible Description** on or off.
5. Click **Save Configuration**.

<ImagePopup src="/images/configure/products-category-view-page.png" alt="Category view page configuration section with Description Position and Collapsible Description" />

Both settings are per channel, and their defaults keep the description above the products, shown in full.

**Description Position:** **Above the Products**, the default, shows the description under the category banner, before the products. **Below the Products** moves it under the product list, so shoppers see the products first.

**Collapsible Description:** Shows only the first lines of a long description, with a **Read More** button that expands it and **Read Less** to collapse it again. A description short enough to fit is shown in full, without the button. Search engines still read the whole description. Off by default.

The description is shown only on categories whose **Display Mode** includes it; see [Categories](../category/create-category.md#settings).

## Differences in Bagisto 2.4

In Bagisto 2.4, this section also holds **Allow customers to directly buy products**, which is in [Product View Page](./product-view-page.md) in Bagisto 2.5. The search settings of the Bagisto 2.4 **Search** section are under [Search Engines](./search-engines.md) in Bagisto 2.5. Bagisto 2.4 has no **Category view page configuration** section, and always shows the description above the products.
