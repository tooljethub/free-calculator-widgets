# Zero-Dependency Widget Rule

Every file in `widgets/` is a single, self-contained HTML file:

- **No libraries, no CDN, no build step.** Plain HTML, CSS, and vanilla
  JavaScript only, so a widget works offline and inside any host page.
- **No tracking, no account, no API key.** Numbers entered in a widget stay
  in the visitor's browser.
- **Worked example pre-filled.** Defaults, the visible result, and any
  formula text must agree.
- **Attribution stays.** Keep the visible "Powered by ToolJet Hub" link.

## Where animation is allowed

Animation is a demo-page extra, never a widget dependency.
`examples/animated-demo.html` may load a pinned animation library
(anime.js 3.2.2, MIT, via cdnjs) to show a count-up around a widget,
provided that:

1. the widget file itself is unchanged and still dependency-free;
2. the final value is present in the HTML, so the page is correct with
   JavaScript off or the CDN unreachable;
3. `prefers-reduced-motion` disables the movement; and
4. the demo is labelled demo-only, so nobody copies the script into a
   production widget by mistake.

If a future widget genuinely needs a library, that is a new product
decision for the owner — not a quiet exception to this rule.
