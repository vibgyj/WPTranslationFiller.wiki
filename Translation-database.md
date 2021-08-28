# ## Local translation database

WPTranslationFiller maintains its own translation database.
To reduce costs during translation, you can store standard translations locally.
If you encounter the same line the next time, it will be fetched from the local database.
This is visible if you are in the edit screen, by the label "Local"

The add-on makes use of the indexedDB storage to do that.
The lines are stored with the locale id, so basically you can translate multiple languages with it.
**Note** If you perform a clear cache, then this databases will be removed!!

## Add translations into the database
You can add translations into the database, by going into the editor panel, and click "Add translation"
![image](https://user-images.githubusercontent.com/28138634/131224028-27ad3e59-36aa-479f-8479-71cfa437979a.png)
The record will then be added into the local database.
If you want to correct an existing record, then simply go to the original, translate it again, and correct the translation.
Then if the translation is correct, select the button "Add translation", it will modify the existing record with the new translation.

## Remove translation from the database
There is currently no function present to delete a record from within the add-on.
There is no reason to remove a record currently.
But if it is really necessary to remove a record, then please read the developer documentation of your browser.
It can be deleted via the development console.

## Import
If for some reason you need to reinstall the add-on, and need to rebuild the database, then you can import it.
To do this go into a project, and select "Import".
![image](https://user-images.githubusercontent.com/28138634/131223542-b714185e-2daf-4f23-a7f7-bb372bfc33a8.png)
Wait for the end message, to make sure it is finished.

## Export
To make sure you do not loose the translation database, make a backup regularly.
This can be done, by opening a project and select the button "Export"
Wait for the end message, to make sure the export is finished.