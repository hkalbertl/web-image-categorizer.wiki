## FileLu setup
* After registered a FileLu account, navigate to the [account page](https://filelu.com/account/) and enable the Developer API Key as shown below. Copy the API key and configurate it in [options page](#wic-options).<br>![FileLu API Key](https://github.com/user-attachments/assets/fc7fe8eb-2842-409d-a2c0-5634791c5e4b)

## WIC installation
Download and install the signed .xpi from [release page](https://github.com/hkalbertl/web-image-categorizer/releases).
(TODO: Make it available on [official FireFox add-on site](https://addons.mozilla.org/))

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
* Fallback Image Format: In case the image cannot be downloaded in its original format, WIC will use alternative method to download image and save as above format.

## WIC naming templates
_Coming soon_