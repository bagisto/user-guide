# File Management

Uploaded files, such as product images, category banners and the logos in your settings, are stored on the server by default. If your store runs on more than one server, or you would rather keep files in object storage, you can store them in Amazon S3 or Cloudflare R2 instead. The **File Management** group has three screens, and every setting on them applies to the whole store.

## General

1. Go to **Configure >> File Management >> General**.
2. In **Settings**, choose the **Default Storage Driver**.
3. Click **Save Configuration**.

<ImagePopup src="/images/configure/file-management-general.png" alt="General screen of the File Management group with the Default Storage Driver field" />

**Default Storage Driver:** Where files uploaded from now on are saved and served from:

- **File (Local Storage)** – the server's own disk. This is the default.
- **Amazon S3** – an Amazon S3 bucket, or a bucket in any service that works with the S3 API. Set it up on the **Amazon S3** screen first.
- **Cloudflare R2** – a Cloudflare R2 bucket. Set it up on the **Cloudflare R2** screen first.

The **Storage** card on the [About](./about.md) screen shows which driver is in use.

If you choose **Amazon S3** or **Cloudflare R2** before its screen has every setting it needs, the screen warns that the driver's settings are incomplete, and uploads keep going to the server's own disk until they are complete. **Amazon S3** needs the **Access Key ID**, **Secret Access Key**, **Region** and **Bucket**, and **Cloudflare R2** the **Account ID**, **Access Key ID**, **Secret Access Key** and **Bucket**, entered on its screen or in the server's environment file.

### Files already uploaded do not move

Switching the driver changes where **new** uploads go. Files uploaded earlier stay where they were saved, but the store looks for them on the new storage, so copy them across, as described below, or they won't be found on the storefront.

### Copy existing files to Amazon S3 or Cloudflare R2

From Bagisto 2.5.1, the **General** screen can copy the files already on the server's disk onto Amazon S3 or Cloudflare R2.

1. Set up the [Amazon S3](#amazon-s3) or [Cloudflare R2](#cloudflare-r2) screen.
2. Go to **Configure >> File Management >> General**.
3. Choose that storage as the **Default Storage Driver**.
4. Click **Save Configuration**. **Sync Existing Files** appears below the driver, with the number of files not on that storage yet, or *Everything is on the configured storage*.
5. Click **Sync Existing Files**.

The message *Sync started. Files are being copied in the background.* appears. The copy skips files the storage already holds and leaves the originals on the server, so if it stops partway, click the button again to finish it. It runs through the queue, so a store that uses a queue needs its queue worker running; see [Scheduled Tasks](../getting-started/scheduled-tasks.md). For a large store, ask your developer to run the copy on the server instead, as the hint under the button suggests.

Until the copy finishes, files that haven't been copied yet can't be found on the storefront, so choose a quiet time to switch.

## Amazon S3

1. Go to **Configure >> File Management >> Amazon S3**.
2. In **Settings**, enter the details described in the table.
3. Click **Save Configuration**.

<ImagePopup src="/images/configure/file-management-s3.png" alt="Amazon S3 screen of the File Management group with placeholder credentials" />

| Setting | What it does |
|---|---|
| **Access Key ID** | The access key ID of the account the bucket belongs to. |
| **Secret Access Key** | The secret paired with the access key ID. |
| **Region** | The region the bucket was created in, such as `us-east-1`. |
| **Bucket** | The name of the bucket files are stored in. |
| **URL** | The address files are served from. Leave it empty to use the address the service provides. |
| **Endpoint** | Only needed for a service other than Amazon S3, such as a self-hosted one. Leave it empty for Amazon S3. |
| **Use Path Style Endpoint** | Turn it on for a self-hosted service that addresses buckets as a path rather than a subdomain. Off by default. |

These settings are used only while the **Default Storage Driver** is **Amazon S3**. A field left empty uses the value from the server's environment file, if there is one.

## Cloudflare R2

1. Go to **Configure >> File Management >> Cloudflare R2**.
2. In **Settings**, enter the details described in the table.
3. Click **Save Configuration**.

<ImagePopup src="/images/configure/file-management-r2.png" alt="Cloudflare R2 screen of the File Management group with placeholder credentials" />

| Setting | What it does |
|---|---|
| **Account ID** | The Cloudflare account the bucket belongs to. The address of R2 is built from it, so no endpoint is needed. |
| **Access Key ID** | The access key ID of an R2 API token. |
| **Secret Access Key** | The secret paired with the access key ID. |
| **Bucket** | The name of the R2 bucket files are stored in. |
| **Public URL** | The address files are served from, either the bucket's public address or a custom domain. An R2 bucket is private until you turn on public access or connect a custom domain in Cloudflare. Enter that address here, or files can't be reached. |

These settings are used only while the **Default Storage Driver** is **Cloudflare R2**. A field left empty uses the value from the server's environment file, if there is one.

## Differences in Bagisto 2.4

Bagisto 2.4 has no **File Management** group.
