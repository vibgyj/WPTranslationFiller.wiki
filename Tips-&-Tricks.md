The different API's give sometimes different results back. This result could be wrong due to characters or part of translation is missing
To improve that behavior no extra code is needed, just aad entries in pretranslate and posttranslate fields.
## DeepL
* Pretranslate entries

  Use placeholders that are not translated by DeepL
* Postranslate entries

  Replace the placeholders after translation by API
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