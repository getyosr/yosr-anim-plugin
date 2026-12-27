---
name: yosr-anim
description: Create, preview, and render multi-scene explainer animations with Yosr Anim through its MCP server, including English, Arabic, landscape, and portrait videos.
---

# Yosr Anim

Connect to the Streamable HTTP MCP server at `https://anim.yosr.ai/mcp`. No account or API key is required.

## Workflow

1. Call `get_contract` once and follow the returned scene contract. It is the authoritative reference for scene fields.
2. Plan the explanation as a short sequence: introduce the idea, build it step by step, and hold on the conclusion.
3. Write each scene as an inline JSON object and call `validate_scene`. Fix errors and review warnings about overlapping or off-screen content.
4. Call `preview_frame` with a `time` in seconds near the end of each chapter. Check both `16:9` and `9:16` when delivering multiple formats.
5. Call `render_scene`. It returns a delivery URL and a `token`.
6. Call `get_render_status` with that token about every 2 seconds until the status is `ready` or `failed`.
7. Give the user the delivery URL for each video. Tell them that free videos expire after 48 hours and that anyone with the link can view the video and its scene.

If the server is busy or rate-limited, wait before retrying. Keep polling an existing render instead of submitting it again.

## Build multiple scenes

- For one continuous video, use `chapters`, each with a `name`, `duration`, and `draw` list. Put elements that remain visible throughout the video in `shared`.
- Chapter item times are local to that chapter. Use `mark` to align later events with earlier ones.
- For separate videos, such as a series of lessons, render each scene separately and reuse the same theme, typography, and layout.
- Use `coords: "relative"` with `aspect` so the same scene can render in landscape and portrait. The relative origin is the center of the canvas.
- Use `stack` and `place` for layout. Stack children omit their own position.
- Use `pipeline_steps`, `grouped_bars`, and `split_card` for common explanatory layouts.
- Choose either a draw-only scene or a physics scene. Draw-only scenes use `duration` or `chapters`. Physics scenes use `boundary`, `bodies` or `emitters`, and an explicit `max_duration`.

## Languages and formats

- Define translations in `strings`, set a default `lang`, and reference text with `text_key`.
- Render language variants by passing `lang: "en"` or `lang: "ar"` to `preview_frame` and `render_scene`.
- Arabic text is laid out right to left automatically. Add `rtl_flip: true` to stacks and placed items that should mirror.
- Use `math` items for equations. Keep Western numerals when equations contain Latin variables.
- Pass `aspect: "16:9"`, `"9:16"`, or `"1:1"` to change the format of a relative scene.
- Define colors in an inline `theme` object, or declare `themes` in the scene and select one by name.

## Free tier limits

- Up to 30 seconds per scene, followed by a short Yosr Anim end card.
- `fps` up to 30. Omit it to use 30.
- For physics, `physics_hz` up to 120 and a multiple of `fps`. Omit it to use a suitable default.
- Up to 1280 pixels on the long edge, 32 bodies, and 64 draw items.
- Requests up to 256 KiB.
- 15 renders per hour per client IP by default. Up to 8 renders can wait in the queue.
- Free videos carry a watermark. Omit the `profile` argument; the server sets the profile.
- Submit only content that can be shared through an unlisted link.

## Example

```json
{
  "coords": "relative",
  "aspect": "16:9",
  "fps": 30,
  "background": "#090D16",
  "lang": "en",
  "strings": {
    "en": { "intro": "Start with a triangle", "end": "The angles add up to 180°" },
    "ar": { "intro": "ابدأ بمثلث", "end": "مجموع الزوايا ١٨٠ درجة" }
  },
  "chapters": [
    {
      "name": "intro",
      "duration": 3,
      "draw": [
        { "type": "label", "text_key": "intro", "place": { "frame": "center" }, "size": 0.06, "color": "#F8FAFC" }
      ]
    },
    {
      "name": "conclusion",
      "duration": 3,
      "draw": [
        { "type": "label", "text_key": "end", "place": { "frame": "center" }, "size": 0.06, "color": "#F8FAFC" }
      ]
    }
  ]
}
```
