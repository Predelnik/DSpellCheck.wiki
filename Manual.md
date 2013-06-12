# __DSpellCheck__ (Notepad++ Plugin) Quick Manual

##### Table of Contents
1. [Intro](#Intro)
2. [Short description of basic functionality](#Short_Desc)
3. [More Elaborate Description](#Long_Desc)
    1. [Plugin Menu](#Plugin_Menu)
    2. [Settings Dialog](#Settings_Dialog)
        1. [Page _"Simple"_](#Simple_Page)
        2. [Page _"Advanced"_](#Advanced_Page)
    3. [Select Multiple Languages Dialog ](#Select_Multiple_Languages_Dialog)

## <a name="Intro"/> 1. Intro

First things first, __DSpellCheck__ was started as the project which should have eventually become decent spell-checking plugin for great text and code editor Notepad++. Was that goal reached or not is left for you to decide in the end, but anyway almost all stuff that I wanted to include in this plugin was eventually included, so I feel pretty content about it.
	Why spell-checking for Notepad++ is useful? That question arises all the time and the people who asking it of course encouraging to use different programs for spell-checking but I believe that first point is that it's totally depends on user point of view (I guess not everyone is very eager to use programs such as _Microsoft Office+, _OpenOffice_ or _LibreOffice_ for editing simple txt files). But there is more to that of course, I guess even if not everyone uses _Notepad++_ as C++ editor but at least for HTML, TeX, PHP, and other languages where you do not use some kind of IDE every time, you can consider Notepad++ as one of the best editors, and of course typed text in such files still needs to be checked. I mean in TeX is almost everything is text but still there are some keyword which should be skipped ('cause they are not English words all the time and while doing spell-checking for other language it is even more important), in C++ you probably want to check only string constants and comments. And basically all of stuff like that is the possibility I've tried to put inside this plugin, which I believe makes it pretty much useful for majority of Notepad++ users.

_All the hotkeys described here could be change through standard Notepad++ means._

##  <a name="Short_Desc"/>2. Short description of basic functionality
Plugin works like most of spell-checking plugins these days, it just underlines every word which misspelled or seems to be misspelled from speller point of view. When you see that the word is being underlined you can put your mouse cursor over this word and then little red box will appear under it, which you can click and context menu with some suggestions for misspelled word plus two standard options (Add to user dictionary, Ignore for Current Session):

![Example of basic plugin usage](Basic.gif)

If visibility of this box bothers you, don't worry it will disappear almost on every action that you will be doing except moving mouse cursor. Actually there is an option to make process of getting this menu differently ([See link](#Intro)). 

By default plugin either doesn't have any dictionaries at all or have only English (Great Britain) dictionary installed. The easiest way to install more dictionaries is to go to __Plugins->DSpellCheck->Change Current Language__ (or just press Alt+D) then select _"Download Languages"_ or __"Download More Languages"__, choose dictionaries from list you want to download, press button __"Download Selected"__, and then more dictionaries will appear in the list of __"Change Current Language"__ menu which you can select and of course use.

## <a name="Long_Desc"/>3. More Elaborate Description
### <a name="Plugin_Menu"/>1. Plugin Menu
![Plugin Menu Typical View](Plugin_Menu.png)

Now we quickly describe all the options available there:

1. __Auto-Check Document__ -
    Just turn off / turn on work of the plugin. With plugin turned off, no words would be underlined.

2. __Find Next Misspelling__ -
     The screen will go forward from current text cursor position right to the next misspelled word, targeted word would become selected.

3. __Find Previous Misspelling__ -
    The screen will go backwards from current text cursor position right to the previous misspelled word, targeted word would become selected.

4. __Change Current Language__ - (Hotkey (by default __Alt + D__) in that case, calls sub-menu as context menu at current mouse cursor position) 
    1. Firstly, this sub-menu contains __all currently installed languages__ as items, clicking on one of them will just change your current language used for spell-checking.
    2. __Multiple Languages__ item. Multiple languages is a special feature of __DSpellCheck__ (which is I guess very useful for two or more language speakers), you can select _several dictionaries_ you have installed, and word of interest will be considered _misspelled_ only if it's not presented at least in one of them. Though you should always remember that this feature have some _limitations_ - in some cases your suggestions for misspelled word would be taken from dictionary of the wrong language, which is of course incorrect, but in that case if you'll try to add word to user dictionary it will be added to user dictionary for wrong language also. That problem arouses because developers of libraries which were used in plugin didn't seem to think much about using multiple languages at once. 

        Though I guess this feature is still very useful even with these limitations present.

    3. __Set Multiple Languages...__ - After pressing on it, dialog will be shown where you can customize languages which will be used if you press on __Multiple Languages__ item.

        _Warning: Next two items will appear only if you use Hunspell library (which is used by default)_
       
    4. __Download More Languages...__ (or it will be named just __Download Languages...__ if you don't have any) - it will call simple dialog for dictionary downloading.

    5. __Remove Unneeded Languages...__ - it will call dialog where you can remove some languages so they'll not bother you anymore with their presence.

    _Even though functionality and interface of last three dialogs is fairly simple I will describe them more thoroughly a little bit later._

5. __Settings...__ - Here you can customize a lot of stuff for plugin's work which I will describe in the next chapter. If everything works good for you, you shouldn't bother yourself with messing with this dialog too much.

6. __About...__ - standard dialog where you can get info about plugin's version, name of the author, GitHub page link and such.

### <a name="Settings_Dialog"/>2. Settings Dialog
#### <a name="Simple_Page"/>1. Page _"Simple"_

![Settings: Page "Simple"](Settings_Simple.png)

1. __Library Combo Box__ - basically it gives you the choice between two major spell-checking libraries which can be used in __DSpellCheck__ - _Hunspell_ and _Aspell_. The one selected by default is _Hunspell_ and it doesn't require anything (except perhaps dictionaries) to be installed. For using another choice - _Aspell_ you have to install _Aspell_ library and some dictionaries for it, it you don't know what is Aspell and how to use it, you better abstain from it, though. 

    _But anyway I will give short info about using Aspell here, you may skip it, if you don't care about it:_

    ![Settings: Settings for Aspell](Aspell_Settings.png)
    * You just have basically only one option if you're using Aspell and it's path to Aspell library (most likely it's called _aspell-15.dll_), which is by default installation placed in Aspell folder in bin directory, though if you installed it through normal means __DSpellCheck__ should find it by itself from your registry. Even if you accidentally change it manually you can always click on "Reset to Default" so __DSpellCheck__ will try his luck in finding it once again, if library was found successfully, _Aspell_ status should indicate that everything is OK, though you should have at least one dictionary for it, otherwise status will be "No dictionaries", link to _Aspell_ itself and it's dictionaries is also presented. If library wasn't found status will indicate it:

    ![Settings: Settings for Aspell - Failure](Aspell_Settings_Fail.png)

    _Further we will describe settings for Hunspell and then move on to settings for both libraries_

2. __Path__ setting is pretty straightforward, you can just choose the directory which is or will be used as storage for Hunspell dictionary files.
3. Combo box with settings __For All Users__ and __For Current User__ - there are actually 2 paths stored in __DSpellCheck__ which switched by this combo box - the first one should be used as the one for all users and the second one as for the only current user (possibly with easy access and stuff like that). You have to remember that even if you can download dictionaries to the path __For All Users__ user dictionaries will still be placed in the path __For Current User__ anyway.
4. __Reset to Default__ - simply resets the path to the one being considered as default one. Defaults depend on previous combo box selection though, _for the current user_ default will be _%NPP_PLUGIN_CONFIG_DIR%\Hunspell_, which is probably something like _%appdata%\Notepad++\plugins\config\Hunspell_ and _for all users_ default is *".\plugins\config\Hunspell"* which is directory inside Notepad++ directory. For the package they are the same but don't worry then you can consider all dictionaries available for all users.
5. __Download Dictionaries__ calls dialog with the same name as in __Change Current Language__ menu
6. __Remove Dictionaries__ calls dialog with the same name as in __Change Current Language__ menu

    _These dialogs will be described further_

7. __Decode Lang. Names__ - option to translate Language Names in Hunspell to more user friendly format (i.e. *"en_GB"* to *"English (Great Britain)"*) or not. It's turned on by default, you can always turn it off if you don't like it.
8. __Unified User Dictionary__ - determines will every word, added to user dictionary, be stored in one unified user dictionary or different one for each language will be used. By default it turned off, even though the plugin behavior in older versions was to store everything in one file. But both types of dictionaries will be loaded anyway, so don't worry, these setting would affect only newly added words.

    _Next there are options valid for both libraries:_
9. __Language__ - it's language you want to use spell-checker with, it's almost no different from the one in __Change Current Language__, the only difference though is that each time you select __Multiple Languages...__ item, the dialog for choosing which languages will be used in this mode will appeer. (the same as pressing __Set Multiple Languages...__ in __Change Current Language__). 

10. __Max number of suggestions__ - determines how much space of your context menu you would like to permit to be filled with suggestions, a lot of time though number of suggestions will be less than this option allows so all of them will be shown.

11. __File types__ - You can use spell-checker only for some specific file types (for this option you should check __Check Only Those__) or ignore some of the specific file types (in that case you should check __Check Only NOT Those__). You could describe files you want to ignore or check only using standard wild card syntax and file name (i.e. _abcd.txt_) will be matched with it, for common example you could ignore _".gitignore"_ file because there is totally no sense in checking it, on the opposite you could check only _"*.txt;*.html;*.tex"_ files, this choice is up to you.

12. __Check only comments and strings__ - very important feature but there is not much of a reason to turn it off, since all it does - it just makes spell-checker search mistakes only if text is written in string, comment or simple text (based on _syntax highlighting_) so it skips all the keywords. And because all of these good stuff comes of course from syntax highlighting to use it you shouldn't turn it off. The bad stuff is that it doesn't for now work with _User-Defined Languages_ (this will hopefully be fixed in the future releases)

13. __Suggestion Control__ combo box - for suggestions you can choose either using special button appearing under underlined words (which I introduced in the beginning) or put suggestions and other items into Notepad++ standard context menu. Actually Notepad++ menu isn't that big (like for example in _Microsoft Visual Studio_) so the second choice is pretty much reasonable.

#### <a name="Advanced_Page"/>2. Page _"Advanced"_

![Settings: Page "Advanced"](Settings_Advanced.png)

1. __Delimiters__ - just the list of symbols which will be used by spell-checker to separate words. Possibly you may want to remove or add some specific ones for your singular case. You should remember though that standard _whitespace_ symbols like _space, tab, carriage return_ and _new line_ will be always considered as word delimiters to make things easier for spell-checker. The other thing - for adding Unicode symbols you can either copy them directly or use standard \uXXXX escape combination where XXXX is Unicode hexadecimal code of the symbol. 

2. __Typing Recheck Delay__ - determines how fast the text will be rechecked after you change something in it, either by inputting or removing something, pressing __Ctrl + z__ and so on. This settings just controls that word would not be underlined while you are still typing, so you may tune it to make it comfortable for your typing speed.

3. __Buffer Size for Find Next/Prev. Mistake (Kb)__ - this setting that does not matter very much, I added it mostly for debugging purposes. What it's doing is changing the size of how much memory will be used in process of searching for next mistake in document. It surely will change the size of time lag if you will tune it, but it's hard to achieve something seriously better with changing it.

4. __Ignore Words__ settings - Actually the default options chosen here are pretty good, but you may wish still do some tuning for special cases and stuff:
    1. __Containing Numbers__  - if word contain any digits and this option is checked the word will not be underlined
    2. __Starting with Capital Letter__ - if word starts from capital letter and this option is turned on it will not be underlined, but remember that it also affects the beginning of sentences, so be careful with this one, sometimes it's more reasonable to add all personal, geographical names and stuff like that which start with capital letter to user dictionary.
    3. __Having Not First Capital Letter__ - if the word contains capital letter anywhere except the beginning and this option is turned on it would be ignored. It's very useful for standard variable names which sometimes can be found in program comments, something like _LengthOfAllRoads_ for example.
    4. __All Letters Capital__ - you may want to not ignore words in previous case but ignore words which have all letters capital, like some abbreviations or some stuff like that. 
    5. **Having _** - this setting is to ignore words having underline (low line) sign in them, the words like this are actually used often in names of variables or functions too (i.e. *length_of_all_roads*) so it has a sense to ignore such words too. 
    6. __That Start or End with '__ - this setting was mostly added because Aspell handle words like this really bad, it just does nothing when you try to add them to dictionary, but anyway most of Hunspell dictionaries don't contain words like this too so most likely you'll have to add them manually.
5. __Underline Style__ - here you can choose color and style in which your misspellings will be underline, all of it is taken directly from scintilla abilities, so there's not much to be proud of. Here how all underline styles look like (not all of them could be described actually):

    ![Settings: Page "Underline Styles"](Underline_Styles.png)

6. __Suggestions Button Options__ - here you can choose _special button_ (described earlies) size and transparency depending on your resolution and annoyance it gave you (you can make it almost invisible, that's a great power!), not that it matters very much, but you may still like to use it.

7. __Conversion Settings__ - There are just 2 options:
    1. The first one is for _Cyrillic_ and probably only for _Russian_ language, shortly, there is common problem with so-called _"yo"_ letter which is written as e in a lot of cases, so for that reason some dictionaries don't contain it, but it was always bothering me why if people writing words correctly (with using yo) they still should get their word underlined as a mistake, so I added this option, so people who prefer to write and not to write _yo_ may both use _"yoless"_ dictionaries and feel fine.

    2. The second option is better to stay checked as default, it converts _typographic apostrophe_ (If I remember name correctly) to normal one, there are a lot of Unicode texts where this apostrophe used instead of normal one, but since dictionaries don't bother much about it (some of them actually have encoding without that symbol) so it's better just to convert it to normal one and live happy.

### <a name="Select_Multiple_Languages_Dialog"/>3. Select Multiple Languages Dialog 

![Select Multiple Languages Dialog](Select_Multiple_Languages.png)

That's easiest dialog I've seen in my life, there's warning on top which you can read and ignore mostly (actually I described it at the beginning), list of languages with check boxes (you can press on the language name also) and standard buttons OK and Cancel with obvious functions, so there is nothing hard about it, you just can select multiple languages you'd like to use (considering drawbacks it can give to you).

