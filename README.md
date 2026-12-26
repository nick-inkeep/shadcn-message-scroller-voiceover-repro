# MessageScroller and VoiceOver

Two small pages for a report about `MessageScroller` from `@shadcn/react` 0.3.1 and VoiceOver on macOS.

- [`index.html`](https://nick-inkeep.github.io/shadcn-message-scroller-voiceover-repro/?older=40): the component as it is.
- [`workaround.html`](https://nick-inkeep.github.io/shadcn-message-scroller-voiceover-repro/workaround.html?older=40): `aria-live="off"` on `MessageScroller.Content`, and a separate `role="status"` element for the new message.

`older` in the address sets how many messages the list starts with. Turn VoiceOver on (Cmd+F5), click the text box and press Enter. 1.2 seconds later a new message joins the list.

| Messages before | `index.html` | `workaround.html` |
|---|---|---|
| 10 | announced | announced |
| 23 | announced | not tried |
| 24 | silent | not tried |
| 40 | silent | announced |

Two tries each, in Chrome for Testing 159 on macOS 26.6.2.
