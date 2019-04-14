Provides interface for reading, editing and saving .po files and compiling to .mo files.

## Instantiating
`$editor = new \NMilosavljevic\PoEditor\PoEditor();`

***

# Public functions
### getEditorHTML
#### Parameters:
##### poFilePath [optional] - path to the po file which holds existing translations
##### translations [optional] - array of translations which should be translated
#### Returns HTML code of the editor
If parameters are not provided, translations to be translated are read from $editor->translations
```php
//generate translation keys from twig file
$editor = new \NMilosavljevic\PoEditor\PoEditor();
$editor->fromTwigFile([
            'parser' => 'raw',
            'functions' => ['__' => 'gettext'],
            'directories' => [sprintf('%s/Template/Default', $portalPath)]]);
//generate translation keys from php file
$editor->fromPHPCodeFile([
            'functions' => ['__' => 'gettext'],
            'directories' => [sprintf('%s/Helper', $
//read po file and checks if there are translations for keys generated from twig and php files
$editor->readFromPOFile($poFilePath);
//get editor html from $editor->translations
$html = $editor->getEditorHTML();
//render html in the framework of your choice here
```

### saveFromEditor
After editor is submited it will send POST request to the same url which was used to display editor along with translations object as data.
#### Parameters:
##### directory: path where .mo and .po files should be saved
##### translationsDTO - translations object which was submitted trought POST request
##### filename [optional] - name of the .po and .mo file. Defaults to translations
##### language [optional] - language of the translations
#### Returns boolean
```php
//retrieve post parameters - translationsDTO into $translationsDTO
$editor = new \NMilosavljevic\PoEditor\PoEditor();
$editor->saveFromEditor('App/Locale/en/,$translationsDTO,'messages','en');
```


### readFromPoFile
Reads translations from twig file
#### Parameters: filePath
#### Returns array of translations read from PO file. 
#### Saves translations in $editor->translations. If $editor->translations is not empty, read translations are merged with already existing translations.
#### Throws exceptions if file path is not valid
`$translations = $editor->readFromPoFile("App\Locale\en\translations.po")`;
***
### saveTranslationFiles
#### Parameters:
##### directory - path to the directory where .po and .mo files should be saved
##### translations - translations which should be exported. If not passed, $editor->translations will be used
##### language - language of the translations
##### filename - name of the po and mo files. Defaults to 'translations';
#### Returns boolean
```php
   $editor->saveTranslationFiles('App/Locale/en/',null,'translations','en');
```
## Generating translations keywords from code files
#### Following function accepts array of options as arguments.
#### Returns array of translation keywords. If $editor->translations is not empty, results are merged.
### Expected values
#### 'file' - single code file in which translation function is called
#### 'functions' - map representing translations function names and their respective functions in gettext library
#### 'directories' - array of directories in which code files are situated. Directories are recursively searched for code files
#### 'raw' - true or false - defines which type of extractor is used to generate translation keywords from code files
#### example: 
```php
$options = [
            'parser' => 'raw',
            'functions' => ['__' => 'gettext'],
            'directories' => [
                              'App/Template/AboutUs',
                              'App/Template/Home'
                             ]
            ];
```

### fromTwigFile
Generate translations from single or multiple twig files
```php
$twigTranslations = $editor->fromTwigFile([
            'functions' => ['trans' => 'gettext'],
            'directories' => [sprintf('App/Template/']]);
```
#### If twig is using custom function to translate strings

```twig
	<h3><strong>{{ __("who_are_we") }}</strong></h3>
```

```php
$twigTranslations = $editor->fromTwigFile([
            'parser' => 'raw',
            'functions' => ['__' => 'gettext'],
            'directories' => [sprintf('App/Template/']]);
```
### fromPHPCodeFile
```php
<h3> <?php echo translate('title')?> </h3>
```

```php
 $phpTranslations = $editor->fromPHPCodeFile([
            'functions' => ['translate' => 'gettext'],
            'directories' => [sprintf('%s/Helper', $portalPath)]]);
```