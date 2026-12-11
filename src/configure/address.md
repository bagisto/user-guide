# Address

The **Address** screen decides which address fields customers must fill in, how many street address lines the address forms show, and which countries customers can choose. All three sections are saved per channel, so choose the channel at the top of the screen first when your store has more than one.

In the admin panel, the address forms follow the settings of the customer's channel. On Bagisto 2.5.1 and earlier, they follow the default channel's.

## Requirements

1. Go to **Configure >> Customer >> Address**.
2. In **Requirements**, switch **Country** on to make it required, or off to make it optional.
3. Switch **State** on or off.
4. Switch **Zip** on or off.
5. Click **Save Configuration**.

<ImagePopup src="/images/configure/customer-address.png" alt="Requirements, Information and Countries sections of the Address screen, with three allowed countries chosen" />

All three are on by default. The requirements apply on the storefront to the address forms in the customer account, the addresses at checkout and the **Estimate Shipping and Tax** form on the cart page. In the admin panel, the address form you create an order with marks **Country** and **State** as required or optional to match, but the admin panel still asks for a country, state and zip before it saves an address.

## Information

1. Go to **Configure >> Customer >> Address**.
2. In **Information**, enter the number of **Lines in a Street Address**, from `1` to `4`. The default is `1`.
3. Click **Save Configuration**.

The address forms show that many street address lines: in the customer account and at checkout on the storefront, and in the admin panel when you add a customer's address or create an order.

## Countries

**Allowed Countries** limits the countries customers can choose. It is available from Bagisto 2.5.2.

1. Go to **Configure >> Customer >> Address**.
2. In **Countries**, click **Allowed Countries**.
3. Choose each country you sell to. Type in the field to find a country in the list.
4. Click **Save Configuration**.

Leave **Allowed Countries** empty to offer every country, which is how a new store starts. To offer every country again later, remove every country from the field and save.

While countries are chosen, only those countries, and their states, are offered in the address forms of the customer account, at checkout and in **Estimate Shipping and Tax** on the cart page. An address in any other country is refused with *This store does not accept addresses in the selected country.* In the admin panel, a customer's address forms and the addresses of an order you create for them offer only the countries of the customer's channel.

The address forms customers fill in are described in [Customer Account](../customer/customer-account.md#address), and adding an address in the admin panel in [Customers](../customer/create-customer.md).

## Differences in Bagisto 2.4

Bagisto 2.4 has no **Countries** section, so the storefront offers every country.
