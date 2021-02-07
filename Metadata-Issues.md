twdl uses a program called [ExifTool](https://www.exiftool.org/) and a Node.js library to interact with it.

## Images

You can view and edit the metadata of images using [IrfanView](https://www.irfanview.com/).

1. Open an image
2. Click menu item `Image > Information`
3. Click `Comment`

## Videos

You can embed metadata in videos but they are not visible in Windows Explorer > Properties > Details tab. You can view the video metadata using ExifTool itself.

If you want to view a video's tweet metadata, run the following command:

```batch
rem path to exiftool executable
doskey exiftool="%appdata%\npm\node_modules\twdl\node_modules\exiftool-vendored.exe\bin\exiftool.exe"

rem show comment only
exiftool -p "$Comment" "C:\path\to\your\video.mp4"
```