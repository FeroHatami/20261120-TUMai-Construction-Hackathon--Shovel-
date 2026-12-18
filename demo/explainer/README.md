# Explainer GIF

`docs/media/shovel-explainer.gif` (74 s, 960 px, 8 fps) = six cards from `cards.html` (the pitch deck's style) around the demo video at 1.25× speed, captions kept.

1. Screenshot each `.slide` of `cards.html` at 1920×1080 (Playwright from `../../tools/playwright/`; call `go(i)` in the page for slide `i`) to `card1.png` … `card6.png`.
2. Build and join the segments (cards 1–3, video 5.5–62 s, cards 4–6):

```bash
for i in 1:3 2:5 3:7 4:7 5:4 6:3; do n=${i%:*}; t=${i#*:}; ffmpeg -y -loop 1 -t $t -i card$n.png -vf "fps=8,format=yuv420p" c$n.mp4; done
ffmpeg -y -ss 5.5 -to 62 -i ../Shovel-Demo.mp4 -an -vf "setpts=PTS/1.25,fps=8,format=yuv420p" app.mp4
ffmpeg -y -i c1.mp4 -i c2.mp4 -i c3.mp4 -i app.mp4 -i c4.mp4 -i c5.mp4 -i c6.mp4 \
  -filter_complex "concat=n=7:v=1:a=0,settb=1/1000,setpts=N/8/TB,fps=8,scale=960:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=128:stats_mode=diff[p];[b][p]paletteuse=dither=bayer:bayer_scale=3:diff_mode=rectangle" \
  shovel-explainer.gif
```

Join with the concat *filter*, not the concat demuxer with `-c copy`: the demuxer version silently dropped the first three cards.
