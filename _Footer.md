require_once("PATH_TO_FILE/global.settings.php");

$lang = "AR";

loadModels("", $lang);


$QURAN_TEXT = getModelEntryFromMemory($lang, "MODEL_CORE", "QURAN_TEXT", "");

preprint_r($QURAN_TEXT[1][1]);