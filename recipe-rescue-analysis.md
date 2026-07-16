# Recipe Rescue — project analysis

## 1. Agenda

Recipe Rescue is a proof-of-concept chatbot that answers one question: *what can I cook with what's already in my kitchen?* The person types a loose list of ingredients, presses "Cook," and gets back one short, doable recipe written in the voice of a diner short-order cook.

The build had three goals working together:

- **Demonstrate a genuinely LLM-powered tool**, not a scripted lookup. Every recipe is generated live by a call to the Claude API (`claude-sonnet-4-6`) at request time — there's no canned recipe database or if/else logic behind the output.
- **Give the interaction a strong, specific visual identity** rather than a generic chat-bubble UI, so the "diner" concept is legible at a glance.
- **Keep the whole thing a single, portable file** — one `.html` file with no build step, so it can run as a Claude artifact, be opened directly in a browser, or be dropped into a static host with minimal changes.

## 2. Design approach

The visual direction was built around a chalkboard diner menu rather than a conventional chat window, since the brief (a fridge-to-recipe tool) has an obvious real-world analog: a short-order cook scrawling the day's special on a board behind the counter.

**Palette** — a matte chalkboard green-black (`#253830` → `#1c2b25` gradient) instead of the near-black/near-cream defaults that AI-generated UIs tend to fall back on, with a warm wood-tone border (`#6b4c34` / `#4a3323`) standing in for the board's frame. Accent colors are chalk-yellow (`#e3c877`) for tickets and a dusty chalk-red (`#cf6b5f`) for the action button and labels — both read as "drawn in chalk," not as flat UI color.

**Type** — three fonts, each doing a different job rather than one font stretched across every role:
- `Permanent Marker` for the board title and the Cook button — the bold, hand-scrawled voice of the menu itself.
- `Kalam` for the recipe text and the input field — a looser handwriting face for the "written in the moment" feel of an order and its response.
- `Special Elite` (a typewriter face) for the order-ticket metadata and the footer line — evoking a printed order slip rather than chalk, which visually separates "the customer's order" from "the cook's answer."

**Signature elements** — a hand-drawn SVG underline swipe beneath the title (rather than a straight `<hr>` or box), and each incoming order rendered as a dashed-border ticket stub labeled "order in," visually distinct from the recipe text that follows it. The recipe itself fades and un-blurs into place (`rr-appear` keyframe) rather than just appearing, to suggest chalk settling rather than a UI element mounting.

This was checked against the generic-AI-output defaults (cream background + serif + terracotta; near-black + single neon accent; broadsheet grid) before building, and deliberately avoided all three in favor of the diner concept.

## 3. Architecture

The file is a single self-contained fragment: one `<style>` block, one HTML block, one `<script>` block. No external JS dependencies, no framework, no build step. Google Fonts are pulled in via `@import` in the stylesheet; everything else is vanilla CSS and DOM APIs.

```
recipe-rescue.html
├── <style>   chalkboard theme, ticket/dish/board styling, animations
├── <div>     board frame → header (title + tagline) → order log → input form
└── <script>  IIFE: DOM refs, system prompt, ticket/dish rendering, API call
```

### HTML structure
- `.rr-board` — the outer frame (wood border, chalkboard gradient background, inset hairline for depth).
- `.rr-log` — a scrolling column that accumulates ticket/dish pairs as the conversation grows; starts with an empty-state prompt (`#rr-empty`) that's removed on first submission.
- `.rr-form` — a `<textarea>` (multi-line, so longer ingredient lists wrap naturally) plus the `Cook` button, styled with a slight rotation for the hand-drawn feel.

### JavaScript logic (`<script>` IIFE)
The whole interaction lives in one `cook()` async function, called on button click or Enter (Shift+Enter still allows a newline in the textarea):

1. Read and trim the textarea value; bail out silently if empty.
2. Render the input as an order ticket (`addTicket`), clear the field, disable the button so a second order can't be fired mid-request.
3. Render a transient "sizzling something up…" placeholder (`addCooking`).
4. Call the Anthropic Messages API directly from the browser:

```javascript
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1000,
    system: SYSTEM_PROMPT,
    messages: [
      { role: "user", content: "Ingredients on hand: " + ingredients }
    ]
  })
});
```

5. Parse `data.content`, join any `text` blocks together, remove the "sizzling" placeholder, and render the result as a dish (`addDish`).
6. On any network/parsing failure, swap in a short in-voice error line instead of a raw error message, then re-enable the button either way (`finally`).

### The system prompt

The entire "personality" of the bot is carried by one string, not by any post-processing of the model's output:

> *You are the short-order cook at a tiny diner called Recipe Rescue... Voice: a warm, no-nonsense short-order cook scrawling on a chalkboard — terse, confident, a little playful, zero fluff or preamble. Format as plain text... a short punchy dish name as the first line, then 3–6 numbered steps... Keep the whole thing under 120 words.*

This does several jobs at once: constrains length (fits the board without scrolling for most answers), constrains format (plain text, no markdown symbols, so it renders cleanly in a `white-space: pre-wrap` block with no markdown parser needed), and sets tone (so the same model that would normally hedge and preamble instead answers like a cook, not an assistant).

## 4. Output

A typical exchange: the person types `eggs, half an onion, leftover rice, hot sauce`, hits Cook, and — after a brief "sizzling something up…" beat — a dish appears, e.g. a fried-rice-and-egg skillet with 4–5 terse numbered steps and a one-line tip, styled in the bold `Kalam` chalk lettering with the fade-and-sharpen entrance animation. Each subsequent order stacks below the previous one, so the board reads like a running log of the night's tickets, oldest at the top.

## 5. Limitations and deployment notes

- **No persistence.** Refreshing the page clears the log; there's no storage layer (by design — kept dependency-free).
- **API key handling is environment-specific.** Inside the Claude artifact sandbox, the `fetch` call to `api.anthropic.com` is authenticated automatically — no key is present in the code. Deployed outside that sandbox (e.g. a static host), the same `fetch` call would need a real API key, which **must not** be hardcoded into client-side JavaScript. A minimal backend (even a single serverless function) should sit between the browser and the Anthropic API to keep the key server-side.
- **No streaming.** Responses arrive as a single completed message rather than token-by-token, which is a fine trade for a ~120-word recipe but would need adjusting for longer outputs.
- **No input validation beyond trimming.** The system prompt does the work of handling odd or sparse ingredient lists gracefully rather than the client code pre-filtering them.

## 6. Possible next steps

- Add a small serverless proxy (e.g. a Vercel/Netlify function) so the project can be deployed with a real, server-held API key and get a shareable URL.
- Persist the order log to `localStorage`/a backend so a session survives a refresh.
- Let the "order in" tickets be edited/resent, so someone can nudge a recipe ("less spicy," "no dairy") without retyping the whole ingredient list.
