Welcome to the ai-plant-detection wiki!

### tips

### convert video from Iphone to jpegs 
store video to dropbox
download to Linux
ffmpeg -i VIDEO.MOV -qscale:v 2 output%05d.jpg -hide_banner
### for only keyframes
ffmpeg -i video.webm -vf "select=eq(pict_type\,I)" -vsync vfr thumb%04d.jpg -hide_banner

### running docker with nvidia GPU:
docker run --runtime=nvidia --rm nvidia/cuda:9.0-base nvidia-smi
### shutdown the DEV board
sudo shutdown now
