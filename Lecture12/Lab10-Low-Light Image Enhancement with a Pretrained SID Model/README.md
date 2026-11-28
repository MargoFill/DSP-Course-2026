# Modification Made
**Post-processing sharpening:** Added out = imsharpen(out); after converting the network output to uint8 (along with updating the third subplot title to "Network output (enhanced + sharpened)").

**Purpose:** Low-light denoising networks tend to smooth out fine textures while suppressing heavy noise; applying imsharpen restores edge definition in the enhanced image without altering the network inference pipeline.
