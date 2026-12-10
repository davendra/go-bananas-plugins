---
name: go-bananas
description: "AI image generation using Go Bananas MCP tools. Call get_subscription_status first and use generate_with_subscription when the signed-in user's ChatGPT/Codex subscription is connected; otherwise generate with the workspace's own provider keys without asking. Use for requests to generate, create, or edit images/pictures/photos/art using AI — NOT for code that handles images. Also covers provider-backed Gemini, OpenAI and BytePlus generation, conversational editing, reusable characters/products, batches, style presets, quota, and history."
---

# Go Bananas! Image Generation

AI-powered image generation with Nano Banana 2 Lite, Nano Banana 2.1, Nano Banana 3, Go Bananas! Pro, the OpenAI GPT Image 2, 2.5 and 2.6 models and BytePlus Seedream 5.5, deployed on Cloudflare Workers.

## Subscription-first routing

A connected ChatGPT/Codex subscription is used first, but it is optional: a workspace with its own provider keys (Gemini, OpenAI or BytePlus) generates with them when no subscription is connected.

1. Call `get_subscription_status`.
2. When `connected: true`, call `generate_with_subscription` with the prompt and supported aspect ratio. Return the saved image ID, URL, `source: "chatgpt_subscription"`, and remaining allowance.
3. Otherwise (not connected, still pending, unavailable, a ChatGPT Free plan, or an API-key-only client), use `generate_image` and the other image tools with the workspace's keys. Do not ask the user first and do not tell them to connect ChatGPT.
4. If `generate_with_subscription` fails because the subscription cannot run (runner unavailable, disconnected, allowance used up, image generation not available on the plan), call `generate_image` with `generation_lane: "provider"` and tell the user in your reply that the workspace's own provider keys were used. Without `generation_lane: "provider"`, a session that still shows as connected would send the call straight back to the subscription.
5. If ChatGPT declined the prompt, report that. Do not retry with the workspace's keys.
6. Only when there is no subscription and `providerKeysConfigured` is `false` does `generate_image` refuse. If the refusal names a `model_id` that uses another key the workspace has, and the user did not ask for a particular model, retry once as it says and tell the user which model made the image; otherwise tell the user to connect ChatGPT at `https://gobananasai.com` or add a provider key to the workspace.

This lane requires Go Bananas user OAuth. An API-key-only MCP client has tenant identity but cannot access an individual user's subscription. The subscription runner does not use the tenant's provider API keys and never exposes ChatGPT credentials.

`openai-gpt-image-2` is an OpenAI API model billed through configured provider credentials; it is not the ChatGPT subscription lane.

Editing has no subscription path: `edit_image`, `continue_editing`, `edit_uploaded_image` and the other edit tools use the workspace's keys directly. To make a picture bigger without redrawing it, use `upscale_image` (2K or 4K on Nano Banana 3, the image alone, no prompt; 8K upscaling is not available yet). To split a picture into a clean background and transparent layers, use `decompose_image_layers` (Nano Banana 3, 2 to 6 layers, at 1K). To cut the subject out onto a transparent background, keeping it where it was, use `cut_out_image` (Nano Banana 3, at 1K; name the subject to keep with `subject`). For a grayscale depth map (near white, or `near: "black"`), use `generate_depth_map` (Nano Banana 3, the original's size): it is the model's estimate, not measured depth. For a masked edit on Nano Banana 3, pass `mask_image_id`: a black-and-white PNG of the same size, white where the picture may change, at most 2048 px a side.

For the human CLI, `gb generate` uses the configured `auto` lane. Use `--subscription` to require subscription generation or `--provider` to explicitly use the workspace's own provider keys. Always report the returned `source` and `providerApiUsed` provenance fields.

## Recraft: SVG, logos and icons

Use `generate_with_recraft` when the user wants an SVG (vector) image, a logo, an icon or a Recraft style. It makes images on the user's own Recraft account and **spends their personal Recraft credits**, so name the model you pick and the credit cost it implies: `recraftv4_1_vector` makes an SVG, `recraftv4_1_flash_v2_raster` is the fastest and cheapest (raster only, no style), and the default `recraftv4_1` picks raster or vector itself. External models such as `bytedance_seedreamv5_pro` or `nano_banana_2p1` only work if their Recraft plan includes them. It needs Go Bananas user OAuth and never falls back to the workspace's keys or the ChatGPT lane. SVG results cannot be edited with `edit_image` or `continue_editing`; make a new one instead. To rework a gallery picture in Recraft (raster or SVG), pass its `image_to_edit_id` and a `strength` (0 keeps the picture, 1 follows the prompt only; default 0.5) and leave `image_size` out: the result keeps the picture's ratio and is saved as an edit of it. Leave `model` out or name a `_raster` or `_vector` model: Flash and external models cannot rework a picture, and naming `recraftv4_1` is refused; leave model out instead. To copy the look of the user's own pictures, pass 1 to 5 gallery image IDs (PNG, JPEG or WEBP) as `style_image_ids`: Recraft makes a private style from them in their Recraft account (no credits for the style; the same pictures reuse it) and the result takes the pictures' colours, lines and texture, not the people or objects in them. Not with `input_style` or `image_to_edit_id`; leave `model` out (`recraftv4_1_raster` is used) or name `recraftv4_1_raster`, `recraftv4_1_vector`, `recraftv4_1_pro_raster` or `recraftv4_1_pro_vector`. Pass a `client_request_id` you make up, and reuse it if you send the same request again (for example after a dropped connection): within 24 hours the repeat returns the first call's images and spends no credits. The same ID with another prompt or settings is refused with `idempotency_conflict`. If the first call ended in a Recraft error, the same ID returns that error again; check the gallery and the Recraft account, then use a new ID. Without an ID, an identical call made while the first is still running joins it instead of paying again.

- `recraft_not_connected`: tell the user to open the Go Bananas Dashboard and choose Connect Recraft on the Recraft row, then try again. `recraft_reconnect_required`: choose Reconnect on that row.
- `recraft_workspace_not_personal`: Recraft's active account is a team workspace. Tell them to switch Recraft back to their personal account; Go Bananas only uses personal credits and never switches accounts itself.
- An error that says Recraft may have made the image and charged credits, or that Recraft made images Go Bananas could not save: do not retry. Pass on any Recraft image links it lists and ask the user to check their Recraft account first. The first comes when Recraft got the request but no clear answer came back, for example a timeout, a dropped connection or an unreadable reply. Cancelling after the request reached Recraft does not stop it: Recraft still makes and charges for the images, and Go Bananas saves them to the gallery once Recraft's reply comes back.
- `oauth_required`: an API-key client cannot use it; Recraft needs a signed-in user. `scope_required`: the OAuth grant lacks `images:generate` or `recraft:generate` ("Spend your own Recraft credits" on the consent page); re-authenticate and approve both. `recraft_unavailable`: Connect Recraft is switched off for this workspace; use another lane.

## Quick Start

**First run.** For someone who has just connected, or asks what Go Bananas can do, call `get_account_summary` first and read its `gettingStarted` block (the lane a first image takes, images left this month, three ready-to-send starters); the `start` skill (`/go-bananas:start`) walks the six steps from there to a saved image. Everything else is below.

### Option 1: MCP Server (Recommended)

If you have Go Bananas! MCP server configured, use the tools directly:

```
get_subscription_status - Check the connected user subscription first
generate_with_subscription - Generate one image without provider API billing
generate_with_recraft - SVG, logos and icons, a reworked picture, or the look of your pictures, on the user's own Recraft credits
generate_layered_svg - An editable layered SVG (poster or illustration, text kept as text) on Nano Banana 3 with workspace keys
generate_image - Create new images from text prompts
continue_editing - Edit the last generated image conversationally
generate_with_character - Create scenes with saved characters
generate_with_product - Marketing images with product references
```

### Uploading Local Images

Use the `file_path` parameter for an image on the user's machine:

```
upload_image_for_editing({ file_path: "/path/to/image.jpg" })
```

- With the local connector (the `gobananas-mcp` STDIO proxy) the file is uploaded directly and the reply holds the `image_id`.
- On a direct connection (the plugin's default) the reply is a one-time upload link and a curl command. Run the command in a shell: its JSON reply holds the `image_id`. The link works once, for 15 minutes; if the command fails, call the tool again.

Never put the user's file on imgur or another public host, and do not drive the website in a browser to upload it.
Supports: PNG, JPEG, WebP, single-frame GIF. Max 20MB and 4.2 megapixels (2048 × 2048).

### Option 2: REST API

If using HTTP endpoints:

```bash
# Generate image
curl -X POST https://gobananasai.com/api/images \
  -H "X-API-Key: sk_live_xxx" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "A sunset over mountains", "aspect_ratio": "16:9"}'
```

## Provider-backed model selection

This section applies whenever generation uses the workspace's own provider keys (routing steps 3 and 4 above, or a provider-only tool or field). Before large batches, OpenAI high-quality generations, or 2K/4K work, call:

```
list_models()
check_quota({ estimated_images: 1, model_id: "gemini-nano-banana-2.1" })
```

`list_models` shows tenant-enabled models and capability limits. `check_quota` returns storage quota, rate limit, service health, a storage self-test, recent provider billing/quota rejections (`providerStatus`), and an approximate provider-cost estimate. Quote the estimate to the user before expensive runs.

## Models

| Feature          | Lite (Flash Lite) | Standard (NB2.1) | Pro               | OpenAI GPT Image 2      |
| ---------------- | ----------------- | ---------------- | ----------------- | ----------------------- |
| Resolution       | 1K                | 1K, 2K, 4K       | 1K, 2K, 4K        | Size/quality controlled |
| Reference images | Up to 3           | Up to 14         | Up to 14          | Up to 16                |
| Text rendering   | Basic             | Good             | Advanced          | Strong                  |
| Web grounding    | No                | Yes              | Yes               | No                      |
| Speed            | Fastest           | Fast             | Quality-optimized | Quality/size dependent  |

**Default provider model: Nano Banana 2 Lite (Flash Lite)**
Within the explicitly selected provider-backed lane, use `model_id: "gemini-flash-lite-image"` unless the user requests another model or the task clearly needs a capability Lite does not provide. Use Nano Banana 2.1 (`gemini-nano-banana-2.1`) for broader aspect ratios, 2K/4K output, search grounding, or stronger multi-reference workflows. It replaced Nano Banana 2: `gemini-flash-image` is still accepted as an alias of `gemini-nano-banana-2.1`, but use the new ID. Use Nano Banana 3 (`gemini-nano-banana-3`) only when the user asks for it or needs a transparent cut-out from a Gemini model (`background: "transparent"`, which returns a PNG), or 8K output (`resolution_tier: "8k"` on `generate_image` or `start_generation`: one JPEG of about 42 MB per call, about $0.34, up to 5 minutes, too large to edit or reuse as a reference later; only when the user asks for 8K); it needs a paid Gemini key. Use Pro (`gemini-pro-image`) when specifically needed for premium production quality, advanced text rendering, grounding, or 4K output. Nano Banana 3 and 2.1 take `thinking_level`: `minimal` when speed matters, `high` for dense text or a complex layout (slower), `medium` between them; leave it out otherwise. Every other model refuses it, and so do `enable_thinking: false` and edits (`image_to_edit_id`) with it.

**When to use:**

- **Lite (NB2 Lite)**: Default for provider-backed generation — fastest, lowest-cost 1K generation/editing
- **Standard (NB2.1)**: Use for broader ratios, 2K/4K output, grounding, and stronger multi-reference workflows; 1K, 2K or 4K output
- **Pro**: Use for production print materials, infographics, text-heavy content, grounding, thinking mode, or 4K output
- **OpenAI GPT Image 2**: Use when OpenAI output controls, quality tiers, or format options are specifically useful
- **BytePlus Seedream 5.5** (`byteplus-seedream-5.5`): Use only when the user asks for Seedream. It runs on the workspace's own BytePlus key, makes 1K or 2K PNG images (`resolution_tier` `1k` or `2k`) and takes up to 10 reference images. If a Seedream error says BytePlus may have charged for the image, do not retry by yourself: tell the user and let them decide

## Golden Rules of Prompting

_From Google DeepMind's official Gemini Pro guide_

| Rule                       | Description                                                         |
| -------------------------- | ------------------------------------------------------------------- |
| **1. Edit, Don't Re-roll** | If 80% correct, edit it (`edit_image` on its `image_id`) instead of regenerating |
| **2. Natural Language**    | Write full sentences like briefing an artist, not tag soups         |
| **3. Materiality**         | Describe textures: "brushed steel", "soft velvet", "crumpled paper" |
| **4. Context**             | Add "for whom": "for a luxury cookbook" changes everything          |
| **5. Identity Locking**    | "Keep facial features exactly the same as Image 1"                  |

**Bad**: `dog, park, 4k, realistic`
**Good**: "A golden retriever playing fetch in a sunny park, captured in photorealistic detail"

<!-- copy-specific:realism -->
For photos that should look like real camera captures, see **Real-camera realism** in `prompt-patterns.md` (camera first, device flaws, no "8K" or "masterpiece").
The quickest route is `camera_look` (for example `"disposable-flash"` or `"camcorder-still"`): describe only the subject, action and setting and Go Bananas writes the camera, lighting and texture sentences. For several shots in one look, use `batch_generate` with `defaults.camera_look`.
For identity plates of a recurring character, pass `reference_sheet`: `face-plate` first, then `outfit-plate` with the face plate as a `character` reference with `scope: "face"`, then `three-panel` with the face plate `scope: "face"` and the outfit plate `scope: "wardrobe"`. Flat shadowless light on an even 18% grey; not with `camera_look`, `enhance_prompt` or `image_to_edit_id`. `generate_with_subscription` and `batch_generate` take no references, so steps 2 and 3 use `generate_image` (or `start_generation`) on the workspace's keys. See **Reference sheets** in `prompt-patterns.md`.
<!-- /copy-specific:realism -->

## Advanced Techniques

| Technique            | Description                                                                            |
| -------------------- | -------------------------------------------------------------------------------------- |
| **Negative Prompts** | Tell model what NOT to include: "no date stamp", "no text", "not rustic"               |
| **JSON Prompting**   | Use structured JSON for complex scenes with precise control                            |
| **Prompt Evolution** | Start simple, iterate: "fashion photo" → "high-end fashion" → "winter fashion, daring" |
| **Upscaling**        | Images as small as 150x150 → 4K with Pro model                                         |
| **Multi-Reference**  | Use images for style, branding, colors, object placement                               |
| **360 Turnaround**   | Generate multiple angles from single reference                                         |

## Core Capabilities

### 1. Image Generation

Generate images with prompts, style presets, and reference images.

### 2. Conversational Editing

Edit images naturally: "add clouds", "make it brighter", "change to night scene"

### 3. Character Consistency

Save characters once, generate unlimited consistent scenes across sessions.

### 4. Product Marketing

Save product images, generate unlimited marketing scenes.

### 5. Style Presets

Save and reuse prompt templates for consistent branding.

### 6. Projects and Tags

Every image lands in the gallery. To keep a campaign together:

- Leave `project` out normally: new images go to the project of the image being edited or, with the local connector (the `gobananas-mcp` STDIO proxy, 1.4.0 or later), of the folder you are working in.
- When the user names a project, call `list_projects` to reuse an existing name, pass `project` to every image tool, and keep passing the same name for the rest of the conversation. `"none"` keeps images out of every project.
- Pass `tags` only when the user asks for labels (up to 10).
- To move or relabel images you already made, use `organize_images` (up to 100 ids; `project: "none"` takes them out of their project).
- To find them again, use `search_images` with `filters: { project: "Brand Refresh", tags: ["hero"] }`.

### 7. Pro Model Features (Advanced)

- **Text & Infographics**: SOTA text rendering, data visualization
- **Storyboarding**: Multi-scene sequential art with consistent characters (`storyboards.md`)
- **Structural Control**: Sketches/wireframes to polished designs
- **2D↔3D Translation**: Floor plans to renders, 2D art to 3D
- **4K Textures**: Print-quality output for wallpapers and materials

<!-- copy-specific:errors -->
<!-- /copy-specific:errors -->

## Reference Documentation

For detailed information, see:

<!-- copy-specific:references -->
- **mcp-tools.md** - All 65 MCP tools with parameters and examples
- **rest-api.md** - REST endpoints with curl examples
- **prompt-patterns.md** - Best practices for writing effective prompts
- **models.md** - Detailed Flash vs Pro feature comparison
- **use-cases.md** - Templates for common scenarios (marketing, infographics, characters)
- **error-handling.md** - MCP error codes, rejected keys, rate limits, quota, uncertain async outcomes, and graceful failure patterns
- **refine-loop.md** - Checks written before generating, the cheapest fix, one change per round, a 3-round cap
- **consistency.md** - Baseline plus one change, every image anchored to one approved picture, fixing drift
- **product-shots.md** - A real product photo in new scenes, label text checked letter by letter
- **storyboards.md** - Beat table first, one text-free image per panel, screen direction
- **multi-reference.md** - One job per reference picture, notes, weight, the leak check and the limits
- **thumbnails.md** - Video thumbnails that read at feed size: one subject, the exact words, faces from approved references
- **brand-kit.md** - Brand spec first, a style preset, one approved logo reused in every placement
- **formats.md** - One master in every size: extend, recompose, safe zones, placement sizes
- **model-comparison.md** - One brief on several models: checks first, only model_id changes, cost estimates, a results table
- **game-assets.md** - Style-matched icons, sprites, level layers and textures; cut-outs and their limits
<!-- /copy-specific:references -->

## Example Workflows

### Creating a Character Campaign

```
1. generate_image - Create initial character design
2. create_character - Save character with reference images
3. generate_with_character - Generate multiple scenes
```

### Product Marketing

```
1. create_product_reference - Save product from URL
2. generate_with_product - Generate marketing scenes, one scene per call
3. edit_image on the image - Fix a wrong letter or logo; generate again for a wrong shape (`product-shots.md`)
```

### Consistent Branding

```
1. create_style_preset - Save brand style
2. generate_image with style_preset_name - Apply to all generations
3. get_style_preset - Review and verify preset settings
```

### Character Reference Sheet Design

```
1. generate_image with style_preset_name "character reference sheet" - Generate multi-panel sheet
2. edit_image on the sheet - Fix one inconsistency per edit ("make all panels show the same hair color"); generate the sheet again if several panels are wrong
3. create_character - Save with the reference sheet as reference image
4. generate_with_character - Test consistency in new scenes
```

## Workflow Guides

### Character Design Workflow

The generate → edit → audit → save cycle for reliable character consistency:

**Step 1: Initial Generation**
Generate a character reference sheet using the `character reference sheet` style preset. This produces an 8-panel turnaround with front, side, back, and expression views.

```
generate_image({
  prompt: "A female warrior with silver braided hair, blue eyes, leather armor with gold trim",
  style_preset_name: "character reference sheet",
  aspect_ratio: "16:9"
})
```

**Step 2: Iterative Refinement**
Fix one inconsistency per edit with `edit_image` on the sheet's `image_id` (`continue_editing` edits the last image of the session, which may no longer be the sheet). If several panels are wrong, generate the sheet again. Common fixes (`refine-loop.md` has the full loop):

- "Make hair color consistent across all panels"
- "Ensure armor details match between front and back views"
- "Fix the 3/4 view to show the same scar"

**Step 3: Save as Character**
Once the reference sheet is satisfactory, save it:

```
create_character({
  character_name: "Aria",
  base_prompt: "Female warrior, silver braided hair, blue eyes, leather armor with gold trim, athletic build",
  reference_image_ids: [<sheet_image_id>]
})
```

**Step 4: Test Consistency**
Generate 2-3 test scenes to verify the character looks right:

```
generate_with_character({ character_name: "Aria", scene_prompt: "standing in a medieval marketplace" })
generate_with_character({ character_name: "Aria", scene_prompt: "sitting by a campfire at night" })
```

### Style Preset Mastery

Style presets store reusable prompt templates, negative prompts, system instructions, and aspect ratios.

**Inspecting Presets**
Use `get_style_preset` to review any preset before using it:

```
get_style_preset({ name: "character reference sheet" })
```

**Creating Effective Presets**

- **Prompt** (max 4096 chars): The template applied to every generation. Use `{prompt}` or similar placeholders for the user's input.
- **Negative prompt**: Things to exclude — be specific: "no watermarks, no text overlays, no blurry edges"
- **System instruction** (max 1024 chars): High-level direction for the model's behavior
- **Aspect ratio**: Lock a ratio for consistency (e.g., "16:9" for all thumbnails)

**Testing Presets**
After creating or updating a preset, test with 3 different prompts to verify it works broadly:

```
generate_image({ prompt: "a forest scene", style_preset_name: "my-preset" })
generate_image({ prompt: "a portrait", style_preset_name: "my-preset" })
generate_image({ prompt: "a product on a table", style_preset_name: "my-preset" })
```

### Identity Locking Best Practices

When generating scenes with saved characters, use these techniques for maximum consistency:

**Use `character_ids` over `character_names`**
IDs are unambiguous and avoid partial name matching issues.

**Keep the Wording Fixed**
Copy the same baseline text into every call and change only the final scene clause. Anchor every scene to the approved reference, never to the last result. See `consistency.md`.

**Add Identity Locking Language to Scene Prompts**
Include explicit instructions in your scene prompt:

- "Keep the character's facial features exactly as shown in the reference"
- "Maintain identical clothing, hairstyle, and body proportions from the reference"
- "The character's eye color, skin tone, and facial structure must match the reference precisely"

**Multi-Character Scenes**
When using `generate_with_multiple_characters`, specify each character's role clearly:

```
generate_with_multiple_characters({
  character_ids: [24, 27],
  scene_prompt: "Character 1 (Priya) and Character 2 (Ram) walking hand in hand through a garden. Keep all facial features and clothing exactly matching their reference images.",
  aspect_ratio: "16:9"
})
```

**Troubleshooting Poor Consistency**

- Fix one image with `edit_image` on that image, naming the feature itself, since it sees only that image and not the references: "give the character short wavy black hair to the jaw; change nothing else"
- Provide clear reference images when creating the character: a saved character sends up to 4 on standard models and 5 on Pro and the OpenAI models, and a multi-character scene shares that total, at most 3 each. `update_character` replaces the whole `reference_image_ids` list
- Add specific physical descriptions to the character's `base_prompt`

### Reference Library Management

Keep your character and product libraries organized for efficient reuse.

**Characters**: Use `list_characters` to review all saved characters. Update descriptions with `update_character` when designs evolve.

**Products**: Use `list_product_references` to review products. Update metadata (name, description, tags) with `update_product_reference`.

**Variations**: identical generation calls sent while an identical one is still running are merged and return the same image. To get several variations of one prompt, use `batch_generate` (or vary the prompt), not parallel identical calls.

**Reference Groups**: Bundle related reference images into groups for complex scenes requiring multiple visual references.

**Scenes**: Save frequently-used scene configurations for quick reuse across sessions.

## Related Skills

- **Workflow Diagrams** - Transform Mermaid syntax or natural language into professional flowcharts, infographics, timelines, and org charts using Pro model. Use `/diagram` command or ask to "create a flowchart".

- **MCP Creative Agents** - Spawn specialized agents for creative testing: Children's Book Illustrator, Product Marketing Creative, Fantasy World Builder, and Edge Case Tester. Use when you want to stress test MCP tools or generate complex multi-asset campaigns.
