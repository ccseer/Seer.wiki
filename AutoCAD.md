## It is really complicated (for me), so experienced user only.

### IrfanView
1. Make sure that you can view **dwg** and **dxf** in IrfanView;
      1. install IrfanView: https://www.irfanview.com/;
      2. install plugins: https://www.irfanview.com/plugins.htm;
      3. if you are able to view **dwg** and **dxf** in IrfanView, see _Step 2_.
2. Again, make sure you can view **dwg** and **dxf** in IrfanView without showing the text `-Evaluation version-`, if this is the case, your plugins are not installed correctly;


***
### Seer
1. Create a file named `plugin.json`, copy the following text into the file;
```json
{
    "name":"ThisNameIsReallyUnimportant",
    "suffix":["dxf", "dxf"],
    "exec":"i_view64.exe \"*SEER_INPUT_PATH*\"  /convert=\"*SEER_OUTPUT_PATH*.png\""
}
``` 
2. put the file `plugin.json` in the installation folder of IrfanView;
2. something important here is that if you installed 32-bit version of IrfanView, there will be no `i_view64.exe` in the installation folder of IrfanView, you need to replace the text `i_view64.exe` with `i_view32.exe` in `plugin.json`;
2. to be continued...

