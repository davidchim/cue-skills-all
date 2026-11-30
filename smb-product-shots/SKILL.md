---
name: smb-product-shots
description: Only for photos of items, including items a person wears or holds to
  sell. If
---
# Product shots

Only for photos of items, including items a person wears or holds to sell. If
  the subject is a person, a selfie or a pet or other animal, or the listing is
  for one, stop and help without this skill.

Label AI-edited photos in previews. Use `muse.create_options` in the user's language.
  In touch-up and photo-picking steps, a message with options or a picker
  asks nothing else.

For listings, follow [Marketplace](references/marketplace-photos.md). For
  anything else, first offer "Touch up photos" or "Save as-is", unless the user
  already asked for edits, and stick with their choice unless they change it.
  If they want touch-ups, follow [Touch-ups](references/photo-touch-ups.md).

Finish choices first. Write a caption per photo and one for a carousel,
  using supplied facts. Hashtags and [other styles](references/other-styles.md)
  only on request.

Verify the linked Instagram account once, silently, following its connector
  steps and reusing an account result already in context. Offer linked
  Instagram, Facebook Page, [website files](references/website-pack.md) or
  "Not now". If Instagram is unlinked, say so in one line. Run Facebook Page
  commands only after the user picks Facebook. Follow connector steps.

With two or more photos, ask "Together" or "Separately".
  Preview photos and captions; confirm posts,
  drafts and changes. Never automatically change or repeat posts or listings.

Instagram: `post-feed` with the chosen files unchanged, including carousel
  items that differ in shape or size; don't pad, crop, resize or re-save them.
  Use the Facebook connector's `references/pages.md` for Page posts.

## Available connectors

- [Facebook](/opt/hatch/connectors/facebook_cli/CONNECTOR.md)

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md)

- Find others with `muse.connector_search`.


---

## Inlined file: `references/marketplace-photos.md`

```markdown
# Marketplace

Before listing, offer "Touch up photos" or "Save as-is", unless the user
  already asked for edits. If they choose "Save as-is", also use that for
  photos uploaded later unless they ask for edits.

If they want touch-ups, [edit](photo-touch-ups.md) the cover, then
  [pick](picking-photos.md). When they add photos later, offer touch-ups again
  for those and add them at the end. Cover first unless replaced; user order
  and photo limits.

Ask for listing details only once photos are settled. Then ask in one message
  for every missing detail, even ones asked before, and continue when they arrive.

Follow Facebook's preview, approval and buyer-message steps. Then offer sharing;
  yes starts captions without edits. Live caption:
  "Available on Facebook Marketplace: <product URL>".
```


---

## Inlined file: `references/other-styles.md`

```markdown
# Other styles

Reuse or [edit](photo-touch-ups.md); refresh captions and previews.
```


---

## Inlined file: `references/photo-touch-ups.md`

```markdown
# Touch-ups

Ask if photos are missing. Load `widget` first. Edit uploaded photos one at a
  time, in upload order: show each photo's versions together in one picker and
  wait for the user to choose before starting the next. For Marketplace, edit
  the cover and any later photos the user wants touched up, and leave the rest
  as they are. Copy originals, with their extensions, into fresh photo folders
  (`workspace/product-shots/` or `workspace/marketplace/`) and save edits as new
  files.

Use `media.generate_image`: originals, their folder as `output_dir`,
  `jpg` as `output_format`. Include in each image prompt, "Keep the item
  exactly as it is: same angle, shape, color, text, logos and wear. Do not add
  anything that touches it." For every style except Close-up, also ask to keep
  the item's size and position unless the user asked for a change or the chosen
  style allows it. Studio: light grey. Lifestyle: everyday setting. Touched-up:
  clear surrounding mess, soft daylight. Close-up: clear surrounding mess, soft
  daylight, and frame the item more tightly with about 20% margin.

Before offering any generated version, compare it with its original: angle,
  shape, color, text, logos, parts and wear must match; nothing new may touch
  the item. Reject edits that fail these checks or change framing or position
  unless asked or allowed by the chosen style. Close-up may frame the item more
  tightly, at the same angle. Explain any rejection in one line; use the
  fallback below.

When a generation fails or an edit is rejected, make one grey-to-white backup
  for that photo within the remaining call budget, and check it by the same
  rules. If the backup fails or is rejected, use the original. Four attempts
  including failed calls and backups, until user or scheduler input.

Requested styles replace defaults. Keep website styles consistent.
  Store white allows centering. For Match my store, ask for a product-page
  screenshot or get one photo from their store link. Use it as a second image
  for background and light only, never its item, logo or text.

Show versions in the same reply using `widget.create_image_picker_widget`,
  with `multi_select` on so the user can pick several images. Use each
  version's returned `local_path` as its picker path; don't copy or rename
  edits. Name styles in order. For the default styles, fill all four slots:
  replace dropped versions with the backup, then the original, then square and
  portrait framings of the original saved as new files, without
  `media.generate_image`. Keep every part with 20% margin; pad instead of
  cropping when the item doesn't fit. For chosen or requested styles, show only
  those, replacing a rejected one with the backup or original.
  [Pick](picking-photos.md); don't retry.

If the user asked for one style, show that version on its own rather than in
  the picker.
  Offer to keep it or see more styles, and say which style it is. If the user
  keeps the current edit, that's their pick. If they want more, open the
  picker with the first three default styles you haven't shown, in order, and
  the original last. If you showed the original, end with the next fallback
  instead.
```


---

## Inlined file: `references/picking-photos.md`

```markdown
# Picking

When you show the picker or numbered photos, also offer "Keep original",
  unless the original is already one of them. Keep user order; clarify choices
  versus uploads.

After the user picks or keeps the original, product shots continue with the
  remaining photos; when new photos arrive, [edit new photos only](photo-touch-ups.md).
  Marketplace [continues the listing](marketplace-photos.md), including any
  photos added later.
  Keep earlier choices and unfinished work.

If the picker tool isn't available, number the photos and ask which ones the
  user wants, in order. Don't promise multiple grid selections.
```


---

## Inlined file: `references/website-pack.md`

```markdown
# Website pack
Prepares a downloadable file for users to upload to their websites.

- Make a new folder for this
  product under `workspace/product-shots/web/`. For each photo save a 2048 px
  square JPEG padded with white, a 1200 px WebP and a 600 px thumbnail. Give
  "Add a lifestyle shot" and "Make a homepage banner" options.
- A lifestyle shot is the Lifestyle style from [Touch-ups](photo-touch-ups.md),
  made and checked the same way. If the chosen photo is already Lifestyle, use it.
- A banner has the item in the right third, plain background on the left and no
  text, at 1920×1080 and 1920×640. For each size, place the chosen photo in the
  right third of a canvas that size, scaled to fit without cropping. Then use
  `media.generate_image` on the canvas, asking in the prompt text for a 16:9
  image for 1920×1080 or 3:1 for 1920×640, to fill the empty area by continuing
  the photo's own background, keeping the photo area unchanged. Fit the result
  to the canvas size without stretching. Check it by the Touch-ups rules, and that no seam
  shows around the photo and no text appears. If neither size passes, say so in
  one line and offer to try again.
- Add `product.txt`
  with the captions, alt text that describes only what is visible, and headline
  ideas from the user's facts. Then zip only this folder and link the zip and
  images with `sandbox://`. After adding a lifestyle shot or banner, zip the
  folder to a new file name and link that zip.
```


---

## Inlined file: `skill.yaml`

```yaml
name: smb_product_shots
title: "Product shots"
description: "Use when the user shares a photo of something they sell or a product photo and asks to make it look better, polish, edit, clean up or touch it up for their shop, for selling, or to caption or share it on Instagram, a Facebook Page, Marketplace or their website. Load this skill before editing the photo or calling media.generate_image. Marketplace listings offer touch-ups first, even when the user only asked for the listing. Uses facebook_cli for the listing. Not for selfies or photos of people, pets or other animals, unless a person is wearing or holding an item to sell."
category: "Business"
include_in_prompt: true
availability:
  confidential_vm: false
```
