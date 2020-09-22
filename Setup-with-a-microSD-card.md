## Overview
If you insert the micoSD card with a configuration file written in it into STEP400, you can initialize it with the settings written in the file at boot.
The configuration files can be exported using the Config Tool.

If you boot without a microSD card inserted, the default values written in the firmware will be used.

## Preparing the microSD card
Only microSD or microSDHC cards can be used, and they must be formatted in FAT16 or FAT32. The file name is limited to 8 characters and the extension is limited to 3 characters.

See the [Arduino SD Library reference](https://www.arduino.cc/en/Reference/SD) for details.

## Configuration tool (Config Tool)
The configuration tool consists of HTML and JavaScript. You can use this url:

http://ponoor.com/tools/step400-config/

Or, you can download these files from here:
https://github.com/kanta/STEP400_prototype/tree/master/rev4/configTool

At the top of the page, you can load a previous configuration file.
Click the "Export" button at the bottom of the page to download the configuration. The file name is `config.txt`. Although the file format is JSON, the file extension is changed to `.txt` instead of `.json` because it can only contain three characters.

Copy this file to the top level of the microSD card and insert it into STEP 400. Then boot or reset STEP400. The settings are only loaded at startup.

Refer to [this spreadsheet](https://docs.google.com/spreadsheets/d/1EAUpzARE69ip6_LolZAv3crpmXGsESjCOz6EqVY1lUo/edit?usp=sharing) for a description of each parameters and the corresponding OSC messages.