The different API's give sometimes different results back. This result could be wrong due to characters or part of translation is missing
To improve that behavior no extra code is needed, just aad entries in pretranslate and posttranslate fields.
## DeepL
* Pretranslate entries

  Use placeholders that are not translated by DeepL
  & if present in text can cause a problem -- add to pretranslate: <x> & ,<x>&</x>  <-this replaces a & with a blank before and after the char
* Postranslate entries
  
  Replace the placeholders after translation by API
  & if present in text and has been replaced -- add to posttranslate: <x>&</x>, &   <-put a space before and after &
  
## Google
* Pretranslate entries

    Use placeholders that are not translated by Google
* Postranslate entries

  Replace the placeholders after translation by API
## Microsoft
* Pretranslate entries

    Use placeholders that are not translated by Microsoft
* Postranslate entries

  Replace the placeholders after translation by API