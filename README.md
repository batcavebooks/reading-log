# Batcave Reading Log

A free reading tracker by **@batcavebooks**. Log reads, set a yearly goal, score books with **The Visual Verdict**, and share verdict cards to Instagram, TikTok and WhatsApp.

Each follower's log is saved on their own phone. There are no accounts and no server.

---

## Put it online (one time, about 15 minutes)

Do one step, tick it, then move on. You only need a web browser on your PC.

### Part 1: Unzip
- [ ] 1. Find `batcave-reading-log.zip` in your Downloads.
- [ ] 2. Right-click it and choose **Extract All…**, then **Extract**.
- [ ] 3. A folder opens. Leave it open. You'll need it in Part 3.

### Part 2: Make a GitHub account
- [ ] 4. Go to **github.com** and click **Sign up**.
- [ ] 5. Pick a username. It goes in your app's web address, so `batcavebooks` is ideal.
- [ ] 6. Finish sign-up and verify your email.

### Part 3: Upload the app
- [ ] 7. Click the **+** at the top right, then **New repository**.
- [ ] 8. Repository name: `reading-log`
- [ ] 9. Tick **Public**. Click **Create repository**.
- [ ] 10. Click the link **uploading an existing file**.
- [ ] 11. In the folder from step 3, press **Ctrl + A** to select everything.
- [ ] 12. Drag it all into the GitHub page. Wait until every file shows in the list.
- [ ] 13. Click the green **Commit changes** button.

### Part 4: Switch it on
- [ ] 14. Click **Settings** (top of the repository page).
- [ ] 15. Click **Pages** in the left menu.
- [ ] 16. Under **Branch**, choose **main**, then click **Save**.
- [ ] 17. Wait 1–2 minutes, then refresh the page.
- [ ] 18. Your link appears at the top: `https://YOUR-USERNAME.github.io/reading-log/`

### Part 5: Check it on your phone
- [ ] 19. Open the link on your phone.
- [ ] 20. Tap **+** and search for a book. Covers should appear.
- [ ] 21. iPhone: tap **Share**, then **Add to Home Screen**. Android: tap **⋮**, then **Install app**.

Done. Put the link in your bio.

---

## Update your Batcave TBR (whenever you like)

The **Batcave TBR** tab shows followers what you're reading next. It comes from the file `tbr.json`.

1. Open your repository on github.com and click `tbr.json`.
2. Click the **pencil** icon (Edit).
3. Copy a line, paste it below, and change the title and author:
   `{ "title": "Book title", "author": "Author name", "format": "book" },`
   - The format is `book`, `gn` (graphic novel) or `issue`.
   - Every line needs a comma at the end **except the last one**.
4. Change the `"updated"` date at the top.
5. Click **Commit changes**.

Followers see the new list within a minute or two.

---

## Updating the app later

1. In your repository, click **Add file**, then **Upload files**.
2. Drag in the new files. Files with the same name get replaced. Click **Commit changes**.
3. Click `sw.js`, then the **pencil**, change `batcave-v1` to `batcave-v2` (then `v3` next time), and commit. This makes installed copies update.

Followers' saved logs are never touched by updates.

---

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `tbr.json` | Your Batcave TBR list |
| `manifest.webmanifest` | Lets people install it to their home screen |
| `sw.js` | Makes it work offline |
| `icons/` | App icons (your logo) |

## Good to know
- **Book search** uses Google Books and Open Library (free). Novels and trades are well covered. Single issues are patchy, so the photo option stays.
- **Sharing** opens the phone's share menu with the card attached. Instagram and TikTok ignore the shared text, so the caption is copied for you to paste.
- **Tips** go to https://buymeacoffee.com/batcavebooks
- **Backups:** each follower's log lives only on their phone. The Recap tab has **Copy backup** and **Restore backup** for moving to a new phone.
