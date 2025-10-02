## Storage Providers

### FileLu S5 Object Storage API
* After registered a FileLu account, navigate to the [account page](https://filelu.com/account/) and enable the **FileLu S5 Object Storage** and use the Access and Secret keys for WIC.<br>![FileLu S5 Object Storage](https://github.com/user-attachments/assets/2d3238b8-c0b9-4aa2-b7ff-fc87ee7ce883)

### FileLu Developer API
* Alternatively, you can enable the Developer API Key as shown below. Copy the **API key** and configurate it in [options page](#wic-options).<br>![FileLu API Key](https://github.com/user-attachments/assets/fc7fe8eb-2842-409d-a2c0-5634791c5e4b)

### Other AWS S3 Compatible Providers

Several AWS S3–compatible storage providers can work with WIC. To connect, you generally need:

* **Host name** – the domain name of your storage service.  
* **Access ID** – the ID used for authentication.  
* **Secret Key** – the secret key corresponding to the Access ID.  
* **Region** – optional for some providers.

> **Note**: See the [Connection Methods](Connection-Methods) page for guidance on selecting the most suitable option for WIC.

## WIC initial setup
* After installation, WIC button is available in [FireFox extensions button](https://support.mozilla.org/en-US/kb/extensions-button).<br>![WIC Popup](https://github.com/user-attachments/assets/5b370e30-1caf-49c9-9001-5d1ac59e9190)
* Click on the WIC button and select Options, which will describe in [next section](#wic-options).<br>![WIC Popup Menu](https://github.com/user-attachments/assets/6513309c-2c95-4cf2-9b5f-28665d1eb4e0)

## WIC options
![WIC Options Page](https://github.com/user-attachments/assets/f95efbab-5e07-4781-875b-9917d0539ec2)
* Storage Providers
  * FileLu S5 (v0.3.0)
    * The FileLu S5 Object Storage Access and Secret Keys available on the FileLu account page when enabled.
  * FileLu Developer API
    * The Developer API Key available on the FileLu account page when enabled.
  * AWS S3 Compatible (v0.3.1)
    * Apply the Access ID and Secret Key from any AWS S3 compatible storage provider.
* Naming Templates
  * A list of target URLs with destination directory/file name mappings. See the [section below](#wic-naming-templates) for more details.
* Use of Sidebar
  * By default, this is disabled, and images will be saved to FileLu directly based on the [naming templates](#wic-naming-templates).
  * If enabled, a [sidebar](#sidebar) will be displayed, allowing users to edit the destination directory/file name before saving to FileLu. The default directory/file name shown in the sidebar is also based on the [naming templates](#wic-naming-templates).
* Notifications
  * When the sidebar is disabled, WIC will use notifications to inform users about the saving progress and result.
  * Multiple notification levels can be selected.
  * This option is unavailable when the sidebar is enabled, as the saving progress/results will be displayed directly in the sidebar.
* Fallback Image Format
  * If an image cannot be downloaded in its original format, WIC will use an [alternative method](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/crossOrigin#anonymous) to download and save it in the specified format.

## WIC naming templates
![naming-template](https://github.com/user-attachments/assets/6b3c109f-9867-4220-b66e-77e180c36d26)

Users can define multiple naming templates based on target website URLs. When a template matches, the specified destination directory and file name will be used. You can use the test button at the end of each input box to test your patterns.
* URL Pattern
  * The URL search pattern for matching web pages. The wildcard character `*` can be used.
* Destination Directory Path
  * The full path to the directory on FileLu where the target image will be saved. [WIC parameters](#wic-parameters) are supported. The path must start with the `/` character.
  * Leave blank to save files to the [fallback directory](#wic-fallback-location).
* File Name
  * The image file name template without the file extension. [WIC parameters](#wic-parameters) are supported.
  * Leave blank to use [fallback file name](#wic-fallback-location).
* Description (v0.3.4)
  * For FileLu S5 / AWS S3 only, an optional text saved as S3 meta data with the key `x-amz-meta-description`. [WIC parameters](#wic-parameters) are supported.
  * The saved description can be viewed with any tool that supports S3 metadata. For example, using the AWS CLI:<br>![WIC Options Page](https://github.com/user-attachments/assets/d7bedab0-c95e-4e39-858c-a28aff8ec5cf)

## WIC parameters
WIC parameters are special text wrapped in curly braces `{}` that will be substituted during the image-saving process.<br>
Let's take the following URL as an example: `https://www.example.com/gallery/album1/photo?id=1234&sort=name`<br>
Assume the save action is triggered on `2024-12-31` at `23:59:58`.
* {host}
  * The hostname of the page containing the target image.
  * Example: `www.example.com`
* {title}
  * The title of the page containing the target image.
* {now}
  * The current date/time when the save action is triggered.
  * Format: `YYYYMMDDMMHHmmss`
  * Example: `20241231235958`
  * To customize the format, use {now-???} (see below)
* {today}
  * The current date when the save action is triggered.
  * Format: `YYYYMMDD`
  * Example: `20241231`
  * To customize the format, use {now-???} (see below)
* {url}
  * Available for Description only. The full URL that contain target image.
* {now-???}
  * The current date/time in your preferred format. Replace `???` with a supported format as specified in the [day.js documentation](https://day.js.org/docs/en/display/format). For example:
    * {now-YYMMDD}: `241231`
    * {now-HHMMss}: `235958`
    * {now-DDHHmma}: `312359pm`
* {path-???}
  * Extracts a subdirectory name from the page URL. Replace `???` with the position (starting from `1`). For example:
    * {path-1}: `gallery`
    * {path-2}: `album1`
    * {path-3}: `photo`
    * {path-9}: _(Does not exist; WIC will save to the [fallback location](#wic-fallback-location).)_
* {query-???}
  * Extracts a query string parameter from the URL. Replace `???` with the exact parameter name. For example:
    * {query-id}: `1234`
    * {query-sort}: `name`
    * {query-foobar}: _(Does not exist; WIC will save to the [fallback location](#wic-fallback-location).)_

## WIC fallback location
When an error occurred when applying template matching, such as missing target query string parameter, WIC will save the image to the fallback location:
* Directory: /WebImageCategorizer/{host}
* File Name: {now}

If you preferred to use another location as fallback, you can add an entry at the bottom of [naming templates](#wic-naming-templates) that using `https://*` as URL Pattern with the Directory / File Name that fit for you. Here is an example:
![wic-sidebar](https://github.com/user-attachments/assets/f5632941-f425-43c7-9af1-5f939ae42ffa)

## Sidebar
![wic-sidebar](https://github.com/user-attachments/assets/6e67309a-a0f8-4e9d-ae5f-6b2fc5641a52)
While the WIC facilitates image uploads with just two clicks, users have the option to enable the sidebar. This feature allows for adjustments to details such as the directory path and file name immediately prior to uploading to FileLu.

## Encryption
As of version 0.2.0, the WIC supports client-side encryption utilizing the [WCipher](https://github.com/hkalbertl/wcipher) library. Users may define their own encryption password within the [options page](#wic-options). Following this, they can enable the `Use client-side encryption` option in the [sidebar](#sidebar) and press the "Save" button to upload the encrypted image. If the sidebar is disabled, users may select the `Use client-side encryption when available` option within each [naming template](#wic-naming-templates).

## Decryption
The encrypted images are uploaded to FileLu with a `.enc` file extension. These files are secured using a user-provided password. To view the original images, users may consider the following methods:
* Easy: Utilize [GalleryLu](https://github.com/hkalbertl/gallerylu) to view encrypted images.
* Medium: Download the encrypted images using one of FileLu's various download options, such as FTP, [WebDAV](https://filelu.com/pages/cloud-drive/), or directly from their website, and use the [wcipher-cli](https://github.com/hkalbertl/wcipher-cli) command line tool for decryption.
* Hard: Develop a custom tool that employs the [WCipher](https://github.com/hkalbertl/wcipher) library for decryption.