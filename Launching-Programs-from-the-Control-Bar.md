## What

First, this is the control bar.

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-08-09.png" width="500">

Generally speaking, the left side is the file-level control buttons, such as using the default program to open the file, locating the file path to the explorer, etc. All these buttons can be hidden in the `Settings - Controls`.

The right side is the preview level, which is mainly used to control the display content, such as rotation, mute, restore size, etc.

What this document talks about is the leftist.

<br/>

## How

1. Open the `Settings` window and enter a extension.

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-11-00.png" width="500">

2. Click the `+` button on the right to select the executable program path that can open this file.
3. Click `OK`. At this time, to preview the file with the extension, there will be one more button in the control bar. It's amazing.

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-11-58.png" width="500">

<br/>

## Notes

Before customizing it, please make sure you know what you are doing and what this function is for.

Next is the second example:

1. Enter the suffix name: zip

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-13-10.png" width="350">

2. Click the `+` button next to it to select the execution file path

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-13-34.png" width="500">

3. Click the edit button next to `+` to modify the calling parameters

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-14-01.png" width="500">

4. In this example, the program will call `7z.exe`, replace the placeholder with the full path of the preview file, followed by other parameters, the parameter in this example is `x "${input_file}" -r -y -o"C:\Users\ corey\Downloads\"`
   - Remember to change the name in the path when copying the above parameters, because your name is not Corey.
   - `x`: decompression
   - `"${input_file}"`: a placeholder
   - `-r`: recursive, ensuring that the sub-files of the folder are also decompressed
   - `-y`: ensures that all queries are defaulted to Yes. After adding this option, if the target directory has the same name, it will be overwritten
   - `-o`: the output path
   - `"C:\Users\corey\Downloads\"`: the save path after decompression.
5. Click `OK`
6. Click the fresh button in Control bar, and the program will call `7z.exe` to decompress the zip file to the path just filled in the parameters, which is `"C:\Users\corey\Downloads\"`. Amazing~

   <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-17-18-17-45.png" width="500">

<br/>

## Special Target Tokens

Instead of entering a long list of specific extensions, you can use these special reserved tokens in the extension input field:

- `${type_folder}`: Matches **directories/folders** only.
- `${type_file}`: Matches **any file**, including files without any extension/suffix.
- `${type_all}`: Matches **both files and directories/folders** (universal match).

These tokens are case-insensitive and can be used alone or mixed with plain extensions (separated by spaces). For example, entering `png jpg ${type_folder}` will show the program's button for PNG files, JPG files, and folders.
