# Create Plugin

## Conversion

Seer takes the first argument as the executor and then replaces the placeholders. `${input_file}` is the absolute file path you just triggered. `${output_file}` is the temp file path used to save converted file.

```cmd
C:/ApkMetaInfo2Json/ApkMetaInfo2Json.exe ${input_file} ${output_file}.json
```

- process

  1. A file is triggered by **SPACE**
  2. Seer searches from plugin settings and finds that `apk` is defined as a plugin type
  3. Seer runs `ApkMetaInfo2Json.exe` with defined parameters
     - In this case, `ApkMetaInfo2Json.exe` read contents from the triggered `apk` file, then write a `json` file at `${output_file}`
  4. When the `ApkMetaInfo2Json.exe` finishes and exits, Seer will go to the temporary directory to read the `json` file and display it.

- A plugin can be any executable program

  - a `CMD` script: [rename](https://github.com/ccseer/Seer-plugins/tree/master/cmd_rename)
  - a `BAT` script: [epub](https://github.com/ccseer/Seer-plugins/tree/master/bat_epub)
  - any third-party program that provides conversion functionality
    - `dll_lib_exports`: this is extracted somewhere from Microsoft Windows
    - `ImageMagick`: https://imagemagick.org/index.php
    - `exiftool`: https://exiftool.org/
  - any user-defined program:
    - [Torrent2Json](https://github.com/ccseer/Seer-plugins/tree/master/Qt_Torrent2Json)
    - [ApkMetaInfo2Json](https://github.com/ccseer/Seer-plugins/tree/master/Qt_ApkMetaInfo2Json)

- Usually such plugins generate a temporary file.
  - Seer will automatically delete temporary files older than 20 days.
  - Temporary files will be removed by adding the parameter `${no_cache}` at the end of the commands.

<br/>

## DLL Plugin

### Reference Projects

You can refer to the following example plugins:

- [F3DViewer](https://github.com/ccseer/f3dviewer) - 3D file viewer plugin
- [OfficeViewer](https://github.com/ccseer/OfficeViewer) - Office document viewer plugin
- [FontViewer](https://github.com/ccseer/FontViewer) - Font preview plugin
- [JsonTreeViewer](https://github.com/ccseer/JsonTreeViewer) - JSON structure viewer plugin

Each project demonstrates a complete and practical implementation of the Seer plugin interface.
