# Privacy Policy

*Last updated: March 2026*

---

## The Short Version

Selects doesn't collect your data. It doesn't send your photos anywhere. It doesn't know who you are, and frankly, it prefers it that way.

If you're in a hurry: **your photos stay on your device, full stop.** You can stop reading here.

---

## The Slightly Longer Version (Still Pretty Short)

### What Selects Accesses

**Your Photo Library**
Selects asks for access to your photos. This is, as you might imagine, fairly central to the app's entire premise. Without it, Selects is just a dark screen with a typewriter font.

You can grant access to your full library or a specific selection — iOS lets you choose, and Selects respects whatever you decide.

### What Selects Does With Your Photos

Analyses them. On your device. Using Apple's Vision framework, running entirely locally. The AI that detects blur, spots closed eyes, and judges your aesthetic choices never phones home — because it has no home to phone.

Specifically, Selects uses your photos to:

- Group them into clusters of similar shots
- Identify the best photo in each cluster (the "hero")
- Flag blurry, blinky, or low-quality shots
- Tag receipts, screenshots, and documents
- Build a calendar heatmap of your photo history

All of this happens on-device, in memory, during your session. None of it is stored externally.

### What Selects Stores

**Locally, on your device only:**
- A heatmap cache (stored in `UserDefaults`) so the calendar view doesn't have to rebuild every time you open it. This is just a count of photos per day — no photo content, no metadata beyond dates. It's automatically invalidated when your photo count changes.

That's it. That's the list.

### What Selects Does NOT Do

To be absolutely clear, because privacy policies love a good bullet list:

- ❌ Does not upload your photos to any server
- ❌ Does not collect analytics or usage data
- ❌ Does not use third-party SDKs, trackers, or advertising frameworks
- ❌ Does not require an account, login, or email address
- ❌ Does not access the internet at all — there are zero network requests in this app
- ❌ Does not share any data with any third party, because there is no data to share

### Permanent Deletion

When you confirm deletion in the Trash Review screen, Selects permanently removes those photos from your iOS Photos library using the standard `PHPhotoLibrary` API. This is a real, irreversible deletion — the same as if you'd deleted them in the native Photos app. That's why the app makes you confirm twice.

You have been warned. (Warmly, but firmly.)

---

## Children's Privacy

Selects does not knowingly collect any information from anyone, children or otherwise. It collects no information. See above.

---

## Changes to This Policy

If something here ever changes, this page will be updated with a new date at the top. Since the entire policy is essentially "we collect nothing," significant changes seem unlikely — but good intentions deserve documentation.

---

## Questions

If you have questions about privacy, concerns, or just want to tell us about the 3GB you freed up last Tuesday:

📬 **[selects-privacy@shriansh.com](mailto:selects-privacy@shriansh.com)**

---

*Selects is built on the radical premise that a photo app doesn't need to know anything about you to help you clean up your camera roll.*