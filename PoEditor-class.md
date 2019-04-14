Provides interface for reading, editing and saving .po files and compiling to .mo files.

## Instantiating
`$editor = new \NMilosavljevic\PoEditor\PoEditor();`

***

# Public functions
### readFromPoFile
Reads translations from twig file
#### Parameters: filePath
#### Returns array of translations read from PO file. 
#### Saves translations in $editor->translations. If $editor->translations is not empty, read translations are merged with already existing translations.
#### Throws exceptions if file path is not valid
`$translations = $editor->readFromPoFile("App\Locale\en\translations.po")`;
***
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

```php
$twigTranslations = $editor->fromTwigFile([
            'parser' => 'raw',
            'functions' => ['__' => 'gettext'],
            'directories' => [sprintf('App/Template/']]);
```
