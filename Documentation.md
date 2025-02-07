## FileLu setup
* After registered a FileLu account, navigate to the [account page](https://filelu.com/account/) and enable the Developer API Key as shown below. Copy the API key and use it in next step.
* ![image](https://github.com/user-attachments/assets/fc7fe8eb-2842-409d-a2c0-5634791c5e4b)

## Add-on installation
Download and install the signed .xpi from project release page.
(TODO: Make it available on [official FireFox add-on site](https://addons.mozilla.org/))

## Add-on setup
* After installation, WIC button is available in extensions
* ![image](https://github.com/user-attachments/assets/5b370e30-1caf-49c9-9001-5d1ac59e9190)
* Click on the WIC button and select Options
* ![image](https://github.com/user-attachments/assets/6513309c-2c95-4cf2-9b5f-28665d1eb4e0)

## Add-on options
* FileLu API Key: The API Key available in FileLu account page when enabled
* Naming Templates: A list of target URL with destination directory / file name mapping. See below section for more.
* Use of sidebar: Default disabled, image will be saved to FileLu directly. If enabled, a sidebar will be shown to allow user to edit the destination directory / file name before saving to FileLu.
* Notifications: When sidebar is disabled, WIC will use notifications to let user know the saving progress and result. This option is not available when sidebar is enabled due to saving progress will be shown directly on sidebar.
* Fallback Image Format: In case the image cannot be downloaded in its original format, WIC will use alternative method to download image and save as above format.