To install MorphMan download the latest .zip archive from the [here](https://github.com/kaegi/MorphMan/releases)
and extract all files to your _Documents/Anki/addons_. Your folder structure should look like this:

-   _Documents/Anki/addons/morph.py_
-   _Documents/Anki/addons/morph/*.py_

This plugin works for following languages:
-   Every language that uses spaces to separate its words (English, Russian, Spanish, etc.).
-   Chinese. MorphMan includes [Jieba](https://github.com/fxsjy/jieba) internally, nothing needs to be installed.
-   Japanese. In this case you will additionally need to install the _[Japanese Support](https://ankiweb.net/shared/info/3918629684)_ plugin in Anki.
-   More languages can be easily added if that is requested and morpheme-splitting-tools are available for it.

After restarting Anki you should see an entry called _morphman_ under _Tools -> Add-ons_. You will find some tips on the [[Usage|Usage]] page.

### Japanese cards on a 64-bit-only Linux distribution
The Japanese Support plugin does not work on 64-bit-only Linux distributions. You will have to install mecab (tool to split japanese sentences into its morphemes) and its dictionary.

Installation...

-   ...on Arch Linux: [`mecab-ipadic`](https://aur.archlinux.org/packages/mecab-ipadic/) from AUR
-   ...on Ubuntu (probably unnecessary for current versions): see [here](https://gist.github.com/YoshihitoAso/9048005) (untested)
-   ...from source (if your japanese is good): [`mecab source`](https://taku910.github.io/mecab/).
