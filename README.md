# Hack in Brazil ePortfolio

Plain HTML and CSS, with no build step. Open `index.html` to view it. Each section is its own HTML file, and they all share `style.css`. The menu is repeated in every file, so change it in all of them.

To add a photo, save it in `photos/` (about 1400px wide) and add this to the gallery in `gallery.html`:

```html
<figure><a href="photos/name.jpg"><img src="photos/name.jpg" alt="What the photo shows" loading="lazy"></a><figcaption>Caption</figcaption></figure>
```
