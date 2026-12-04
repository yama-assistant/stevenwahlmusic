# stevenwahlmusic – redesign workspace

Hand-coded replacement for the Nicepage site at https://sfrancisw.github.io/stevenwahlmusic/.
Development happens here (yama-assistant); Steven copies the finished files into `sfrancisw/stevenwahlmusic` himself.

## Structure
- `index.html` – home: hero/contact CTA → music → testimonials → about → credits → contact
- `blog/` – blog index + one HTML file per post
- `css/style.css` – all styles (colors/spacing as CSS variables at the top)
- `js/main.js` – genre switcher for the YouTube player
- Legal pages (imprint, privacy policy) are currently removed. To restore them exactly: `git revert aa38526` (commit aa38526; the full pages are also in the commit before it, 8849545). Then fill in the address `[placeholders]`; add a VAT ID section to the imprint if you ever get a USt-IdNr.
- `fonts/` – self-hosted Manrope (no Google Fonts requests)
- `images/`, `files/` – screenshots, avatar, favicon, CV
- `Blogs/…`, `Music-Blog.html`, `Steven-Wahl---Music-Composer.html` – redirects from old Nicepage URLs

## How to update
- **Credit:** copy one `<a class="credit">` block in `index.html`, set `href`, image, title, description.
- **Playlist:** add a `<button class="genre" data-embed="https://www.youtube-nocookie.com/embed/videoseries?list=PLAYLIST_ID">Genre</button>`.
- **Blog post:** copy `blog/writing-good-vs-fitting-music.html`, change the content, then copy the existing `<li>` in `blog/index.html` (keeps the date, title and arrow markup) and put the new one on top.

Open TODOs are marked `TODO` / `[brackets]` in the HTML.
