# Basic code

Before you start: Make sure your server is correctly configured and that prerequisites are met

To be able to use QA Framework (specifically the data model and the core library) you will need to add the following include at the beginning of your page 

**require_once("PATH_TO_FILE/global.settings.php");**

The next step is to call this function which will reload all data models in memory if they are not loaded

$lang = "AR"; // AR or EN

**loadModels("", $lang);**

Please note that this will take around 1 minute and requires much memory, if you don't need the whole data model you may reuse code fragments from QA instead


# Tutorial #1 - Reading verses from the Quran

`require_once("PATH_TO_FILE/global.settings.php");`

`$lang = "AR";`

`loadModels("", $lang);`


`$QURAN_TEXT = getModelEntryFromMemory($lang, "MODEL_CORE", "QURAN_TEXT", "");`

`preprint_r($QURAN_TEXT[1][1]);`