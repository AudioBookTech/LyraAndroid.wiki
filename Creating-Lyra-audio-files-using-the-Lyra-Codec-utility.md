The [Lyra Codec Utility](https://apps.microsoft.com/detail/9mz8kt923n6l?hl=en-US&gl=US****) is a modern, lightweight utility designed specifically for high-efficiency audio encoding and decoding. Built on the state-of-the-art Google Lyra architecture, this **Microsoft WinUI 3** app allows you to seamlessly convert **WAV** and **MP3** audio formats into ultra-low-bitrate **Lyra** files and back, maintaining impressive speech quality even at incredibly small file sizes.

The first time you launch the app after installing it, you must specify **Operating mode**, **Audio Quality** and select a folder with **WAV**, **MP3** or **Lyra** files.

<picture> <img src="https://store-images.s-microsoft.com/image/apps.27138.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.acdb7171-61b0-4b95-bd27-ada1e59495f0"> </picture>

Select **Operating mode**:
<picture> <img src="https://store-images.s-microsoft.com/image/apps.41653.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.7ee12caf-2fb6-421a-aacd-57d7e84d553e"> </picture>

> [!IMPORTANT]
>**WAV** files must be in the following format: **Mono**, Sample Rate **16000 Hz**, Encoding **Signed 16 bit PCM**.

Select **Audio Quality**:
<picture> <img src="https://store-images.s-microsoft.com/image/apps.5942.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.c99ed30b-ea1a-4e35-9146-cf7ebf3c5d82"> </picture>

Select a folder with **WAV** files:
<picture> <img src="https://store-images.s-microsoft.com/image/apps.22476.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.e993a4d5-94c4-4c01-9997-2413c22842bf"> </picture>

With these settings, the utility converts all **WAV** files in the selected folder to **Lyra** files. If you check the “Include subfolders” box, the utility will also convert all **WAV** files in all subfolders of the selected folder to **Lyra** files.

Set checkbox **Include subfolders**:
<picture> <img src="https://store-images.s-microsoft.com/image/apps.25790.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.1c86443a-ea48-4235-9022-2510301551d6"> </picture>

**Lyra** files will be located in the selected folder and in all subfolders of that folder if the “Include subfolders” checkbox has been selected. The prefix **Q1_**, **Q2_**, or **Q3_** will be added to the name of the original **WAV** file to generate the **Lyra** file name.
> [!CAUTION]
> LyraCodec_1.0.3.0_x64 and later:
Silence encoding has been added to .lyra files, increasing the compression ratio for audiobooks by 20%.
With the transition to the Google Lyra SE (Silence Encoding) format, the use of Q1_/Q2_/Q3_ prefixes is no longer required for the decoder to function; the first SEF (Silence Encoding Frame) in a .lyra file now explicitly communicates the bitrate to the player!

The conversion process will be displayed using a progress bar and a status bar:
<picture> <img src="https://store-images.s-microsoft.com/image/apps.55989.13878936191332697.b2288332-810c-41ba-b89c-f43929446b8d.d29e5d75-7c92-4236-a1c0-fdbfc58b855e"> </picture>

> [!CAUTION]
> When converting **MP3** files to **Lyra** files, a temporary **WAV** file is created. Do not convert **MP3** files in folders located on **SSD** drives, as this will significantly shorten their lifespan.


