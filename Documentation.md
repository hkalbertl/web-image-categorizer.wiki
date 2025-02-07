## FileLu setup
* After registered a FileLu account, navigate to the [account page](https://filelu.com/account/) and enable the Developer API Key as shown below. Copy the API key and configurate it in [options page](#wic-options).<br>![FileLu API Key](https://github.com/user-attachments/assets/fc7fe8eb-2842-409d-a2c0-5634791c5e4b)

## WIC initial setup
* After installation, WIC button is available in [FireFox extensions button](https://support.mozilla.org/en-US/kb/extensions-button).<br>![WIC Popup](https://github.com/user-attachments/assets/5b370e30-1caf-49c9-9001-5d1ac59e9190)
* Click on the WIC button and select Options, which will describe in [next section](#wic-options).<br>![WIC Popup Menu](https://github.com/user-attachments/assets/6513309c-2c95-4cf2-9b5f-28665d1eb4e0)

## WIC options
![WIC Options Page](https://github.com/user-attachments/assets/847d2a9a-3624-42a9-9a9e-f59122c2d930)
* FileLu API Key: The API Key available in FileLu account page when enabled
* Naming Templates: A list of target URL with destination directory / file name mapping. See [below section](#wic-naming-templates) for more.
* Use of sidebar:
  * Default disabled, image will be saved to FileLu directly based on above Naming Templates.
  * If enabled, a sidebar will be shown to allow user to edit the destination directory / file name before saving to FileLu. The default directory / file name shown is sidebar is also based on above Naming Templates.
* Notifications: When sidebar is disabled, WIC will use notifications to let user know the saving progress and result. Multiple levels of notification can be chosen.
  * This option is not available when sidebar is enabled due to saving progress / results will be shown directly on sidebar.
* Fallback Image Format: In case the image cannot be downloaded in its original format, WIC will use [alternative method](https://developer.mozilla.org/en-US/docs/Web/API/HTMLImageElement/crossOrigin#anonymous) to download image and save as above format.

## WIC naming templates
![naming-template](https://github.com/user-attachments/assets/40f100e2-6444-428d-a7af-365ff67d89a7)

User can define multiple naming templates based on target websites' URL. When a template is matched, the destination directory and file name will be used.
* URL Pattern: The URL search pattern for matching web pages. Wildcard character * can be used.
* Destination Directory Path: Full path to the directory on FileLu for saving target image. [WIC parameters](#wic-parameters) supported. The path must start with the "/" character.
* File Name: The image file name template without extension name. [WIC parameters](#wic-parameters) supported.

## WIC parameters
The special text wrapped by curly braces that will be substituted during image saving.<br>
Let's take `https://www.example.com/gallery/album1/photo?id=1234&sort=name` as the example and assumed the save action triggered at `2024-12-31 23:59:58`.
* {host}
  * The host name of the page that containing target image. Which is `www.example.com` in above example.
* {title}
  * The title of the page that containing target image.
* {now}
  * The current date/time of triggering save action. The format is `YYYYMMDDMMHHmmss`. Please use {now-???} to customize your preferred format.
* {today}
  * The current date of triggering save action. The format is `YYYYMMDD`. Please use {now-???} to customize your preferred format.
* {now-???}
  * The current date/time of triggering save action in your preferred format. Replace the ??? with a supported format as mentioned on [day.js documentation](https://day.js.org/docs/en/display/format). Here are some more example:
    * {now-YYMMDD}: 241231
    * {now-HHMMss}: 235958
    * {now-DDHHmma}: 312359pm
* {path-???}
  * The sub-directory name of the page that containing target image. Replace the ??? with the position (start with 1) in URL. For example:
    * {path-1}: gallery
    * {path-2}: photo
    * {path-9}: (does not exist and WIC will save to [fallback location](#wic-fallback-location))
* {query-???}
  * The query string parameter of the page that containing target image. Replace the ??? with the name exact name of parameter. For example:
    * {query-id}: 1234
    * {query-sort}: name
    * {query-ref}: (does not exist and WIC will save to [fallback location](#wic-fallback-location))

## WIC Fallback Location
When error occurred when applying template matching, such as missing query string parameter, WIC will save the image to fallback location:
* Directory: /WebImageCategorizer/{host}
* File Name: {now}