# gma500 patches not applied yet

CI and the debs apply only `drm/gma500/*.patch`; these wait here.

- `0006-drm-gma500-Don-t-lose-a-page-flip-s-completion-event.patch`: complete a
  page flip's event when no vblank interrupt will come (the pipe off at the flip,
  or DPMS off mid-flip). Compile- and checkpatch-clean, never run on Cedarview
  hardware, so it stays out of the testers' install. It goes back into
  `drm/gma500/` once a tester round has run it. It was made on a tree with the
  kit patches applied (`drm/ci/kit/`), so check that it applies on 0001-0005
  alone before moving it back.
- `0007-drm-gma500-Count-Cedarview-vblanks-in-FRAMEHIGH-alone.patch`: on Cedarview
  the vblank count is FRAMEHIGH alone (16 bits, `max_vblank_count` 0xffff); the
  FRAMEHIGH << 8 | frame-byte count of the other chips advanced 256 a vblank there,
  so OML_sync_control MSC pacing saw every frame 255 vblanks late. Reported with the
  register reads on an Atom N2600 (issue #5). Built and checkpatch-clean in CI, not
  yet run on Cedarview hardware.
- `0008-drm-gma500-Wait-for-the-new-framebuffer-s-fences-before-a-page-flip.patch` (applies on `0001`-`0005`):
  gma500 flips through the legacy `page_flip`, which never looked at the new framebuffer's reservation.
  powervr_sgx puts its job's fence on the dma-buf, so a heavy frame was scanned out before the GPU had
  finished it: the tiles not done yet showed up dark. Waits (up to 100 ms) for the write fences first.
  Run on an Atom N2600 (Arch, linux-zen 7.3.7, DKMS): the dark tiles and the GNOME glitching are gone,
  at 5 to 10 FPS less in a game that renders flat out. No `Signed-off-by` yet.
- `0009-drm-gma500-Queue-a-page-flip-for-a-framebuffer-still-being-rendered.patch` (on top of `0008`):
  the same wait without blocking the caller: a work item waits and then programs the flip, the event
  still goes out at the next vblank, a second flip meanwhile is `-EBUSY`, and a mode set, disable or
  destroy takes a queued flip back. Cedarview only. `gma500_gfx.defer_flips=0` blocks again. Compiles
  against 7.3.7-zen and runs in a GNOME session without errors in the kernel log; its effect on frame
  rate was not measured against `0008`. Not checked against `0006` above, which also touches the flip path.
  No `Signed-off-by` yet.
