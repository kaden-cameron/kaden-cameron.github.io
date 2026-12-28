# UF in Brazil ePortfolio

Plain HTML and CSS, with no build step. Open `index.html` to view it.

To add a photo, save it in `photos/` (about 1400px wide) and add this to the gallery in `index.html`:

```html
<figure><a href="photos/name.jpg"><img src="photos/name.jpg" alt="What the photo shows" loading="lazy"></a><figcaption>Caption</figcaption></figure>
```
