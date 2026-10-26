## Running
1. Install Python. Ensure it's added to PATH
2. Download the scripts
3. Open a terminal
4. Open a script with the terminal
5. Follow the instructions on screen or enter --help

## Reference
### Level OCR
This script reads an image of a full level and converts it into an array of tile IDs, which you can paste on a level file.

It also can output an image of all the unique tiles in order, so you can write the tile lookup table by hand.

You need to make the background of the level image into a solid color and also erase all the entities beforehand. Check the demo_files folder for examples.

### Update level
This script tries to update a Mari0 level to the format of Mari0 2. Only the tilesets of SMB and Portal are supported now.

### Number grid
This script generates an image of a grid with each cell numbered.

This is useful to author tilesets, levels, etc.

## ROM analysis tools used
1. [Python port](https://github.com/BrownieO/mari0-2-utilities/blob/main/rom_analysis/smm3ds_save_editor.py) of [Super Mario Maker for Nintendo 3DS Save Editor](https://github.com/RealSweeper3/SMM3DSSE/tree/master)
2. [Super Mario Advance 4 save file](https://github.com/BrownieO/mari0-2-utilities/blob/main/rom_analysis/super-mario-advance-4-super-mario-bros-3.25973.sps)
3. [Super Mario World TAS tools](https://github.com/rodamaral/smw-tas)
4. [Super Mario Bros. 3 Lua script](https://github.com/fortenbt/smb3-lua/tree/master)
