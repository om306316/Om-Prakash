# Om Prakash | Engineering portfolio

A personal site about my work on Microsoft account and billing experiences, my earlier engineering roles, and three projects: **[Job Radar — Software Engineering](https://opening-room-om306316.web.app/)** (a private board of full-time, mid-level software engineering openings in India; [source](https://github.com/om306316/AI-Job-Hunting)), **[DSA desk](https://web-app-1e216.web.app)** (a DSA Sheet practice tracker whose source repository is private), and **[Local AI Agent](https://github.com/om306316/AI-Live)** (a local Windows AI assistant whose source repository is private). The site is plain HTML, CSS, JavaScript, and SVG. There are no packages to install and no build step.

## Preview locally

Open `index.html` directly, or run this command from the repository root with Python 3:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://127.0.0.1:8000/). Press `Ctrl+C` to stop the server.

## Explore the site

- **Hero:** Drag or tap the falling skill tiles; their glossy highlight stays on the screen-facing top edge as they tumble. The tile physics advances in fixed time steps and draws smoothly between them, so drops, collisions, and drags stay steady even when frames arrive unevenly. The sun/moon switch below the heading toggles between light and OLED-friendly near-black themes and remembers the choice on this browser. To preview a specific palette, append `?scoutTheme=light` or `?scoutTheme=dark` to the URL.
- **Focus strip:** The band below the hero scrolls in a seamless loop. Hovering over it with a mouse pauses it.
- **Experience:** The Microsoft card starts in focus. Hover another card, tap it, or tab to its highlights to bring it into focus. On hover, the card lifts without resizing the text or shifting its neighbors. Reduced motion keeps it stationary.
- **Projects:** Job Radar and DSA desk show screenshots of their live apps and links to the apps and their GitHub repositories. Those screenshots come in light and dark versions that follow the site theme. Job Radar listings require sign-in with an approved Google account, so its screenshot is the signed-in Jobs page cropped to public vacancy details: company, role, location, experience, and posted date. Account details, counts, hidden companies, and tracking buttons are left out. DSA desk shows its signed-out view. Local AI Agent describes its local Windows assistant features, verified against the AI-Live repository documentation. Its dark preview is adapted from a user-provided app screenshot: the Windows title bar is cropped away, the sidebar and composer branding are changed to Local AI Agent, and the preserved app content sits in a decorative macOS-style frame with a padded background and shadow. The caption and alt text disclose this adaptation; it is not an unaltered screenshot of the current app or a claim of macOS support. It has no public web demo or release. The DSA desk and Local AI Agent repositories are private, so those links are marked as needing access.
- **Resume:** Choose Resume in the navigation for a short career summary and a link to the full document on Google Drive. The document’s visibility is controlled by its Drive sharing settings.
- **Contact:** Draw on the sketchboard with a mouse, touch, or arrow keys; drawings stay in the current page. The illustrated tabby follows the pointer, and the circular email link opens a mail draft.
- **Signal map:** A fixed wallpaper of fine transit-style paths sits behind every section, with an occasional amber signal travelling along them. Slow copper light drifts at the edges, sparse dust moves in two depths, and a quiet margin trace follows reading progress through About, Experience, Projects, and Skills. On desktop, a soft pointer glow brightens the nearby grid; paths and particles respond gently, then settle. A tap starts a short local pulse without blocking scrolling or taps. The map fades under headings and body text, shows softly through the frosted cards, and never receives clicks. Its animation shares one canvas frame loop, pauses in background tabs, runs at about 60 fps on desktop (even on high-refresh screens, leaving headroom for the hero tiles) and about 30 fps with fewer particles on phones, and becomes a still frame when reduced motion is requested.

Cards, experience entries, stats, skill tiles, tags, the focus strip, and the navbar use frosted glass in both themes: the background behind each surface is blurred and tinted while text, images, and controls stay sharp. In dark mode, a translucent smoke tint lets scrolling content show through the navbar blur. Every surface becomes opaque when reduced transparency is requested or the browser can't blur backdrops. The site also respects the system's reduced-motion setting. Without JavaScript, the resume content, project descriptions, expandable highlights, and contact links remain available.

## Edit the portfolio

| File | What to change |
| --- | --- |
| [`index.html`](index.html) | Experience, projects, skills, contact links, theme colors, and interactions. Styles and scripts are inline. |
| [`assets/portrait.jpg`](assets/portrait.jpg) | Om's photo, used in the hero and its blurred background. Replace it here or update `--portrait` in `index.html` to point to a different file. |
| [`assets/projects/`](assets/projects/) | Project screenshots in light and dark versions. For DSA desk (`dsa-desk-<light\|dark>-<1920\|960>.webp`), capture the signed-out live site at 1920×1200 in each theme, then save WebP copies at full width and at 960 px wide. For Job Radar (`job-radar-jobs-<light\|dark>.webp`), sign in, crop the Jobs page to the “New openings for today” heading and the Opportunity, Location & experience, and Posted columns, and save the crop at its native size. Keep the file names so `index.html` picks them up; if a crop's size changes, update the image's `width` and `height` in `index.html`. |
| [`assets/projects/local-ai-agent-adapted-preview.png`](assets/projects/local-ai-agent-adapted-preview.png) | User-provided desktop screenshot with portfolio-only branding replacements and a decorative macOS-style frame replacing the Windows title bar. Preserve the adapted-preview disclosure and check replacement images for personal chats, file paths, and credentials before publishing. |

Before publishing, confirm the LinkedIn link in the footer: the resume supplied the handle `om-prakash`, not a full URL. The site does not include a phone number or home address.

## Publish with GitHub Pages

1. Put `index.html`, `assets/`, and `.nojekyll` at the root of the branch you want to publish.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select that branch and **/(root)**, then **Save**. When deployment finishes, use **Visit site** on the Pages settings page.

`.nojekyll` tells Pages to serve the files as written. Any other static host can serve the same files; keep `assets/` next to `index.html` so the portrait and project screenshots load.

## Design references

The original artwork and interactions draw inspiration from [Bruno Simon](https://bruno-simon.com/), [Adrian Hajdin's 3D developer portfolio](https://github.com/adrianhajdin/project_3D_developer_portfolio), and [Arjun R](https://arjunr.dev/). The live-wallpaper idea came from [Naboraj Sarkar's portfolio](https://naborajsarkar-me.vercel.app/); the signal map is original artwork and code.

The employer icons are the site icons published by [Microsoft](https://www.microsoft.com/), [InsuranceDekho](https://www.insurancedekho.com/), and [Cadence PCB Resources](https://resources.pcb.cadence.com/). The footer and project links use [Bootstrap Icons](https://icons.getbootstrap.com/) under the [MIT license](assets/bootstrap-icons-LICENSE.txt). Every icon is served locally or inlined in `index.html`.