# How to install Wordpress Translation Filler Chrome Extension?

1. Copy ./src folder or get chrome-extension.zip from the release and extract to a folder.
1. Open Chrome extensions and enable 'Developer mode'.
1. Then use 'Load Unpacked' button and point to the folder.
1. Go to extension details and open 'Extension options'.
1. Fill in 'Google API Key' and 'Destination Language'.
1. Select 'Locale Glossary' csv file to use for glossary validation.
1. Save the options and you're all set.
1. Pin the extension to the tool bar for easy access.
1. Now go to https://translate.wordpress.org/ and you should see 'Translate' button in the extension.
1. Click 'Translate' button and all the strings in the page will be translated.
1. Review the translation and save.

Video guide: https://youtu.be/62kumOG_ktI

# How to generate Google API Key?

1. Login to https://console.cloud.google.com/.
1. Create a project if needed.
1. Create billing account if needed.
1. Link billing account to project.
1. Go to 'APIs & Services' (make sure the desired project is selected on top).
1. Select 'Library' and search for 'Cloud Translation API' and enable it.
1. Select 'Credentials' and create 'API key'.
1. That's it, copy the key and use it in the Chrome extension settings.

Video guide: https://youtu.be/cU4N4_a9DXw