# How to install Wordpress Translation Filler Chrome Extension?

# Method 1
1. Copy ./src folder or get chrome-extension.zip from the release and extract to a folder.
2. Open Chrome extensions and enable 'Developer mode'.
3. Then use 'Load Unpacked' button and point to the folder.
4. Go to extension details and open 'Extension options'.
5. Fill in 'Google API Key' and 'Destination Language'.
6. Select 'Locale Glossary' csv file to use for glossary validation.
7. Save the options and you're all set.
8. Pin the extension to the tool bar for easy access.
9. Now go to https://translate.wordpress.org/ and you should see 'Translate' button in the extension.
10. Click 'Translate' button and all the strings in the page will be translated.
11. Review the translation and save.

Video guide: https://youtu.be/62kumOG_ktI

# Method 2
1. Goto the Chrome store and download the extension via link below
2. https://chrome.google.com/webstore/detail/wordpress-translation-fil/jpkhdloebckgcnealfnkpkafpmhkmphj?hl=nl
3. Install the addon and set the parameters as shown above

# How to generate Google API Key?

1. Login to https://console.cloud.google.com/.
2. Create a project if needed.
3. Create billing account if needed.
4. Link billing account to project.
5. Go to 'APIs & Services' (make sure the desired project is selected on top).
6. Select 'Library' and search for 'Cloud Translation API' and enable it.
7. Select 'Credentials' and create 'API key'.
8. That's it, copy the key and use it in the Chrome extension settings.

Video guide: https://youtu.be/KAQCRHJTbP0

# How to generate Deepl API Key?

1. Login to https://www.deepl.com/docs-api/accessing-the-api/
2. If you do not have an account, then you need to create one
3. Use dropdown under your name, and open "account"
4. If you do not have a package activated, then choose one to activate "Free" or "Pro"
5. After your plan has been activated you will receive a API key

# How to generate Microsoft API key?

1. Login to https://azure.microsoft.com/
2. If you do not have an account create one, you can choose between 'free'and 'paid'
3. Then if you are logged in, select 'portal'
4. select cognitive service
5. Select create
6. Search for 'Translator'
7. Select it, and select 'create'
8. Select your plan
9. Then the best option is to NOT select a region
10. Then select "Review and create'
11. After creation, select 'key'and 'endpoint' (currently only global is supported)
12. This is the 'Endpoint' used for translation https://api.cognitive.microsofttranslator.com/
13. After that you can copy and paste the key into WordPress Translation Filler 