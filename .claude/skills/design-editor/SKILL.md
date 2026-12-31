---
name: design-editor
description: How the Fabric.js design editor works — scene units, print area, export at 300 DPI, saving and reopening designs. Use when changing the editor, preview or design saving in tshirt-store.
---

# Design editor (`tshirt-store`, Fabric.js 7)

## Where things are (`src`)

| What | File |
|---|---|
| Editor state, undo history, front/back | `lib/store/design.store.ts` |
| Building, serialising and restoring a scene | `lib/canvas/scene.ts` |
| Text with a curve, outline, block shadow, band or wear | `lib/canvas/lettering.ts` (Fabric class), `lettering-layout.ts`, `lettering-paint.ts` |
| Ready-made designs | `lib/canvas/templates.ts`, `template-picture.ts` (small pictures of them) |
| Print frame, clipping, bounds check | `lib/canvas/constraints.ts` |
| Scene units, DPI, export region | `lib/print/editor-layout.ts` |
| Garment, colours, sizes from the product | `lib/print/garment.ts` |
| Print PNG | `lib/design/export.ts`, `lib/design/save.ts` |
| Uploading and reopening designs | `lib/design/upload.ts`, `lib/design/scene-images.ts` |
| Preview screen, save draft, add to cart | `hooks/usePreviewScreen.ts`, `hooks/useDesignDraft.ts`, `hooks/useSaveDesign.ts` |

## Rules that are easy to break

- Import Fabric at run time with `await import("fabric")`, and types with `import type`. The editor needs
  a DOM and the library is large, so it must stay out of server code and the first page load.
- All new text is a `Lettering`. Scenes hold it by class name, so run `await import("@/lib/canvas/lettering")` before
  any `loadFromJSON`. Its extra properties are listed in `STYLE_PROPS`; one that is not there is lost on save and undo.
  Text in older scenes is an `IText` without styles: ask `isLettering` first.
- A template is a lock-up, not lines of plain text under one another: pieces of different sizes that sit in each
  other, starting some 5 cm under the collar. `inksFor` changes colours that would vanish on a fabric.
- The print area is not a constant. It is the frame set for the product in the admin, or else derived from its
  measurements (`derivePrintArea` in `@tshirt-platform/shared`). Size, ratio, sideways offset and DPI differ per
  product and side: always take them from the `layout`. `derivePrintArea` throws for a side that is not printed, so
  ask `printableSides` first.
- Only the T-shirt has photographs. Every other product is drawn from `garmentDrawing` in shared.
- The scene is 800 units wide across the print area, with the area's top-left corner at the origin. Zoom is only
  the viewport. Export multiplies by `layout.multiplier` to reach the product's DPI, so sizes are never 3000x3000.
- Fabric 7 places objects by their centre by default. Set `originX: "left"` and `originY: "top"` when positioning by corner.
- The garment drawing, print frame and clip paths are rebuilt by `applyScene`. Use `isUserObject` to tell the
  customer's objects from helpers, and `serializeCanvas` / `restoreCanvas` instead of raw `toJSON` / `loadFromJSON`.
- Only one side is on the canvas. The other is JSON in the store; call `commitSide` before reading both. It also removes the
  print frame, so rebuild the scene afterwards, as `lib/design/collect.ts` does.
- Call `saveSnapshot` after a change made in code. Dragging and resizing are recorded already.
- Uploaded pictures use `blob:` URLs, which die with the page. Store a scene with `uploadDesignScene` and read it
  with `fetchDesignScene`: they carry the pictures along and keep the file under the backend's 5 MB limit.
- Content outside the print area or below 150 DPI gives a warning and does not block saving.
- The preview is drawn twice: by the shader in `lib/mockup/shader.ts` and by `app/compose.py` in `tshirt-render`. Change
  both, constants included, raise `COMPOSE_VERSION`, and compare the two pictures. The knit tile is pinned by a test on each side.
- Test reopening a design in a fresh browser profile, with the `tshirt.design-draft.v1.<productId>` or
  `tshirt_cart_id` key copied into its `localStorage`. A reload can show cached pictures.
