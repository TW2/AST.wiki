## Command line

To work with others subtitles software, you can use command line.<br>
Make sure you have a working Python environment and libretranslate installed and working on your system.

Exemple of command line:
```
java -jar ast.jar "en>eo" "Good bye" result.txt
```
Wait for result.txt and read it to have a translation.

## Example with Aegisub

1/ Activate your environment ```env/Scripts/activate``` in Windows or ```env/bin/activate``` otherwise.<br>
2/ Launch LibreTranslate with ```libretranslate``` command.<br>
3/ If you don't have copy the script ([see here](https://github.com/TW2/AST/blob/master/translate_to.lua)) to its "autoload" folder then load it.<br>
4/ In your script, put for example ```ja>en``` or ```?en``` in the effect to have a translation using [ISO639](https://github.com/TW2/AST/blob/master/src/main/java/org/wingate/ast/util/Language.java) country code.<br>
5/ In your script, select the lines you want to translate.<br>
6/ In the Automation menu, select "Translate selected lines" option to launch the automatical process and wait.<br>
7/ If you have finished, then save and close Aegisub, type CTRL+C and the command ```deactivate``` in your Terminal.

Maybe you have something translated like this demo:

![AEG_001](https://github.com/TW2/AST/assets/1904953/656cd02b-743b-4524-8548-21783eb7f1a9)
