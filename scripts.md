# Script Usage

## What

This module provides the ability to have more features and more customization for preview, control bar and property view.

<br/>

## How

### Setup

> The `Python-3.8.10-embed-win32` is the default interpreter since it supports same platforms as Seer supports.

1. Go `Settings` - `Scripts`, set exe path of the script interpreter.
   - If you have Python installed and know what you are doing, you can select your own version of `python.exe`. But all official released scripts will only be tested with the default interpreter
   - Otherwise, click the button for _Download_, then unzip the archive to a folder you are not going to move/delete. Afterwards, click the other button to locate `python.exe`
2. Go [Scripts](https://github.com/ccseer/Seer-Scripts/blob/main/README.md) and find the script you want to use, then download and extract
3. Click `Add from local` to select the script.

### Download

- download [interpreter](http://1218.io/seer/python-3.8.10-embed-win32.zip)
- download [scripts](https://github.com/ccseer/Seer-Scripts/blob/main/README.md)

### Examples

#### Controls

##### [unzip](https://github.com/ccseer/Seer-Scripts/blob/main/controls/unzip/)

- the control bar will show a button for script, when it's clicked, Seer runs the exact commands which you can see if the button is hovered

  <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-25-18-48-48.png" width="500">

#### Property

##### [sha512](https://github.com/ccseer/Seer-Scripts/blob/main/property/sha512/)

- the script automatically calculates the SHA512 value of your previewing file

  <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-25-18-53-01.png" width="500">

#### Preview

##### [ipynb](https://github.com/ccseer/Seer-Scripts/tree/main/preview/ipynb)

- it's an embedded script for preview

  1. the script creates a window and loads the file
  2. then Seer embeds the window into Seer

  <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-28-15-06-41.png" width="500">

##### [epub](https://github.com/ccseer/Seer-Scripts/tree/main/preview/epub)

- this script converts the input ebook to html file, then Seer loads the html to show the ebook contents

  <img src="https://github.com/ccseer/Seer/wiki/res/2022-12-28-21-38-33.png" width="500">

<br/>
