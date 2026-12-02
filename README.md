# Embodied Perception Lab @MBZUAI

A responsive, static research team webpage. Open `index.html` in a browser. No build, installation, or external font service is needed. All displayed images are stored locally.

For a local HTTP preview, run this from the website folder:

```sh
python3 -m http.server 8765 --bind 127.0.0.1
```

Then visit http://127.0.0.1:8765/.

## Editing

- **Content:** `index.html`. The team and papers have clearly marked HTML blocks.
- **Design:** `styles.css`, including tablet and phone layouts. `portraits.css` sets each team photograph's crop and scale.
- **Navigation:** `script.js`, for the mobile menu and current-section highlighting. The content also works without JavaScript.
- **Images:** original supplied photographs are preserved in `images/`; web-sized copies are in `images/optimized/`. Portraits and research thumbnails live in `images/people/` and `images/papers/`.
- **Source records:** `sources.json` records the public sources used for biographies, portraits, and paper metadata. This is a provenance record; editing it does not change the page.

## News

News items are in the `news-list` in `index.html`. Add a new `<li>` for each update, using the actual date and announcement:

```html
<ul class="news-list">
  <li>
    <time datetime="YYYY-MM">Month YYYY</time>
    <span>Your announcement, optionally linking to a <a href="https://example.org/">project</a>.</span>
  </li>
</ul>
```

## Portraits to add

Photographs are included for 18 of the 20 team members. Two entries use initials: Faadil Shaikh and Viacheslav Iablochnikov.

To add a photograph, put the file in `images/people/` and replace the corresponding `person-initials` span in `index.html` with an image:

```html
<img src="images/people/person-name.jpg" alt="Person Name" width="400" height="400" loading="lazy" decoding="async">
```

The layout crops portraits to a square. Existing photographs have an individual `portrait-person-name` class, with framing rules in `portraits.css` to center faces and keep their scale similar. The four percentage properties control the displayed image's width, height, left offset, and top offset within that square. Match the width-to-height ratio to the source photograph to avoid distortion. New images without these settings use a centered square crop.

Original files are preserved. Higher-resolution copies, where available, are stored in `images/people/high-resolution/` so closer crops remain as clear as possible. Names, roles, and email addresses follow the supplied roster, including Fabio Pizzati's requested Postdoc title.

## Paper metadata notes

All 20 requested papers are included. RoCoCo appears first, followed by iGPC; PhysMoDPO follows TimelineControl, GeoPhys follows PhysMoDPO, and BLAZER precedes MALMM among the 2025 papers. The original 14 projects retain their requested order. Titles and publication details were checked against project pages and primary publication records on 27–28 November 2026.

- **RoCoCo** is an arXiv preprint from December 2026. Its title, authors, paper link, and thumbnail were checked against the project page and arXiv on 2 December 2026.
- The supplied StreamlineControl link is currently called **TimelineControl**.
- KineMask's current paper title is **KineMask: Learning to Generate Rigid Body Interactions with Video Diffusion Models**.
- The story-level video understanding paper is **Long Story Short: Story-level Video Understanding from 20K Short Films**.
- **From Cause to Effect** links to its working ACL Anthology page because the separate project URL printed in the paper returned 404.
- Projects without a confirmed conference or journal venue are labeled **arXiv preprint**.
- **iGPC** has a single Paper link to its arXiv abstract page; its thumbnail is the teaser figure from the paper.

The page uses a light background, green accents, spare navigation, and strong typography inspired by GALA, with thumbnail-and-text publication rows inspired by Ivan Laptev's personal homepage.
