The different API's give sometimes different results back. This result could be wrong due to characters or part of translation is missing
To improve that behavior no extra code is needed, just add entries in pretranslate and posttranslate fields.
## DeepL
* Pretranslate entries
  Use placeholders that are not translated by DeepL
  -- add to pretranslate: "<x> & ,<x>&</x>"  <-this replaces a & with a blank before and after the char do not add the quotes!!
* Postranslate entries
  Replace the placeholders after translation by API
  -- add to posttranslate: "<x>&</x>, & "  <-put a space before and after & and do not add the quotes!!
  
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

## OpenAI
* Pretranslate entries
-- add to pretranslate: ' & ,{ & }'   <- do not use "'" within pretranslate it is just to make clear that blanks are present
    Use placeholders that are not translated by Microsoft
* Postranslate entries
-- add to pretranslate: '{ & }, & '
-- to remove "Sorry", "Oeps" within the sentence by nothing, just add this into PostTranslate 

Oeps& #44; de,De<br>
Sorry& #44; je,Je<br>
Sorry& #44; jij,Je<br>
Sorry& #44; die,Die<br>
Sorry& #44; dit,Dit<br>
Sorry& #44; het,Het<br>

De words after the ";" need to be replaced as well, otherwise the sentence is incorrect.<>
### Important the blank between & and #44 needs to be removed within  the table

** Formal handling

Some locales also have a formal variant.
Both DeepL and OpenAI will translate those originals into a Formal tone.
The URL from translate.wordpress.org has the "formal" part in it. So the addon can determine to send the parameter to the API.
However if you want to use the suggestions which are informal, you need to alter those manually, if there was no function to do that.
But the latest version contains a function to replace informal verbs or formal verbs.
Below a list how to do that for Dutch locale nl_NL<br>
##form:You,Je,U<br>
##form:you,je,u<br>
##form:Your,Je,Uw<br>
##form:yours,jou,u<br>
##form:your,je,uw<br>
##form:You've,Je,U<br>
##form:you've,je,u<br>
##form:You're,Je,U<br>
##form:You’re,Je,U<br>
##form:you’re,je,u<br>
##form:you're,je,u<br>
##form:You'd,Je,U<br>
##form:you'd,je,u<br>
##form:You'll,Je,U<br>
##form:You’ll,Je U<br>
##form:you’ll,u<br>
##form:you'll,je,u<br>
##form: aan u , aan uw <br>
##form:kan u ,kunt u <br>
##form:klik u ,klikt u <br>
##form:kun uw ,kunt u <br>
##form:kun u ,kunt u <br>
##form:om je ,om uw <br>
##form:op u site,op uw site<br>
##form:van u ,van uw <br>
##form:Please,alstublieft<br>
##form: uw uw, u uw<br>
##form:U hebt ,U heeft <br>
##form:U kunt u ,U kunt uw <br>
##form: u u , u uw <br>
##form: u wil , u wilt <br>
##form:voordat uw ,voordat u <br>
##form:voor u ,voor uw <br>
##form:want uw kunt ,want u kunt <br>
##form:wil u,wilt u<br>
##form:Wil u,Wilt u<br>
##form:zullen u ,zullen uw <br>
##form:zul u ,zult u <br><br>

If you have default suggestions it misses the "Please" word. But the original does contain it, so we can use it to add it into the translation
So there is a function which will convert "Please" into the translation, and puts it standard after the first word in the sentence
The first lines containing "You", "Your" etc need to be on top of the list

## Default
The other way around also works, for that you need the list below<br>
##def:Als u,Als je<br>
##def: alsjeblieft, <br>
##def: alstublieft, <br>
##def:a.u.b.,<br>
##def:Ben je zeker,Weet je zeker<br>
##def:dient je,dien je<br>
##def:Uw ,Je <br>
##def:uw ,je <br>
##def: U , Je <br>
##def: u , je <br>
##def: uw , je , uw , je <br>
##def: Je Uw , jij je <br>
##def: je heeft , je hebt <br>
##def: jij , je <br>
##def:Jouw,Je<br>
##def:jouw,je,je<br>
##def: jouwzelf , jezelf <br>
##def: jou , je <br>
##def:gaat je ,ga je <br>
##def: gebruikt je , gebruik je <br>
##def:Heeft je,Heb je<br>
##def:hoeft je,hoef je<br>
##def:Je heeft,Je hebt<br>
##def:je heeft,je hebt<br>
##def:klikt je,klik je<br>
##def:krijgt je,krijg je<br>
##def:logt je,log je<br>
##def:Kunt je,Kun je<br>
##def:kunt je ,kun je <br>
##def:Je kun ,Je kunt <br>
##def:leest je,lees je<br>
##def:navigeert je,navigeer je<br>
##def:slaat je,sla je<br>
##def:wilt ,wil <br>
##def:voegt je,voeg je<br>
##def:werkt je,werk je<br>
##def:ziet je,zie je<br>
##def:zoekt je,zoek je<br>
##def:U heeft,Je hebt<br>
##def:U ,Je <br>
##def:Uw ,Je <br><br>

 