# About

The **About** group has two screens. **General** shows what your store runs on and which services it uses, and **System Health** checks that the services your store needs are working. There is nothing to change on either, so neither has a **Save Configuration** button.

## General

Open this screen when support asks which version you are on, or to confirm that a setting made elsewhere has taken effect.

Go to **Configure >> About >> General**. The information is grouped into cards in two columns.

The first column holds these cards:

- **Bagisto** – the **Version** of Bagisto your store runs.
- **Database** – the database **Engine** and its **Version**.
- **Search** – the search **Engine** in use, as set under [Search Engines](./search-engines.md). For Elasticsearch it also shows the **Version** and a **Status** with a green or red dot, as found by a **Test Connection** in the last five minutes. Otherwise **Version** shows **Not Available** and **Status** shows **Not Checked**.
- **Mail** – the **Transport** email is sent through, such as **SMTP** or **Brevo API**, as set under [Email Settings](./email-settings.md).
- **Storage** – whether the **Public Link** to uploaded files exists, and the storage **Driver**, as set under [File Management](./file-management.md). For Amazon S3 or Cloudflare R2 it also shows a **Status** with a green or red dot.
- **Cached** – whether the **Configuration**, **Events**, **Routes** and **Views** are cached. Clear or build them under [Cache Management](./cache-management.md).

The second column holds these cards:

- **Environment** – the **Application Name**, the **Laravel Version**, **PHP Version** and **Composer Version**, the **Environment** (**Local**, **Staging**, **Testing** or **Production**), whether **Debug Mode** is on, the store **URL**, whether **Maintenance Mode** is on, the **Timezone** and the **Locale**.
- **Drivers** – the services that handle the **Cache**, the **Log**, the **Queue** and the **Session**.

A value that isn't set up shows **Not Configured**.

If this screen shows **Debug Mode** on while the environment is **Production**, ask whoever manages the server to turn debug mode off, because it can show technical details to visitors when something goes wrong.

## System Health

**System Health** runs a set of checks on the services your store depends on, such as the scheduler, the queue worker and email, and tells you which need attention. It is available from Bagisto 2.5.2.

Go to **Configure >> About >> System Health**, or click **System Health** in the account menu of the header. Both are shown only to admin users whose role has the **Configure** permission.

The top of the screen sums up the result, such as *Everything the store needs is working.* or *2 of 11 checks need attention.*, with the number of checks in each state. The checks follow in cards, grouped by state:

- **Needs attention**: the check failed. The card says what is wrong and, where a setting can fix it, **Open settings** takes you to that configuration screen.
- **Not confirmed yet**: the store hasn't seen the service run yet, for example a scheduler that was set up a moment ago. These cards are listed with the ones that need attention.
- **Working**: the check passed.
- **Not in use**: your store doesn't use the service, so there is nothing to check.

<ImagePopup src="/images/configure/about-system-health.png" alt="System Health screen with its summary and the check cards grouped by state" />

| Check | What it looks at |
|---|---|
| **Queue worker** | Processes emails, imports and indexing in the background. Not in use when the store doesn't use a queue. |
| **Failed jobs** | Background jobs that stopped with an error and wait for a retry. |
| **Scheduler** | Runs timed tasks such as price rules, exchange rates and invoice reminders. See [Scheduled Tasks](../getting-started/scheduled-tasks.md). |
| **Email** | Sends order, account and admin emails. It needs attention when no mail server, or no Brevo API key, is set up under [Email Settings](./email-settings.md). |
| **Debug mode** | Must be off in production so error pages reveal nothing. |
| **Store address** | The store address set on the server must match the address the store is served on, or links in emails will be wrong. |
| **Search engine** | Answers storefront search and category listings. Checked only while an external search engine such as Elasticsearch is in use. See [Search Engines](./search-engines.md). |
| **File storage** | Stores product images and other uploads. Checked only while **Amazon S3** or **Cloudflare R2** is chosen under [File Management](./file-management.md). |
| **Real-time notifications** | Pushes new notifications to the admin panel without a reload. Checked only when your developer has set them up. |
| **Exchange rates** | Keeps currency rates current. Checked only while **Scheduled Import** is on under [Exchange Rates](./exchange-rates-configurations.md) and the store has more than one currency. |
| **Product index** | Holds the prices the storefront lists products by. |

Most of these are fixed on the server, so pass the message on the card to your developer or hosting provider.

### You're notified of problems

You don't have to open this screen to find out about a problem. The store runs the checks in the background as admin users work in the admin panel, at most once every five minutes. When a check starts failing, admin users whose role has the **Configure** permission get a **System** notification in the bell, and the count beside **System Health** in the account menu goes up. When the check passes again, the notification is marked **Resolved**. See [Notifications](../getting-started/admin-panel.md#notifications).

## Differences in Bagisto 2.4

Bagisto 2.4 has no **About** screen.
