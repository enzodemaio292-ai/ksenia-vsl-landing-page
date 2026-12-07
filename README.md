# Ksenia Popova: VSL Landing Page (GoHighLevel)

The VSL funnel page for Satori Health: headline, the sales video, the "Book your audit call" buttons, the about section, who it's for, and the FAQ.

## What's in here

| File | What it is |
|---|---|
| `ghl-custom-code.html` | **The file you paste into GoHighLevel.** One self-contained block: all styling, the video player and the copy. |
| `index.html` | The same page wrapped as a normal web page, so you can open it in a browser to preview it. |

## Put it into GoHighLevel (about 5 minutes)

1. In GoHighLevel go to **Sites → Funnels** (or **Websites**) and open your funnel, or create a new one. Add a step and choose **Blank** as the page.
2. Click **Edit** on the page to open the builder.
3. Add a **Section** set to **Full Width**, then a **1-column Row**. In the section and row settings, set all padding and margins to **0** so the page runs edge to edge.
4. From **Elements**, drag a **Custom JS/HTML** element (called "Code" in some accounts) into that row.
5. Open `ghl-custom-code.html` here on GitHub, click the **Copy raw file** button (the two-squares icon at the top right of the code), and paste everything into the element's code box. Click **Save** on the element.
6. **Preview**, check on desktop and on mobile, then **Save** and **Publish**.

Nothing else is needed: fonts load from Google Fonts and the video streams from Vimeo.

## Things you may want to change

All of these are plain text inside `ghl-custom-code.html`; use the code box's search (Ctrl+F / Cmd+F) to find them.

- **Booking link.** Every "Book" button goes to `https://calendly.com/ksenia-popova/rootcauseaudit`. To use a GoHighLevel calendar instead, replace that link (it appears 3 times) with your GHL calendar or booking page URL.
- **The video.** It plays from Vimeo, video ID `1230439137`. To swap the video, replace that number with the new Vimeo video's ID. In Vimeo, the video's privacy must allow embedding on your domain.
- **Footer links.** The footer mentions the Terms Of Service and Privacy Policy. If you want those to be links, point them at your pages.

## How the video behaves

The video autoplays silently on loop with a **"Tap to unmute"** button. Tapping it restarts the video from the beginning with sound and shows simple controls (play/pause, back 10 seconds, mute, progress bar). Browsers block autoplay with sound, which is why it starts muted.

## If something looks off

- **Gaps at the sides or top:** the section or row still has padding. Set it to 0 and make the section Full Width.
- **Video not showing:** check the video's Vimeo privacy settings allow embedding on your domain.
- **The page looks unstyled in the builder:** the editor preview can differ; check with **Preview** or on the live page.
