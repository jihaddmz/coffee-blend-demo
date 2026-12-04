# Maison Crema — coffee blend demo

Single-page coffee site with a scroll-scrubbed hero (The Pour → The Blend → The Moment).

Open `index.html` in a browser. Without a video it shows an animated SVG ribbon.

## Adding the hero video

1. Generate an 8s clip (e.g. Google Flow): chocolate ribbon swirl → espresso, milk and ice pour into a glass → ribbon wraps the finished iced latte. Keep the left third dark for the headline.
2. Re-encode with every frame a keyframe so scroll scrubbing is smooth:

   ```bash
   ffmpeg -i flow.mp4 -an -vf scale=1600:-1 -c:v libx264 -g 1 -crf 24 -movflags +faststart hero.mp4
   ```
3. Put `hero.mp4` next to `index.html`.

Menu, prices, address and contact are sample content.
