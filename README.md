# reels-mailbox

Drop a reel here and it gets posted to Instagram.

Instagram's API doesn't take a file upload from a script; it takes a public link to the video and downloads it from there. This repo is that public link. The automation that does the posting lives in a separate private repo, which also holds the Instagram token.

**Everything in this repo is public, including reels that haven't been posted yet.** Don't put anything here you aren't ready to share.

## How to send a reel

Put two files in `inbox/` with the same name:

| File | What it is |
| --- | --- |
| `inbox/<name>.mp4` | The video |
| `inbox/<name>.txt` | The caption (optional; plain text, hashtags included) |

Example:

```
inbox/2026-12-06-morning-run.mp4
inbox/2026-12-06-morning-run.txt
```

Reels go out in filename order, so start names with a date or number to control the order. Once a reel is live, the automation moves both files to `posted/` so it never goes out twice.

## Video checklist

- MP4, H.264 video, AAC audio
- Vertical, 9:16 (1080 × 1920 is a safe choice)
- **Under 100 MB.** GitHub rejects bigger files, and Git LFS links won't work.
- Caption: at most 2,200 characters and 30 hashtags

Instagram's full Reels requirements are in Meta's [content publishing docs](https://developers.facebook.com/docs/instagram-platform/content-publishing).

## Links Instagram fetches

For a file at `inbox/<name>.mp4`:

- GitHub Pages (preferred, serves the file as `video/mp4`):
  `https://pranav-b13.github.io/reels-mailbox/inbox/<name>.mp4`
- Raw file (works without Pages, but is served as `application/octet-stream`):
  `https://raw.githubusercontent.com/Pranav-B13/reels-mailbox/main/inbox/<name>.mp4`

Both links work only while the repo is public.
