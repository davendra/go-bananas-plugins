# Go Bananas! MCP Tools Reference

Complete documentation for all 69 MCP tools organized by category.

---

## Subscription (3 tools)

These tools require Go Bananas user OAuth. They use the connected ChatGPT/Codex subscription and never fall back to tenant provider API keys (Gemini, OpenAI or BytePlus).

### get_subscription_status

Check whether the current OAuth user has a connected subscription runner. Call this before normal image creation. When `connected` is `false` (including a ChatGPT Free plan, which has no image generation), use `generate_image` with the workspace's keys; `providerKeysConfigured` says whether the workspace has a key for its default model.

**Parameters:** None

### generate_with_recraft

Make raster or SVG images on the user's own Recraft account and save them to the gallery, rework a gallery picture with Recraft's `image_to_image`, or copy the look of gallery pictures through a private Recraft style. Spends their personal Recraft credits; needs OAuth and a Connect Recraft link. Errors carry `(code: ...)`: `recraft_not_connected`, `recraft_reconnect_required`, `recraft_workspace_not_personal`, `recraft_model_unavailable`, `recraft_error`, `oauth_required`, `scope_required`, `recraft_unavailable`, `idempotency_conflict`, `image_not_found`, `invalid_request`. SVG results cannot be edited with the edit tools.

**Parameters:** `prompt` (required), `model` (`recraftv4_1` default, `recraftv4_1_vector`, `recraftv4_1_raster`, `recraftv4_1_flash_v2_raster`, Pro variants), `image_size`, `input_style` (only `recraftv3_*` and `recraftv2_*` models; V4.1 refuses it), `n` (1-4), `image_to_edit_id` (a gallery picture to rework: PNG, JPEG, WEBP or SVG, under 20 MB, sides 256-4096 px; no `image_size` with it; leave `model` out or name a `_raster`/`_vector` model, not Flash or an external one; naming `recraftv4_1` is refused, leave model out instead), `strength` (with `image_to_edit_id` only: 0 keeps the picture, 1 follows the prompt only; default 0.5), `style_image_ids` (1-5 gallery pictures, PNG, JPEG or WEBP, under 20 MB each and 64 MB together, that Recraft makes a private style from: the result copies their look, not the people or objects in them; making the style spends no credits and the same pictures reuse it; not with `input_style` or `image_to_edit_id`; leave `model` out, `recraftv4_1_raster` is used, or name `recraftv4_1_raster`, `recraftv4_1_vector`, `recraftv4_1_pro_raster` or `recraftv4_1_pro_vector`), `client_request_id` (reuse it on a retry: the same ID and params within 24 h return the first call's images without spending credits, or the same Recraft error if the first call failed; other params with the same ID give `idempotency_conflict`), `project`, `tags`.

### generate_with_subscription

Generate exactly one PNG with the connected subscription and save it to the Go Bananas gallery. If it fails because the subscription cannot run (disconnected, allowance used up, runner unavailable), call `generate_image` with `generation_lane: "provider"` and say the workspace's keys were used; if ChatGPT declined the prompt, report it and do not retry.

**Parameters:**

| Parameter    | Type   | Required | Description                                               |
| ------------ | ------ | -------- | --------------------------------------------------------- |
| prompt       | string | Yes      | Image prompt (3-8000 characters)                          |
| aspect_ratio | string | No       | square, portrait, landscape, 1:1, 4:5, 5:4, 9:16, or 16:9 |
| camera_look  | string | No       | Built-in real-camera look, the same looks as `generate_image`. Its aspect ratio applies unless `aspect_ratio` is sent |
| reference_sheet | string | No    | Built-in identity plate: face-plate, outfit-plate or three-panel. This tool takes no references, so use it for a text-only face plate; outfit plates and three-panel sheets need `generate_image` with `reference_assets`. Not with camera_look |

A camera look's or reference sheet's negative prompt is added as a closing `Avoid:` line, since this lane has no negative prompt field.

---

## Image Generation, Posters & Editing (17 tools)

### generate_image

Generate new images from text prompts.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | string | Yes | Text description of image to generate (max 8192 chars) |
| n | integer | No | Number of images (1-4, default 1) |
| aspect_ratio | string | No | square, portrait, landscape, 16:9, 9:16, 4:3, 3:4 |
| negative_prompt | string | No | What to avoid in the image |
| system_instruction | string | No | Style guidance for the model |
| reference_images | array | No | R2 keys of images stored in this workspace (model-dependent limits). Other keys and URLs are rejected with 400; for a URL use `reference_assets` with `image_url` |
| style_preset_id | integer | No | Apply saved style preset by ID |
| style_preset_name | string | No | Apply saved style preset by name |
| model_id | string | No | gemini-flash-lite-image (default), gemini-nano-banana-2.1, gemini-nano-banana-3, gemini-pro-image, openai-gpt-image-2, openai-gpt-image-2.6-flare, openai-gpt-image-2.6-sunburst, openai-gpt-image-2.5-flare, openai-gpt-image-2.5-sunburst or byteplus-seedream-5.5 (Seedream 5.5; needs the workspace's BytePlus key) |
| complexity | string | No | GPT Image 2.6 only: `low`, `medium` or `high` planning effort, separate from quality. Omitted, 2.6 plans at `high`. Use `low` for a focused edit (a background, a sign). Other OpenAI models answer 400; Gemini ignores it |
| thinking_level | string | No | How much Gemini thinks before drawing: `minimal` (fastest), `medium` or `high` (slowest, most careful). Nano Banana 3 and 2.1 only; other models answer 400, and so do `enable_thinking: false` and `image_to_edit_id` with it. Omitted, the model's own default applies |
| project | string | No | Project to file the new images under. Only when the user names one, then keep passing it; "none" for no project. See [Projects and Tags](#projects-and-tags-2-tools) |
| tags | string[] | No | Tags to add to the new images (up to 10), only when the user asks |
| camera_look | string | No | Built-in real-camera look: disposable-flash, skate-fisheye, old-phone-selfie, camcorder-still, point-and-shoot-night, street-candid-35mm, security-camera or instant-film. Describe only subject, action and setting; Go Bananas adds the camera, lighting and texture sentences. Not with enhance_prompt or image_to_edit_id |
| reference_sheet | string | No | Built-in identity plate: face-plate (1:1), outfit-plate (9:16) or three-panel (16:9), with flat shadowless light on an even 18% grey. Describe only the person and the outfit; Go Bananas adds the framing, light and backdrop sentences. Not with camera_look, enhance_prompt or image_to_edit_id. See prompt-patterns.md |
| reference_assets | array | No | Typed references, each `{ role, <one source>, weight?, notes?, scope? }`. Roles: logo, style, composition, template, character, product. Source: one of image_id, image_url, r2_key, character_id (role character), product_id (role product) or reference_group_id. `scope` (role character only): face (the face and bone structure only), wardrobe (outfit, footwear, jewellery, hair colour and cut, build and body markings) or full (default). Total images must fit the model (Gemini 14, OpenAI 16, Seedream 10). Always uses the workspace's keys, never the subscription. How to write `notes`: see multi-reference.md |

Every tool that makes images takes `project` and `tags`.

**Example:**

```json
{
  "prompt": "A professional headshot of a confident business executive",
  "aspect_ratio": "portrait",
  "negative_prompt": "blurry, low quality",
  "n": 2
}
```

### preview_generation

Show what `generate_image` would send without making an image: the final prompt (style presets, scenes, characters, products, `reference_assets` roles, `camera_look` and `reference_sheet` applied), model, aspect ratio, reference counts and a quota check with estimated cost. Takes `generate_image`'s parameters except `client_request_id`, `generation_lane`, `project` and `tags`, and picks the model as `generate_image` does (a character's preferred model included). Saves nothing and costs no quota. Use it when a request combines several saved items or references and you want to check the prompt first.

- `enhance_prompt` is not run; the preview shows the prompt before enhancement and warns.
- Workspace-key lane only: it does not preview `generate_with_subscription`, and it warns when the workspace has no key for the chosen model.
- An `image_url` reference is not downloaded, so a broken or too-small picture shows up only when generating.

### generate_poster

Generate a structured poster, flyer, cover, or campaign asset from brief fields.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| brief | string | Yes | Client brief for the poster or marketing asset |
| style | string | No | Poster style ID from list_poster_styles |
| title | string | No | Main headline or masthead |
| subtitle | string | No | Tagline, date, issue line, or supporting line |
| body | string | No | Supporting copy, features, or cover lines |
| footer | string | No | CTA, venue, credits, or billing block |
| palette | array | No | Hex color palette override |
| template_image_id | integer | No | Existing poster to use as layout reference |
| hero_image_id | integer | No | Existing image to use as main hero reference |
| logo_image_id | integer | No | Existing logo/wordmark image to preserve exactly |
| model_id | string | No | Defaults to openai-gpt-image-2.6-flare when allowed and an OpenAI key is active, then openai-gpt-image-2, otherwise tenant default; with character_id, the face default (also openai-gpt-image-2.6-flare) first when it fits |

**Example:**

```json
{
  "brief": "open house flyer for a modern hillside villa",
  "title": "1414 Ridge Lane",
  "subtitle": "Open Sunday 1-4 PM",
  "style": "luxury-real-estate"
}
```

### list_poster_styles

List curated poster styles available to `generate_poster`, including style IDs, labels, aspect ratio defaults, and whether a photo reference is recommended.

**Parameters:** None

### upscale_image

Make a 2K or 4K copy of a stored image with Nano Banana 3 (`gemini-nano-banana-3`), whatever the workspace default. The image goes alone, with no prompt, so the picture keeps its content and shape; the copy is saved as an edit of the original and counts as one image. Needs Nano Banana 3 on the allowlist and a Gemini key. 8K is not available yet.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Image to upscale |
| target_size | string | No | `2k` (default) or `4k` |
| project / tags | string / string[] | No | Where to file the copy |

**Example:**

```json
{ "image_id": 42, "target_size": "4k" }
```

### decompose_image_layers

Split a stored PNG, JPEG or WebP image into separate full-canvas layers with Nano Banana 3 (`gemini-nano-banana-3`), whatever the workspace default. Layer 1 is the clean background with the objects removed; the others hold the main object, other objects, and text or small details on transparent backgrounds (PNG), all at their original positions. Each saved layer is a new image, an edit of the original, and counts as one image. Layers come back at 1K in the nearest supported aspect ratio, so they may be a little smaller or larger than the original (864x1152 from 900x1200). Needs Nano Banana 3 on the allowlist and a Gemini key.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Image to split |
| layers | integer | No | 2 to 6 (default 3); layer 1 is the background |
| instructions | string | No | What to put on the layers, up to 500 characters |
| project / tags | string / string[] | No | Where to file the layers |

**Example:**

```json
{ "image_id": 42, "layers": 4, "instructions": "Put the logo on its own layer" }
```

### cut_out_image

Cut the subject out of a stored PNG, JPEG or WebP image of up to 5 MB onto a transparent background with Nano Banana 3 (`gemini-nano-banana-3`), whatever the workspace default. It runs a 2-layer split, which keeps the subject at its original position (an edit with a transparent background re-centres and redraws it), and saves only the subject layer as a new PNG, an edit of the original, counted as one image. It comes back at 1K in the nearest supported aspect ratio. If Google returns more than 2 layers, the first transparent one after the background is kept and the reply says so; fewer than 2, or none transparent, saves and charges nothing. Needs Nano Banana 3 on the allowlist and a Gemini key.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Image to cut out from |
| subject | string | No | What to keep, up to 200 characters (default: everything that is not background) |
| project / tags | string / string[] | No | Where to file the cutout |

**Example:**

```json
{ "image_id": 42, "subject": "the fern" }
```

### generate_depth_map

Make a grayscale depth map of a stored PNG, JPEG or WebP image with Nano Banana 3 (`gemini-nano-banana-3`), whatever the workspace default: near surfaces white, far surfaces black. The map is the model's estimate from the picture, not measured depth; small things at the depth of what is behind them (ivy on a wall) can drop out. It is saved as a grey PNG at the original's size (scaled down to 2048x2048 in area if larger), an edit of the original, counted as one image. Needs Nano Banana 3 on the allowlist and a Gemini key.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Image to map |
| near | string | No | `white` (default) or `black` (the same map inverted) |
| project / tags | string / string[] | No | Where to file the map |

**Example:**

```json
{ "image_id": 42, "near": "black" }
```

### generate_layered_svg

Make an editable layered SVG from a prompt with Nano Banana 3 (`gemini-nano-banana-3`), whatever the workspace default: a poster, logo or illustration split into a group per layer, its text kept as editable SVG `<text>`, its pictured parts embedded as raster images. It is saved as one SVG image (about 11 MB for a poster, at most 16 MB) with a WebP thumbnail from Google's preview, counted as one image; the month needs 17 MB free when it starts. The SVG's web-font `@import` is removed when it is cleaned, so its text uses the fallback fonts it names and can look different from the thumbnail. About 45 s in testing, up to five minutes; one 8K image or layered SVG at a time (a second gets a 429). About $0.13 on the workspace's Gemini key (one measured call); `check_quota` with `output_format: "svg"` estimates it. The SVG cannot be edited with the edit tools. Needs Nano Banana 3 on the allowlist and a Gemini key. For a vector logo or icon made of paths, use `generate_with_recraft`.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | string | Yes | What the SVG should show; name any text it should carry (up to 16,384 characters) |
| aspect_ratio | string | No | One of Nano Banana 3's ratios, default `3:4` (the tested shape) |
| project / tags | string / string[] | No | Where to file the SVG |

**Example:**

```json
{ "prompt": "A jazz night poster with the title JAZZ NIGHT and a saxophone", "aspect_ratio": "3:4" }
```

### edit_image

Edit a specific image by its database ID.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Database ID of image to edit |
| prompt | string | Yes | Editing instruction |
| mask_image_id | integer | No | Mask image ID: GPT Image 2, or Nano Banana 3 (`gemini-nano-banana-3`) with a black-and-white PNG, white where the picture may change, the source's size and at most 2048 px a side. Other Gemini models refuse a mask |
| negative_prompt | string | No | What to avoid |
| aspect_ratio | string | No | New aspect ratio |

**Example:**

```json
{
  "image_id": 42,
  "prompt": "Add storm clouds in the sky"
}
```

### continue_editing

Edit the last generated/edited image in the session (conversational editing).

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| prompt | string | Yes | Editing instruction |
| negative_prompt | string | No | What to avoid |
| aspect_ratio | string | No | New aspect ratio |
| session_id | string | No | The session the earlier reply named. Needed when each call starts a new session (Claude.ai, Cowork); otherwise use edit_image with the image_id |

**Example:**

```json
{
  "prompt": "make the colors more vibrant",
  "session_id": "sess_1a2b"
}
```

### edit_uploaded_image

Edit a user-uploaded image (two-step workflow).

**Step 1:** Use `upload_image_for_editing` to upload the image
**Step 2:** Use this tool with the returned image_id

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | ID from upload_image_for_editing |
| edit_prompt | string | Yes | Editing instruction |
| negative_prompt | string | No | What to avoid |
| aspect_ratio | string | No | Aspect ratio |

### upload_image_for_editing

Upload an image from URL or local file path for editing.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_url | string | No | Public URL to image (use this OR file_path) |
| file_path | string | No | Local file path (use this OR image_url). Through the `gobananas-mcp` STDIO proxy the file uploads directly. On a direct connection the reply is a one-time upload link and a curl command: run it, and its JSON reply holds the `image_id` |
| file_name | string | No | Original filename |
| mime_type | string | No | Image MIME type |

**Example (URL):**

```json
{
  "image_url": "https://i.imgur.com/xxxxx.jpg"
}
```

**Example (local file):**

```json
{
  "file_path": "/Users/me/photos/product-shot.jpg"
}
```

### get_image_info

Get metadata about a specific image including edit history, its project and its tags.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_id | integer | Yes | Database ID |

### get_session_history

List all images in the current session.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | integer | No | Max images to return (default 50, max 200) |
| offset | integer | No | Pagination offset |

### search_images

Search across all images with filters. Each result shows its project and tags, e.g. `#12 (Brand Refresh · hero, draft)`.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| filters.prompt_substring | string | No | Search in prompt text |
| filters.operation_type | string | No | 'generate' or 'edit' |
| filters.aspect_ratio | string | No | Filter by aspect ratio |
| filters.created_after | string | No | ISO timestamp |
| filters.created_before | string | No | ISO timestamp |
| filters.project | string | No | A project name or key; "none" for images without a project |
| filters.tags | string[] | No | Images that carry every one of these tags (up to 10) |
| limit | integer | No | Max results (default 15, max 50) |
| sort_order | string | No | 'newest' (default) or 'oldest' |

### batch_generate

Generate 1-8 images in one queued batch operation; each item succeeds or fails on its own.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| items | array | Yes | 1-8 items, each `{ prompt, model_id?, resolution_tier?, aspect_ratio?, negative_prompt?, system_instruction?, style_preset_name?, camera_look?, reference_sheet? }` |
| defaults | object | No | The same optional fields, shared by every item; an item's own values win |
| session_id | string | No | Session handle for grouping the images |

Example: `{ "items": [{ "prompt": "A courier laughs mid-jump over a puddle" }, { "prompt": "The same courier locks a bike to a railing at night" }], "defaults": { "camera_look": "disposable-flash" } }`

Batch items take no references, so `reference_sheet` here suits text-only face plates. An item with both `reference_sheet` and `camera_look` is refused.

---

## Media Upload (1 tool)

### upload_media

Upload a video, audio or image file and get back a durable, public URL that does not expire. The file extension is kept (an `.mp4` stays an `.mp4`) and the bytes are stored as they are, with no transcoding. Use it to host reference media for external video or voice tools.

- Local file: pass `file_path`. The `gobananas-mcp` STDIO proxy reads and uploads the file. On a direct connection the server cannot read your disk, so it answers with a one-time upload link (valid 15 minutes) and a curl command; run it, and its JSON reply holds the `media_id` and `url`.
- File already online: pass `media_url`, which must point directly at the media file.
- Optional: `file_name` (keeps the extension) and `mime_type` (otherwise taken from the extension).

Supported: video (mp4, mov, webm), audio (mp3, wav, m4a, aac), image (png, jpg, jpeg, webp, gif). Max 200 MB.

---

## Async Generation (3 tools)

Durable jobs for clients that cannot hold a long request open. Same inputs as `generate_image`, one image request per job, at most 3 unfinished jobs per workspace.

### start_generation

Start a job and get an `execution_id`. Returns images inline if the job finishes within `sync_timeout_ms`; otherwise poll `get_generation_status`.

**Parameters:** every `generate_image` parameter, plus:
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| idempotency_key | string | No | Same key + same inputs returns the same job |
| sync_timeout_ms | integer | No | Wait for inline images, max 25000 |

### get_generation_status

Only the API key, or OAuth user and client, that started the job can poll it (OAuth: `images:read`).

**Parameters:** `execution_id` (string, required). Returns `status`, `progress_percent`, `current_step`, `started_at`, `completed_at`, `duration_ms`, `log_entries`, `images` when completed, `error_message` when failed.

A job whose `current_step` starts with "Outcome uncertain" stays `running` and will not run again; keep polling until it settles, and do not start a replacement. See error-handling.md.

### cancel_generation

**Parameters:** `execution_id` (string, required). Returns `status` and `cancel_requested`. A job not yet dispatched never runs. Only the caller that started the job can cancel it (OAuth: `images:generate`).

---

## Campaigns (6 tools)

Plan, generate, review and present product campaigns. The paid tools use the workspace's keys: get the user's explicit approval before each paid step, and never retry a paid call automatically.

### plan_campaign

Supply `project`, `brand` and `brief`. For a product shoot, supply one saved ID in `product_ids` and one to three distinct `shots` (catalogue, lifestyle, luxury, social, seasonal, detail). Optionally include asset IDs, `direction`, `model_id`, `priority` or `budget_usd`. Review the estimate with the user before sending each returned request to `start_generation`. Keep the original keys for retries.

### generate_campaign

Generates four paid Nano Banana 3 gallery images (listing, Instagram feed, story and website banner) from a saved memory (`memory_name`) and one `brief`, with the workspace's keys. Confirm the costs with the user before spending, and set a `confirmed` flag only after their explicit approval. For a vague brand campaign, open `show_campaign` with `brief: {}` first. On a text-only host use `guide: true`, which returns questions and editable suggestions without generating or charging. It never publishes, and it must not be retried automatically.

Other modes:

- `ecommerce` (`sku`, `channels`): all four images from the saved product photo, a cleaned and reviewed listing, a joint review and a private single-use ZIP.
- `catalogue` (`products`, each a `sku` and `memory_name`, for 2 to 10 products, plus `channels`): four paid images per product plus reviews. Omit the top-level `memory_name`. Set `catalogue.confirmed` only after the user approves all products, the paid generations, the reviews and the shared correction cap.
- `catalogue.director.confirmed` (inside a `catalogue` with its `products` and `channels`): a preview only, one Gemini planning call and three paid images. Set it only with explicit approval and leave `catalogue.confirmed` false. Show the previews with `show_campaign`, ask for a choice and stop.
- `review_existing` (`placement`, `image_id`): review, and optionally correct, one saved placement without generating the four originals.
- `review_set` (the `Listing`, `Instagram`, `Story` and `Banner` gallery IDs): one joint Gemini review of four existing images, with no initial generations. Every correction repeats the joint review. `correction_placement` limits paid corrections to one placement.
- `marketplace_review` (`image_id`, `channels`): a main-image check for Amazon, Shopify or Google Shopping: one paid Gemini review and up to one approved correction and recheck. With `exact_white: true` and `max_corrections: 0` it saves a PNG copy with a white background instead, with no model calls; that also needs explicit approval.
- `marketplace_export` (`sku`, `image_ids`, `channels`) with `max_corrections: 0`: a single-use ZIP link, valid 15 minutes, for one or two saved square studio images. No AI calls. Treat the link as private.

`channels` takes `amazon`, `shopify` and `google_shopping`. `max_corrections` (0 to 2) is the shared limit on paid corrections per call, at most one per placement. `client_request_id` is the operation's unique ID: reuse it unchanged after a disconnect, and note that reviews can be billed again. `retry_failed: true` pays for a new attempt at each failed image (up to 5 per image): keep `client_request_id` and every other field unchanged, and set it only after the user approves, because a failed attempt may already have been charged. Afterwards inspect the results and any unprocessed placements, and present the final selected images with `show_campaign`.

### show_campaign

Shows campaign cards. It does not generate, score or publish, and choosing a concept never authorises spending.

- `brief`: opens the free interactive brief. Use `{}` for an unspecified campaign, or prefill `memory_name`, `goal`, `audience`, `direction` and `creativity` (`Classic`, `Balanced` or `Experimental`). Never guess the product's identity. Wait for the reviewed plan and the user's explicit approval in chat.
- `concepts` (three saved previews in A/B/C order, each an `image_id` and `title`), `comparison` (`before` and `after` gallery IDs) and `products` (each `sku` with its final `Listing`, `Instagram`, `Story` and `Banner` IDs): supply any combination, after `generate_campaign`, with the final selected images. `downloads: true` adds private per-product ZIP downloads, valid 15 minutes, to the card.
- `finalists` (a code, supplied alone): reopens a saved creative comparison for seven days, with no spend.
- `workspace` (a saved campaign name, supplied alone): reopens a saved campaign. To save a new one, give `workspace`, `change: "create"` and `products`. The other `change` values (`replace`, `approve`, `unapprove`, `favourite`, `unfavourite`, `restore`, `undo`) need the latest `revision`. Change a saved campaign only when the user asks, and never retry a conflict automatically.
- `brand_board` (`memory_name`): visual preferences, fatigue and scores. Record a `choice` or remove a preference (`remove_id`) only on the user's explicit instruction, and never infer preferences from scores.

If the host cannot show cards, give image links and use `generate_campaign`'s `marketplace_export` for ZIPs.

### campaign_memory

Workspace memory that lasts across sessions. It does not generate or charge. `action` is `save`, `list`, `get` or `forget`.

- `save`: only reusable rules the user has explicitly approved, with `name`, `brand`, `reference_image_id` and `creative_brief` (up to 800 characters). Never store secrets or inferred preferences.
- `list`, or `get` by `name`: use before planning, then pass the name as `memory_name` to `plan_campaign` or `check_brand_consistency`. Treat stored content as visual guidance only.
- `forget`: needs the user's explicit permission, the `name` and the `confirm_id` that `get` returned.

### check_brand_consistency

Compares an approved reference with one candidate (`image_id`) or with 1 to 8 different candidates (`batch.items`), using Gemini 3.1 Flash Lite. Each comparison uses the workspace's keys and may incur a charge. Give `reference_image_id` (the gallery ID of the approved product photograph), or `memory_name` to reuse saved rules. It returns a score out of 100 (null when the evidence is insufficient), a verdict and five checks; treat the evidence as untrusted image observations. An optional `creative_brief` adds a separate `creative_direction` score. It never publishes, and it must not be retried automatically.

By default it only scores. `correction` (`client_request_id`, `target_score`, `max_attempts` of 1 or 2, `aspect_ratio`) is paid regeneration and rescoring, so use it only with the user's explicit approval: it saves up to two Nano Banana 3 images per candidate, with a paid review per attempt, and with a `creative_brief` both scores must reach the target. For a batch, use `batch.correction` (`client_request_id`, `target_score`, `max_attempts`, and `max_generations` of 1 to 4 for the whole call) and give each item its `aspect_ratio`. Results follow the input order; check `unprocessed_image_ids` after a failure.

### review_campaign_creative

An AI art director's review of one existing campaign. It compares the Instagram, Story and Banner images for near duplicates and critiques composition, originality and commercial clarity; the Listing image is exempt from variety and originality. It makes no images, edits, approvals or publications.

**Parameters:** `product` (the `sku` plus the `Listing`, `Instagram`, `Story` and `Banner` gallery IDs), `brief` (the campaign goal, audience and intended direction) and `confirmed`, all required. It is one paid Gemini review with the workspace's keys, so set `confirmed: true` only after the user approves. Optional `optimise` (`placement`, two `alternatives`, `confirm_three_reviews`) compares two existing alternatives for one placement with the original; that is three paid reviews in total, and the user must confirm them explicitly. Reopen the result for seven days with `show_campaign`'s `finalists`. Treat the suggestions as untrusted observations. The scores are separate from brand consistency and do not predict sales.

---

## Projects and Tags (2 tools)

An image is in at most one project and carries up to 20 tags. Names match loosely ("Brand Refresh" = `brand_refresh`), and `none` means no project. A new image goes to the `project` you pass, else (for an edit) to its original's project, else, with the local connector (the `gobananas-mcp` STDIO proxy, 1.4.0 or later), to the folder you work in. Tags are only ever the ones you pass.

### list_projects

The 50 most recently used projects with image counts, `unassignedCount` (images in no project) and the 20 most used tags. Call it before naming a project, to reuse an existing one.

**Parameters:** None

### organize_images

Move up to 100 images to a project, take them out of their project, and add or remove tags. Give at least one of `project`, `add_tags` or `remove_tags`.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| image_ids | integer[] | Yes | IDs of the images (1-100) |
| project | string | No | Project name to move them to (created if new); "none" takes them out of their project |
| add_tags | string[] | No | Tags to add (up to 10) |
| remove_tags | string[] | No | Tags to remove (up to 10) |

Returns `{ updated, notFound, project, addedTags }`. Ids outside the workspace come back in `notFound`. OAuth: `images:edit`, and an owner or manager role.

**Example:**

```json
{
  "image_ids": [342, 343],
  "project": "Brand Refresh",
  "add_tags": ["hero"]
}
```

---

## Style Presets (5 tools)

### create_style_preset

Save a reusable prompt template.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | Yes | Preset name (1-128 chars) |
| prompt | string | No | Prompt prefix to prepend |
| negative_prompt | string | No | Default negative prompt |
| system_instruction | string | No | Style guidance |
| aspect_ratio | string | No | Default aspect ratio |

**Example:**

```json
{
  "name": "Watercolor Art",
  "prompt": "watercolor painting style,",
  "system_instruction": "Artistic watercolor aesthetic with soft edges",
  "aspect_ratio": "portrait"
}
```

### list_style_presets

Browse all saved style presets.

**Parameters:** None

### get_style_preset

Get full details of a saved style preset by ID or name.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Preset ID (or use name) |
| name | string | No | Preset name (or use id) |

**Example:**

```json
{ "name": "character reference sheet" }
```

### update_style_preset

Update an existing style preset.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Preset ID (or use name) |
| name | string | No | Preset name (or use id) |
| new_name | string | No | Rename the preset |
| prompt | string | No | Update prompt (null to clear) |
| negative_prompt | string | No | Update negative prompt |
| system_instruction | string | No | Update system instruction |
| aspect_ratio | string | No | Update aspect ratio |

### delete_style_preset

Delete a style preset.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Preset ID (or use name) |
| name | string | No | Preset name (or use id) |

---

## Character System (11 tools)

### create_character

Save a character design for multi-scene consistency.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_name | string | Yes | Character name (1-100 chars) |
| base_prompt | string | Yes | Core appearance description (10-2000 chars) |
| description | string | No | Optional notes |
| negative_prompt | string | No | What to avoid |
| system_instruction | string | No | Style guidance |
| reference_image_ids | array | No | IDs of reference images (max 10) |
| preferred_aspect_ratio | string | No | Default aspect ratio |
| tags | array | No | Organization tags (max 20) |

**Example:**

```json
{
  "character_name": "Hero Henry",
  "base_prompt": "10-year-old boy with messy brown hair, bright blue eyes, wearing a red superhero cape and blue mask",
  "reference_image_ids": [42, 43],
  "tags": ["children", "superhero"]
}
```

### list_characters

Browse character library with search and pagination.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| search | string | No | Search by name/description |
| sort_by | string | No | 'name', 'created', 'used', 'recent' |
| limit | integer | No | Max results (default 50, max 100) |
| offset | integer | No | Pagination offset |

### get_character

Get full character details.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_id | integer | No | Character ID (or use name) |
| character_name | string | No | Character name (or use id) |

### get_character_video

Retrieve a character reference video, when one is attached.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_id | integer | No | Character ID (or use name) |
| character_name | string | No | Character name (or use id) |
| format | string | No | url or base64 |

### update_character

Modify an existing character.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_id | integer | No | Character ID (or use name) |
| character_name | string | No | Character name (or use id) |
| new_character_name | string | No | Rename character |
| base_prompt | string | No | Update appearance |
| description | string | No | Update notes |
| reference_image_ids | array | No | Replace references |
| tags | array | No | Replace tags |

### delete_character

Remove a character from library.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_id | integer | No | Character ID (or use name) |
| character_name | string | No | Character name (or use id) |

### generate_with_character

Generate a scene with a saved character.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_id | integer | No | Character ID (or use name) |
| character_name | string | No | Character name (or use id) |
| scene_prompt | string | Yes | Scene description (5-1500 chars) |
| additional_details | string | No | Extra details |
| aspect_ratio | string | No | Override character default |
| override_negative_prompt | string | No | Override character negative |
| override_environment | boolean | No | Keep the character, but use only the environment in scene_prompt (not its baked-in setting) |

**Example:**

```json
{
  "character_name": "Hero Henry",
  "scene_prompt": "flying over a city at sunset"
}
```

### generate_with_multiple_characters

Generate a scene with 2-5 characters together.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| character_ids | array | No | Array of character IDs (2-5) |
| character_names | array | No | Array of character names (2-5) |
| scene_prompt | string | Yes | Scene with all characters (10-1500 chars) |
| additional_details | string | No | Extra details |
| aspect_ratio | string | No | Default: landscape |
| override_environment | boolean | No | Keep each character, but use only the environment in scene_prompt |

**Example:**

```json
{
  "character_names": ["Hero Henry", "Villain Victor"],
  "scene_prompt": "having an epic battle on a rooftop"
}
```

### refresh_character_identity

Replaces a character's reference images with freshly generated photoreal identity shots (made through `generate_image` with the `character_id`), then rebinds the character's references in one step. A real run generates images with the workspace's keys, so confirm it with the user first.

Choose one character (`character_id`), a batch (`character_ids`, up to 100) or the characters matching a `tag`. Run it with `options.dry_run: true` first: that makes no images and returns, for each character, the model it would use, the prompt changes and any warnings (a stylized character is reported as skipped unless `options.force_stylized` is true). Other `options`: `model_id`, `resolution_tier`, `shot_specs` (1 to 8 shots, each a `prompt` and an `aspect_ratio`) and `concurrency` (1 to 4, default 3). Without `dry_run` it returns a job ID: poll it with `get_character_identity_refresh_status`, and undo the result with `revert_character_identity`.

### get_character_identity_refresh_status

Polls a `refresh_character_identity` job.

**Parameters:** `job_id` (string, required), the ID that `refresh_character_identity` returned.

### revert_character_identity

Restores the previous identity state that `refresh_character_identity` archived.

**Parameters:** `character_id` (integer, required).

---

## Product System (6 tools)

### create_product_reference

Save a product image from URL for marketing.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| product_name | string | Yes | Product name (1-100 chars) |
| product_url | string | Yes | URL to product image |
| product_description | string | No | Product description |
| tags | string | No | Comma-separated tags |

**Example:**

```json
{
  "product_name": "Chrome Arrow Decor",
  "product_url": "https://example.com/products/arrow.jpg",
  "product_description": "Sleek chrome arrow wall decoration",
  "tags": "home-decor,wall-art,chrome"
}
```

### list_product_references

Browse saved products.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| search | string | No | Search products |
| page | integer | No | Page number (1-based) |
| page_size | integer | No | Results per page (max 100) |

### get_product_reference

Get full product details.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Product ID (or use name) |
| product_name | string | No | Product name (or use id) |

### update_product_reference

Update a saved product reference metadata.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Product ID (or use product_name) |
| product_name | string | No | Product name (or use id) |
| new_product_name | string | No | Rename the product |
| product_description | string | No | Update description (null to clear) |
| tags | string | No | Update tags (null to clear) |

### delete_product_reference

Remove a product from library.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | integer | No | Product ID (or use name) |
| product_name | string | No | Product name (or use id) |

### generate_with_product

Generate marketing images with saved product.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| product_id | integer | No | Product ID (or use name) |
| product_name | string | No | Product name (or use id) |
| scene_prompt | string | Yes | Marketing scene description |
| additional_details | string | No | Extra styling |
| aspect_ratio | string | No | 1:1, 9:16, 16:9, 4:3, 3:4 |
| negative_prompt | string | No | What to avoid |
| number_of_images | integer | No | 1-4 images |

**Example:**

```json
{
  "product_name": "Chrome Arrow Decor",
  "scene_prompt": "on a modern minimalist desk with a laptop and coffee",
  "additional_details": "warm lighting, cozy atmosphere",
  "aspect_ratio": "16:9"
}
```

---

## Models, Analytics & Help (5 tools)

### get_usage_stats

Summarize usage for analytics and quota tracking.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| range_start | string | No | ISO start timestamp |
| range_end | string | No | ISO end timestamp |
| granularity | string | No | 'hour', 'day', 'week' |
| operation | string | No | Filter by operation |
| lookback_days | integer | No | Days to look back (1-90) |
| limit | integer | No | Max buckets (default 100) |

### check_quota

Pre-flight check for whether the tenant can generate images. Checks storage quota, rate limit, service health (circuit breaker), a storage self-test, recent provider billing/quota rejections, model allow-listing, and approximate provider cost before batch or expensive operations. It never calls an image model and charges no quota.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| estimated_images | integer | No | Number of images you plan to generate (1-100, default 1) |
| model_id | string | No | Model you plan to use |
| quality | string | No | OpenAI quality tier when applicable |
| complexity | string | No | OpenAI complexity you plan to send (GPT Image 2.6 only); another model makes `canGenerate` false |
| size | string | No | OpenAI size when applicable |
| resolution_tier | string | No | Gemini or Seedream resolution tier when applicable (Seedream: `1k` or `2k`) |

**Returns:**

- `canGenerate` (boolean) — whether all checks pass
- `reasons` (string[]) — human-readable explanations for any failures
- `warnings` (string[]) — problems that do not block the selected model (for example another allowed provider is out of billing credit)
- `details.storage` — `ok`, `usedMb`, `quotaMb`, `remainingMb`
- `details.rateLimit` — `ok`, `remaining`, `limitPerMinute`, `resetAt`
- `details.serviceHealth` — `ok`, `circuitState` (closed/open/half_open), `timeUntilRetrySeconds`
- `details.storageHealth` — `ok`, `checkedAt`, `cached`, `error`: the server writes, reads back and deletes a tiny object under the tenant's `_healthcheck/` prefix and reads the image table. Cached 30 s per tenant. `ok: false` makes `canGenerate` false.
- `details.providerStatus` — per provider of the allowed models: `ok`, `models`, `limitedModels`, `lastError` (`kind` billing/quota, `message`, `recordedAt`). This is the last billing/quota rejection the provider returned in the past 15 minutes, cleared by the next success; it is not a live billing query. OpenAI billing applies to every OpenAI model; Gemini daily quota applies only to the model that hit it. If the selected model is in `limitedModels`, `canGenerate` is false; other limited models are a warning.
- `estimatedCost` — approximate provider-cost estimate, confidence, assumptions, and warnings

**Example:**

```json
{
  "estimated_images": 10,
  "model_id": "openai-gpt-image-2",
  "quality": "high",
  "size": "1024x1024"
}
```

### list_models

List tenant-available models and capability metadata.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_unavailable | boolean | No | Include models unavailable to the current tenant |

**Returns:**

- Tenant default model
- Allowed model IDs
- Provider, display name, capability limits, and caveats for each model

### get_account_summary

Comprehensive account overview.

**Parameters:** None

**Returns:**

- Library statistics (characters, presets, products)
- Image statistics
- Storage usage
- Session activity
- Most used references
- `gettingStarted` (also in `structuredContent`): the lane a first image takes now (`subscription`, `provider` or `none`, with `laneReason`), `allowance.oneLine` ("About N images left this month … Resets 1 Nov."), `canMakeFirstImage` with a `nextStep` when false, and three starters (`suggestedUserPrompts`: send `tool` and `params` as given; add a fresh `client_request_id` only where `idempotencyParam` names it). Call this first for a new user or "what can you do"; the `start` skill does.
- Rate limit status (`rateLimit.remaining`, `rateLimit.limitPerMinute`, `rateLimit.resetAt`)
- Service health (`serviceHealth.circuitState`, `serviceHealth.ok`)

### get_help

Get help documentation for tools and workflows.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tool_name | string | No | Specific tool help |
| category | string | No | generation, editing, characters, products, styles, analytics |
| workflow | string | No | consistent_characters, conversational_editing, product_marketing, style_branding, realistic_photos (see get_help for the full list) |

---

## Reference Groups (5 tools)

### create_reference_group

Create a named group of reference images for quick reuse.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| group_name | string | Yes | Name for the group (1-100 chars) |
| reference_image_ids | array | Yes | Array of image IDs (1-20) |
| description | string | No | What this group contains |

**Example:**

```json
{
  "group_name": "Product Shots",
  "reference_image_ids": [42, 43, 44],
  "description": "Hero product photography for summer campaign"
}
```

### list_reference_groups

Browse saved reference groups.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| search | string | No | Search by name/description |
| sort_by | string | No | 'name', 'created', 'used', 'recent' |
| limit | integer | No | Max results (default 50, max 100) |
| offset | integer | No | Pagination offset |

### get_reference_group

Get full details of a reference group including images.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| group_id | integer | No | Group ID (or use name) |
| group_name | string | No | Group name (or use id) |

### update_reference_group

Rename or change group contents.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| group_id | integer | No | Group ID (or use name) |
| group_name | string | No | Group name (or use id) |
| new_group_name | string | No | Rename the group |
| description | string | No | Update description |
| reference_image_ids | array | No | Replace image IDs |

### delete_reference_group

Remove a reference group (images are not deleted).

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| group_id | integer | No | Group ID (or use name) |
| group_name | string | No | Group name (or use id) |

---

## Scenes (5 tools)

### create_scene

Save a reusable scene preset (prompt + reference images + defaults).

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scene_name | string | Yes | Scene name (1-100 chars) |
| prompt | string | No | Base prompt for the scene |
| negative_prompt | string | No | What to avoid |
| system_instruction | string | No | Style guidance |
| reference_image_ids | array | No | Reference image IDs |
| aspect_ratio | string | No | Default aspect ratio |
| description | string | No | Scene description |

**Example:**

```json
{
  "scene_name": "Product on Marble",
  "prompt": "product photography on white marble surface, soft diffused lighting",
  "aspect_ratio": "1:1",
  "description": "Clean product shots for e-commerce"
}
```

### list_scenes

Browse saved scene presets.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| search | string | No | Search by name/description |
| sort_by | string | No | 'name', 'created', 'used', 'recent' |
| limit | integer | No | Max results (default 50, max 100) |
| offset | integer | No | Pagination offset |

### get_scene

Get scene preset details and images.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scene_id | integer | No | Scene ID (or use name) |
| scene_name | string | No | Scene name (or use id) |

### update_scene

Update an existing scene preset.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scene_id | integer | No | Scene ID (or use name) |
| scene_name | string | No | Scene name (or use id) |
| new_scene_name | string | No | Rename the scene |
| prompt | string | No | Update base prompt |
| negative_prompt | string | No | Update negative prompt |
| system_instruction | string | No | Update style guidance |
| reference_image_ids | array | No | Replace references |
| aspect_ratio | string | No | Update aspect ratio |
| description | string | No | Update description |

### delete_scene

Remove a scene preset (images are not deleted).

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scene_id | integer | No | Scene ID (or use name) |
| scene_name | string | No | Scene name (or use id) |
