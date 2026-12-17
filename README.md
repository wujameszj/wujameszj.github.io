# wujameszj.github.io

Personal academic homepage, served by GitHub Pages at https://wujameszj.github.io.

Everything is in `index.html`; there is no build step. Edit the file, commit, and push to `main`.
The live page updates within a minute or two.

## Change the profile photo

Replace `images/profile.jpg` with a new square file of the same name. The page shows it as a circle,
160 px across. The current file is 288 x 288 px on purpose, so that nobody can download a
high-resolution copy; a bigger file would look no sharper on most screens.

The current file is also already cut to a circle: everything outside the circle is filled with the
page's background colour (`#0e1622`), so the corners of the original photo are not in the file at all.
A plain square photo works too, but then the full square can be downloaded from the file's address.
The page stops the photo from being dragged out or saved from the right-click menu; that discourages
casual copying only, since anyone can still take a screenshot.

## Change a teaser picture

Every entry has a `<figure>`. It holds one of two things.

**A single picture**: an `<img>`. Put the new file in `images/` and change the file name in `src`.
Any shape works; about 680 px wide is plenty.

**A before/after slider**: a `<div class="compare-frame">` with two pictures. The first `<img>` is the
one shown right of the line (the result); the second, marked `class="compare-before"`, is shown left
of it. Both files must have exactly the same width and height. To make a new slider, copy a whole
`<div class="compare-frame"> ... </div>` block, change the two file names, the `width` and `height`,
the two `alt` texts, and the two `legend` labels shown on the pictures. Keep each label under about
16 characters, so it fits inside its half of the picture.

For a new entry that has no picture yet, use this in place of the figure:

    <div class="slot">Picture to add</div>

## Add a new paper

Copy one whole `<article class="work"> ... </article>` block and edit the text.

## Email address

The address is assembled in the browser so that it never appears in plain form in the page source.
To change it, edit `data-user` and `data-domain` on the link with `class="email"`, and the two visible
halves inside it.

## Colours

The colours are listed once, at the top of the `<style>` block under `:root`. Change them there.

## Still to fill in

Search `index.html` for these comments: the CV link, and the arXiv link for the relighting preprint.

## Credits

Typefaces: Inter and Space Grotesk (SIL Open Font License, see the two licence files in `fonts/`).
The ISBI slider uses one frame each from `assets/input.mp4` and `assets/our_result.mp4` in the divide_and_conquer repository.
The relighting slider uses two stills of the qualitative comparison in the talk slides.
The two poster pictures come from the figures on the FEBS 2026 and Japanese Association for Cancer Metastasis 2025 posters.
