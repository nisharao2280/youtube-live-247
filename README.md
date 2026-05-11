FROM jrottenberg/ffmpeg:4.4-alpine

ENV VIDEO_URL="https://store1.gofile.io/download/web/ae4e8abd-d2eb-47d9-8406-bb69aea3da79/0102.mp4"

CMD ffmpeg -re -stream_loop -1 -i "$VIDEO_URL" \
-c:v libx264 -preset veryfast \
-maxrate 3000k -bufsize 6000k \
-pix_fmt yuv420p \
-g 50 \
-c:a aac -b:a 160k -ar 44100 \
-f flv rtmp://a.rtmp.youtube.com/live2/$STREAM_KEY
