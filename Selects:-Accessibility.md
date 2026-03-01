# Accessibility

Selects is built to work for everyone — including users who rely on VoiceOver, Dynamic Type, or Reduce Motion. Here's what's supported.

---

## VoiceOver

The entire app is navigable with VoiceOver enabled. Every interactive element has a meaningful spoken label — no more "square grid two by two" and "xmark" being read aloud at you.

### Main Deck

The photo deck is the heart of the app, and its core interaction — swipe up to discard, swipe down to keep — is fully accessible via **VoiceOver Custom Actions**. When VoiceOver focus lands on a card, swipe up with two fingers to reveal:

- **Discard** — sends the cluster to the Trash Holding Pen
- **Keep** — sends the cluster to the Keep Bin
- **Default action** (double-tap) — opens the cluster detail view, or full-screen viewer for single photos

Each card announces the number of photos in the cluster and the date it was taken. Filter pills announce whether they're currently active. The album selector tells you which album you're in and hints that you can change it.

### Cluster Detail

Each photo in the cluster detail grid is a focusable button that announces its full state: whether it's the AI-selected hero shot, whether it's currently selected to be kept, and any AI findings (blur, closed eyes, document detected, high aesthetic score). The action button at the bottom reads out exactly what will happen — "Keep 3 and bin 2", "Delete all", etc.

Long-pressing to open a photo full-screen is also available as a named accessibility action: **View full screen**.

### Trash Holding Pen & Keep Bin

Every photo cell in both review screens is a focusable button that announces its selection state. Each cell also exposes a **View full screen** custom action as an alternative to long-press. The confirmation buttons describe their exact consequence — "Permanently delete 5 photos. This action cannot be undone." — because no one should accidentally nuke their camera roll.

### Archive Heatmap

Every day cell in the heatmap is a tappable button. VoiceOver reads the full date and photo count ("March 5, 14 photos") and hints that double-tapping will browse photos from that day. Empty placeholder cells are hidden from the accessibility tree entirely. The library analysis progress bar announces its percentage as a value. The Jump overlay buttons describe their actions clearly.

### Full Screen Viewer

The Close button is labelled "Close". The Favorite button announces its current state — "Add to favorites" or "Remove from favorites" — so you always know what a tap will do.

### Status HUDs

Both floating HUDs on the main deck announce their full context:
- *"Trash holding pen, 5 items, 17.5 megabytes — double-tap to review and confirm deletion"*
- *"Keep bin, 3 photos — double-tap to review kept photos"*

---

## Dynamic Type

All text in Selects scales with your preferred reading size set in **Settings → Accessibility → Display & Text Size → Larger Text**.

The American Typewriter titles scale relative to the system title style. All monospaced labels and body text use semantic text styles (`.callout`, `.caption`, `.body`, etc.) rather than fixed point sizes, so they grow and shrink proportionally with your system preference.

---

## Reduce Motion

If you have **Reduce Motion** enabled in **Settings → Accessibility → Motion**, the card throw animations are skipped. When you discard or keep a cluster, the action takes effect immediately rather than playing the fly-off animation. All other animations in the app use standard SwiftUI transitions which iOS automatically reduces when this setting is active.

---

## What We Don't (Yet) Support

In the spirit of transparency:

- **Light mode / high contrast**: Selects is currently dark mode only. We know this isn't ideal for all users. Light mode and high contrast support are on the roadmap.
- **Switch Control / Full Keyboard Access**: The app is primarily gesture-driven. While VoiceOver custom actions cover the main interactions, full Switch Control optimisation hasn't been done yet.

---

## Feedback

If you hit an accessibility issue, please let us know. We'd genuinely like to fix it.

📬 **[selects-support@shriansh.com](mailto:selects-support@shriansh.com)**

Please include your iOS version, which feature you were trying to use, and what assistive technology you had enabled. The more detail, the faster we can help.