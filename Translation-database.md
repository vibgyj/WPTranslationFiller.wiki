# ## Local translation database

WPTranslationFiller maintains its own translation database.
To reduce costs during translation, you can store standard translations locally.
If you encounter the same line the next time, it will be fetched from the local database.
This is visible if you are in the edit screen, by the label "Local"

The add-on makes use of the indexedDB storage to do that.
The lines are stored with the locale id, so basically you can translate multiple languages with it.
**Note** If you perform a clear cache, then this databases will be removed!!

## Import
If for some reason you need to reinstall the add-on, and need to rebuild the database, then you can import it.
To do this go into a project, and select "Import".
Wait for the end message, to make sure it is finished.

## Export
To make sure you do not loose the translation database, make a backup regularly.
This can be done, by opening a project and select the button "Export"
Wait for the end message, to make sure the export is finished.