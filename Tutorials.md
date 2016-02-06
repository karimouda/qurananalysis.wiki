#Tutorials

## Basic code

Before you start: Make sure your server is correctly configured and that prerequisites are met

To be able to use QA Framework (specifically the data model and the core library) you will need to add the following include at the beginning of your page 

`**require_once("PATH_TO_FILE/global.settings.php");**`

The next step is to call this function which will reload all data models in memory if they are not loaded

`$lang = "AR"; // AR or EN`

`**loadModels("", $lang);**`

Please note that this will take around 1 minute and requires much memory, if you don't need the whole data model you may reuse code fragments from QA instead




## Tutorial #1 - Printing verses from the Quran
The code below will print the second verse in the second chapter in the Quran

> `require_once("PATH_TO_FILE/global.settings.php");`

> `$lang = "AR";`

> `loadModels("", $lang);`


> `$QURAN_TEXT = getModelEntryFromMemory($lang, "MODEL_CORE", "QURAN_TEXT", "");`

> `preprint_r($QURAN_TEXT[1][1]);`

**Output**: ذلك الكتاب لا ريب ۛ فيه ۛ هدى للمتقين

> Note: for other model names/key to use for the function above, please read "Appendix E - Data Models" in the [Thesis](https://www.researchgate.net/publication/282648776_QuranAnalysis_A_Semantic_Search_and_Intelligence_System_for_the_Quran)




## Tutorial #2 - Reading QAC (Quranic Arabic Corpus) Data Model
The code below will print QAC information for the first word in the second verse in the second chapter in the Quran

> `require_once("PATH_TO_FILE/global.settings.php");`

> `$lang = "AR";`

> `loadModels("", $lang);`


> `$location = "1:1:1";`

> `$qacMasterTableEntry = getModelEntryFromMemory("AR","MODEL_QAC","QAC_MASTERTABLE",$location);`

> `preprint_r($qacMasterTableEntry);`

**Output**
> `Array`
> `(`
>     `[0] => Array`
>         `(`
>             `[FORM_EN] => bi`
>             `[FORM_AR] => بِ`
>             `[TAG] => P`
>             `[SEGMENT_INDEX] => 1`
>             `[FEATURES] => Array`
>                 `(`
>                     `[PREFIX] => -1`
>                     `[bi+] => -1`
>                 `)`

>         `)`

>     `[1] => Array`
>         `(`
>             `[FORM_EN] => somi`
>             `[FORM_AR] => سْمِ`
>             `[TAG] => N`
>             `[SEGMENT_INDEX] => 2`
>             `[FEATURES] => Array`
>                 `(`
>                     `[STEM] => -1`
>                     `[POS] => N`
>                     `[LEM] => ٱسْم`
>                     `[ROOT] => سمو`
>                     `[M] => -1`
>                     `[GEN] => -1`
>                 `)`

>         `)`

> `)`



## Tutorial #3 - Retrieving QA Ontology Concepts

The code below will print the entry of the first concept from QA ontology data model

> please note that you read any other memory model by passing a RegExp expression as a parameter to getAPCIterator, also you can choose specific ceoncept by using a name in the parameter below instead of ".\*"

    require_once("PATH_TO_FILE/global.settings.php");

    $lang = "AR";

    loadModels("", $lang);

    $qaOntologyConceptsIterator = getAPCIterator("ALL\/MODEL_QA_ONTOLOGY\/CONCEPTS\/.*");


     foreach($qaOntologyConceptsIterator as $conceptsCursor )

     {

     	$conceptNameID = getEntryKeyFromAPCKey($conceptsCursor['key']);


     	$conceptArr = $conceptsCursor['value'];


    	$conceptLabelAR = $conceptArr['label_ar'];

     	$conceptLabelEN = $conceptArr['label_en'];

     	$conceptFrequency = $conceptArr['frequency'];

     	$conceptWeight = $conceptArr['weight'];

     	

     	preprint_r($conceptArr);

     	

     	break;//only one concept

     }

**Output**

    [type] => instance
    [label_ar] => حملة العرش من الملائكة
    [label_en] => those who carry the throne of allah among the angels
    [frequency] => 
    [weight] => 
    [pos] => 
    [transliteration] => 
    [lemma] => 
    [root] => 
    [meaning_wordnet_en] => 
    [meaning_wordnet_translated_ar] => 
    [dbpedia_link] => 
    [wikipedia_link] => 
    [image_url] => 
    [long_description_en] => 
    [long_description_ar] => 
    [is_qurana_ngram_concept] => 1




## Tutorial #4 - Retrieving Wordnet Entries
The code retrieve a wordnet entry for a specific word

    require_once("PATH_TO_FILE/global.settings.php");

    $lang = "AR";

    loadModels("", $lang);


    // get all information about "Egypt" from wordnet
    $wordNetEntry = getWordnetEntryByWordString("egypt");

    preprint_r($wordNetEntry);


**Output**

    Array
    (
        [SYNONYMS] => Array
        (
            [noun] => Array
                (
                    [0] => Egyptian Empire
                    [1] => Egypt
                    [3] => Arab Republic of Egypt
                    [4] => United Arab Republic
                )
        )

    [SEMANTIC_TYPES] => Array
        (
            [noun] => Array
                (
                    [0] => Location
                    [1] => Location
                )

        )

    [RELATIONSHIPS] => Array
        (
            [noun] => Array
                (
                    [0] => Array
                        (
                            [RELATION] => Instance Hypernym
                            [WORDS] => Array
                                (
                                    [African country] => 1
                                    [African nation] => 1
                                )

                            [SEMANTIC_CATEGORY_ID] => 15
                            [GLOSSARY] =>  any one of the countries occupying the African continent  

                        )
.
.
.

The code below will print all words in Wordnet

    // print all words in wordnet
    preprint_r(array_keys($MODEL_WORDNET['INDEX']));

