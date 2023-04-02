# How to know if your audio is bloated?
Bloated audio is an audio file encoded with wrong bitrate. To check if your audio is bloated, you need to know what is the bitrate of your audio and compare the Hertz value with the referent bitrate below. Try to find a "line" (cutoff) on spectrogram image like the image below  
![image](https://user-images.githubusercontent.com/62405013/229330310-10ef9aac-7327-49a2-90c9-1fb307288d82.png)

if your audio bitrate is 256kbps and the cutoff is 15KHz your audio is bloated because 15KHz cutoff is for 128kbps audio. To fix it, run `/debloat` with target 128kbps 
# Spectrogram list to compare
<img src="https://nschloe.github.io/spectro/wav.png" width="100%"> | <img src="https://nschloe.github.io/spectro/320.png" width="100%"> | <img src="https://nschloe.github.io/spectro/256.png" width="100%">
:-------------------:|:------------------:|:--------------:|
Full-quality WAV     |  320 kbps MP3      |  256 kbps MP3  |
<img src="https://nschloe.github.io/spectro/192.png" width="100%"> | <img src="https://nschloe.github.io/spectro/128.png" width="100%"> | <img src="https://nschloe.github.io/spectro/96.png" width="100%">
|  192 kbps MP3      |  128 kbps MP3  |  96 kbps MP3  |
<img src="https://nschloe.github.io/spectro/64.png" width="100%"> | <img src="https://nschloe.github.io/spectro/32.png" width="100%"> | <img src="https://nschloe.github.io/spectro/16.png" width="100%">
|  64 kbps MP3      |  32 kbps MP3  |  16 kbps MP3  |
