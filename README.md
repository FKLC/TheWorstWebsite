# 🏆 TheWorstWebsite

A single-page website engineered to be as annoying as humanly possible.
Completely written by Claude (and only ever slightly modified by me).

---

## 😈 What's inside

| Pattern | Where to find it |
|---|---|
| Cookie banner (Reject pops up a "are you sure?" guilt-trip, but you can still get out of it) | Bottom of screen |
| Autoplay "video" (fake, animated, always muted, unmute button lies) | Hero section |
| Popup modals — only appear when you click something (Shop Now, Unmute, Download, etc.), never on a timer | Various buttons |
| Close (✕) buttons with a *little* friction (occasionally need a second click, with a "that button's sticky" toast) but they always close | Every modal |
| "Subscribe to continue reading" wall that blurs the page after you scroll a bit — closable via the button or the "no thanks" link | Triggers once at 35% scroll |
| Confirmshaming links ("No thanks, I'd rather stay uninformed forever") that still actually dismiss the thing | Modals & subscribe wall |
| Skeleton loading placeholders that never finish loading | "Recommended for you" section |
| Layout shift — surprise ads get injected into the article after 4s and 11s (happens once, not repeatedly) | Mid-article |
| Deliberately messy, badly-sized images — stretched thumbnails, mismatched crops, sloppy margins, a "related articles" grid straight out of an ad network | Throughout the article |
| Scrolljacking that kicks in halfway down the page — once you're past the 50% mark, scrolling is slowed to exactly 50% speed (never reversed or locked) | Second half of the page |
| Infinite-scroll trap — the "🎰 Click Me, Try Your Chance" button in the footer. The moment it scrolls into view, a spinner appears right next to it and a 1.5-second countdown starts. Let the countdown finish and a new long-form article auto-loads; click the button before that and it loads immediately instead — either way, new content keeps appending forever, so the button can never actually be "reached" for good | Footer |
| Sticky top marquee banner + sticky bottom app banner | Top & bottom of viewport |
| Fake push-notification permission prompt, shown once, gone for good once dismissed | Top-right, ~6s after load |
| Live chat widget with an "agent" stuck in an infinite typing loop (closable via the ✕) | Bottom-right bubble |
| Fake countdown timer that silently resets itself when it hits zero | Below hero |
| Fake live viewer counter that randomly fluctuates every 2.5s | Below hero |
| Browser tab title changes to guilt-trip you when you switch tabs | `document.title` |
| Copy/paste/right-click disabled with a passive-aggressive toast | Whole page |
| 3 download buttons that all say "Download" and look equally legitimate — 2 are ads that open a "one more step" popup, only one actually downloads a file | "Get The Full Report" section |
