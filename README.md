# ePortfolio

Personal ePortfolio of Aidan Robinson, first-year engineering student at UBC Okanagan.

## Pages

| File | Page |
| --- | --- |
| `index.html` | About Me |
| `project.html` | Smart Airflow Fan (design project) |
| `reflection.html` | Reflection video |
| `css/style.css` | Colours, fonts and layout for every page |
| `images/` | All pictures |

## Editing text

1. Open the file on github.com and click the pencil icon (Edit).
2. Change the words between the tags, for example between `<p>` and `</p>`. Leave the tags themselves alone.
3. Click **Commit changes**. The live site updates within a minute or two.

## Adding the reflection video

In `reflection.html`, find the comment that starts with `REFLECTION VIDEO`. Replace the line
`<div class="placeholder">Reflection video coming soon</div>` with:

```html
<iframe src="https://www.youtube.com/embed/YOUR_VIDEO_ID" title="Reflection video" allowfullscreen></iframe>
```

`YOUR_VIDEO_ID` is the part after `watch?v=` in the YouTube link. Upload the video as **Unlisted** so it doesn't show up in search.

## Colours

Sky blue `#8EC5E8`, peach `#F7B9A1`, mint `#B8E0D2`, slate blue `#2F4A6D`. Fonts: Nunito (headings) and Nunito Sans (text).
