# TLOU-part1 - On-Pc-with-Hebrew-subtitles
TLOU On Pc with Hebrew subtitles - The Last Of Us In Hebrew 

## There are four steps:
1) translate to hebrew 64,000 rows , I used Google Sheets and AI 
2) flip the hebrew , i Used google sheet function (https://github.com/dugi-x/reverse-RTL-chars/)
3) add fonts for support hebrew (DINPro-Regular.otf, DINPro-Medium.otf)
4) inject to the Game files

![Hebrew Subtitles on TLOU p1](hebrew_tlou.jpeg)

## Credits And From What I used and enjoy learning from:

**Mohamed-Moslem-Allouch:The-Last-of-Us-Part-I-Arabic-Mod**

https://github.com/Mohamed-Moslem-Allouch/The-Last-of-Us-Part-I-Arabic-Mod/

**The Last of Us Part I — translation toolkit**

https://github.com/Rokinas14/tlou-part1-translation

**Mod Loader for The Last of Us Part I**

https://www.nexusmods.com/thelastofuspart1/mods/282

**TLOU - CHINESE LANGUAGE FONTS MOD**

https://www.nexusmods.com/thelastofuspart1/mods/189

## Inject Command example:
python inject.py --archive "D:\Games\The Last of Us - Part I\build\pc\main\core.psarc" --out "D:\Games\The Last of Us - Part I\build\pc\main\core_translated.psarc" --build-dir out  --font "fonts/DINPro-Medium.otf=DINPro-Medium.otf" 

**when done rename :core_translated.psarc to core.psarc**

## Some problems remain:
1) the name of the speaker appear on the left
2) if the text combine from some strings the order it's from the end to the start. (the game not support RTL)
althou i try a script to patch RTL : https://github.com/Mohamed-Moslem-Allouch/The-Last-of-Us-Part-I-Arabic-Mod/blob/main/tools/assemble_patch.py


## Example of the translate file:

id

table

english

flip2


0x00020925cf5eb4f6

common

Enable a HUD element that displays the current usage of your GPU (in_percent).

ביכר לעפה HUD ב יחכונה שומישה תא גיצמש-GPU ךלש (in_percent)


0x000bc69fbac13298

common

Upgrade melee weapons faster.

רתוי רהמ הרגת יקשנ גורדש
