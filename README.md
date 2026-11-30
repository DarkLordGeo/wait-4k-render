# Wait (M83) - cinematic 4K

- `Wait_1080p_phone.mp4`: the full 2:00 video at 1080p, for phones
- `4k/`: the 3840x2160 master as 12 lossless 10-second parts (GitHub caps files at 100 MB)

To join the 4K parts: `cd 4k && printf "file %s\n" part*.mp4 > l.txt && ffmpeg -f concat -i l.txt -c copy Wait_4K.mp4`
