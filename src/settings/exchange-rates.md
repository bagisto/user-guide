# Exchange Rates

Product prices are entered in your store's base currency. An exchange rate converts those prices into another [currency](./currencies.md), so shoppers who switch currency see correct prices.

For example, if your base currency is the US Dollar and the exchange rate for the Euro is `0.92`, a $100.00 product is shown as €92.00. Without an exchange rate, the price isn't converted, so the same product would be shown as €100.00.

## Your exchange rates

Go to **Settings >> Exchange Rates** to see each rate with its **ID**, **Currency Name** and **Exchange Rate**. From Bagisto 2.5.3, the **Exchange Rate** column reads as a conversion from your base currency, such as `1 USD = 0.92 EUR`, and you can find a rate by using **Filter** with the rate itself, such as `0.92`.

<ImagePopup src="/images/settings/exchange-rates.png" alt="Exchange Rates grid listing each rate as a conversion from the base currency, with the Update Exchange Rate and Create Exchange Rate buttons" />

## Create an exchange rate

1. Go to **Settings >> Exchange Rates**.
2. Click **Create Exchange Rate**.
3. Check the **Source Currency**. It shows your base currency and can't be changed.
4. Choose the **Target Currency**.
5. Enter the **Rate**: what one unit of the base currency is worth in the target currency.
6. Click **Save Exchange Rate**.

   <ImagePopup src="/images/settings/create-exchange-rate.png" alt="Create Exchange Rate form converting US Dollars to British Pounds at a rate of 0.79" />

The message *Exchange Rate Created Successfully* appears and the rate is listed.

- Each currency can have one exchange rate. The **Target Currency** list also shows currencies that already have one; to change their rate, edit the existing rate instead.
- The base currency doesn't need a rate and isn't in the list.

## Edit or delete an exchange rate

To edit a rate:

1. Go to **Settings >> Exchange Rates**.
2. Click the edit icon of the rate. The **Edit Exchange Rates** form opens.
3. Change the **Rate**.
4. Click **Save Exchange Rate**.

The message *Exchange Rate Updated Successfully* appears.

To remove a rate:

1. Go to **Settings >> Exchange Rates**.
2. Click the delete icon of the rate.
3. Click **Agree** to confirm.

Prices in that currency are then shown without conversion.

## Update rates automatically

Instead of entering rates by hand, you can fetch the latest rates from an exchange rate service, **Exchange Rates API** or **Fixer API**.

1. Choose the service and enter its API key under [Configure >> General >> Exchange Rates](../configure/exchange-rates-configurations.md).
2. Go to **Settings >> Exchange Rates**.
3. Click **Update Exchange Rate**.

Bagisto fetches the latest rate for each of your currencies and creates or updates its exchange rate. The message *Exchange Rate Updated Successfully* appears. A currency the service doesn't return a rate for keeps its current rate. If the service can't be reached, or its API key is missing or wrong, the message *Exchange rates could not be updated. Either the exchange rate service is unavailable, or its API key has not been configured.* appears. Check the key under **Configure >> General >> Exchange Rates**. Your developer can find the exact error in the store's log.

Updating rates needs the **Edit** permission for exchange rates in your [role](./roles.md).

To update the rates on a schedule instead, see [Scheduled import](../configure/exchange-rates-configurations.md#scheduled-import).
