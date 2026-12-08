# LGTM '27 lightning talks

Two HTML slide decks, published together with GitHub Pages and played as one continuous deck.

**Play both:** https://branonconor.github.io/lgtm27-lightning-talk/

| Page | Path |
|---|---|
| Combined player (Vibes Coding, then Shipping Relentlessly) | [`/`](https://branonconor.github.io/lgtm27-lightning-talk/) — `index.html` |
| Vibes Coding on its own | [`/vibes-coding/`](https://branonconor.github.io/lgtm27-lightning-talk/vibes-coding/) — `vibes-coding/index.html` |
| Shipping Relentlessly on its own | [`/shipping-relentlessly/`](https://branonconor.github.io/lgtm27-lightning-talk/shipping-relentlessly/) — `shipping-relentlessly/index.html` |

The combined player loads each deck in a frame and switches between them without leaving the page, so fullscreen stays on through the handoff. It has one menu (←, slide count, →, Fullscreen) and a Notes button that shows only during Shipping Relentlessly.

Keys: → / ↓ / Space / Page Down for next, ← / ↑ / Shift+Space / Page Up for back, F for fullscreen, N for notes.

Deep links: `/#N` opens overall slide N (1–11 are Vibes Coding, 12–33 are Shipping Relentlessly). `/#slide-N` opens Shipping Relentlessly slide N.

On the standalone pages, going past the last Vibes Coding slide opens Shipping Relentlessly, and going back from its first slide returns to Vibes Coding.

The Vibes Coding video clip is included locally with auto-generated English captions. To preview locally, run `python3 -m http.server 8765` and open http://127.0.0.1:8765/.
