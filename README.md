# Sign Caption Generator

A tiny, no-build static page: students type a sentence and it appears inside
the blank sign in a photo, auto-sized to fit. There's no instructor app —
you edit two values directly (`config.js` and the files in `images/`), then
deploy the folder as-is.

## Files

```
index.html        the student-facing page — you shouldn't need to touch this
config.js         image paths, sign position, and text rules
calibrate.html     a local tool that generates config.js for you (see below)
images/           drop your photos in here (photo-1.jpg / photo-2.jpg are placeholders)
```

## 1. Replace the placeholder photos

Put your own photos in `images/` (any name, any common format — jpg/png/webp
all work). Delete `photo-1.jpg` / `photo-2.jpg` once you've swapped in real
ones, or keep them if you want more than two options.

## 2. Set the sign position for each photo

Open `calibrate.html` in any browser (just double-click it — no server, no
upload, nothing leaves your machine). For each photo:

1. Click **+ Add image(s)** and pick one or several files at once.
2. Click a thumbnail to select it, then drag the dashed box on the image
   directly onto the blank sign — drag the body to move it, drag a corner
   handle to resize it. The X/Y/Width/Height fields update as you go, and
   you can nudge them by hand too if you want to be precise.
3. Check the **File path** field — it's pre-filled as `images/<filename>`,
   matching wherever you put that photo in step 1. Edit it if your real
   path is different. Add a **Label** if you want students to see something
   nicer than "Option 1" when picking between photos.

The `config.js` box at the bottom updates live as you go. When you're done
with all your photos, hit **Download config.js** (or **Copy** and paste it
in yourself) and drop it over the existing `config.js` in this folder.

`maxChars`, font, and min/max font size are set once at the top of
`calibrate.html` and apply to every photo.

## 3. Try it locally

Open `index.html` in a browser — no server needed. Type some Hebrew and some
English, switch between images if you have more than one, hit **Download
Image**, and check the PNG that comes out.

## 4. Deploy to GitHub Pages

Push this folder to a repo (or a `docs/` folder, or any path you point Pages
at — `calibrate.html` doesn't need to go along, it's just a local tool, but
leaving it there does no harm either), turn on GitHub Pages for that repo,
and you'll get a URL like:

```
https://yourusername.github.io/your-repo/
```

That's the page itself, with the photo and styling filling the full width
of whatever it's placed in.

## 5. Embed it in Moodle

Insert it as an iframe in a Moodle page (via the HTML/source view of the
text editor):

```html
<iframe
  src="https://yourusername.github.io/your-repo/"
  style="width:100%; border:0;"
  height="900"
  loading="lazy">
</iframe>
```

One thing worth knowing: the photo scales to the full width of the iframe,
and its height follows from its own aspect ratio — a portrait (tall) photo
at full container width will end up tall too. Set the iframe's `height`
generously enough to show the whole thing without an inner scrollbar (the
placeholder photos are portrait at 900×1200, so you can use those to judge
a reasonable height before you swap in your own). If your real photos are
closer to landscape or square, a shorter iframe will do.
