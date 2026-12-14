# Magik Empty Latent

Extract this folder into ComfyUI/custom_nodes/, restart ComfyUI, then refresh the browser.
Find the nodes under **Magik/Image/Latent**.

Two random-orientation latent generators for Anima-style models.
**Magik Random Latent 3** picks square, portrait, or landscape with equal
probability (1/3); **Magik Random Latent 5** picks among five outcomes
(square, portrait A, portrait B, landscape A, landscape B) with equal
probability (1/5). The node outputs the chosen WIDTH/HEIGHT, an ORIENTATION
string (Square / Portrait / Landscape), and a zero-filled LATENT you can feed
straight into a sampler in place of an Empty Latent node. Set the seed widget
to "randomize" to get a different orientation each generation; the same seed
always yields the same outcome.

- Random Latent 3 widgets: `narrow_side` (512), `wide_side` (768), `square`
  (512), `batch_size` (1–99, default 1).
- Random Latent 5 widgets: `narrow_side_A`/`wide_side_A` (512/768),
  `narrow_side_B`/`wide_side_B` (512/896), `square` (512), `batch_size`.
- `presets` combo (custom / 1MP / 1.5MP / 2MP / 4MP): a non-custom preset
  overrides the dimension widgets at execution time, so it works even via the
  API without the frontend.
- Included JS frontend greys out the dimension widgets while a preset is
  active and draws the effective preset values over them; your manually
  entered numbers stay intact underneath and are restored when you switch
  back to "custom". The overlay is purely visual.
- LATENT is a `torch.zeros` tensor shaped `[batch, 16, height//8, width//8]`
  (Anima is a Cosmos-Predict2-2B derivative: 16 channels, 8x spatial
  downscale), so non-multiple-of-8 dimensions are floored by integer division.

No extra dependencies.
