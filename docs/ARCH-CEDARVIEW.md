# Cedarview on Arch Linux (bootc): findings, fixes and open work

Notes from running the stack on an Atom N2600 netbook with an Arch Linux bootc image, 2026-12-10.
They are written so that the work can be picked up again later. Nothing here comes from Intel's or
Imagination's drivers.

**Machine.** Atom N2600 (Cedarview, GMA 3600, `8086:0be1`), 1024x600 LVDS panel, 3 GB of RAM.
Arch `linux-zen` 7.3.7, GNOME 51 (mutter 51.2) on Wayland, libdrm 2.4.134, the stack at `f2b6cf1`
(`main` of The1TrueJoe/powervr_sgx on 2026-12-10).

## How it was installed on Arch

The packages in `docs/INSTALL.md` are Debian's. On Arch each piece is built from this repository:

| Piece | How |
|---|---|
| `gma500_gfx` | DKMS. The `drivers/gpu/drm/gma500` of mainline Linux 7.3.7 (the kernel.org tarball, not the zen tree) with `drm/gma500/0001`-`0005` applied, plus `include/drm/gma500_sgx.h`. The in-tree Makefile builds it unchanged as an external module (the kernel's `CONFIG_DRM_GMA500=m` selects it); add `ccflags-y += -I$(src)/include`. Installed to `updates/dkms`, which depmod prefers over `kernel/`. |
| `powervr_sgx` | DKMS from `drm/dkms/mkdkms.sh --cedarview <version>`. Needs `DRM_GPUVM`, `DRM_EXEC`, `DRM_SCHED` and `DRM_GEM_SHMEM_HELPER` in the kernel (zen has them). |
| Firmware | `ukernel/build.py` through `sgx-asm` (`mesa/tests/isa-standalone/standalone.sh`), `drm/tools/mkukfw.py`, checked with `ukfw_features_pin.py`, installed as `/usr/lib/firmware/powervr_sgx/sgx545_ukernel.bin`. |
| Mesa | `mesa/build.sh debian` with `-Ddebug=true -Doptimization=1` for a debug build. Installed under `/usr/lib/sgx` (not `/opt/sgx`: on a bootc system `/opt` is a link into `/var`). The two small settings files are rewritten to that prefix, `/etc/ld.so.conf.d/00-sgx.conf` and the glvnd `10_sgx.json`. **Run `ldconfig` after** copying them, or the system Mesa is used. |
| libdrm | The patch in `libdrm/patches/libdrm/0001-*` applies to libdrm 2.4.134 with only line offsets. Build the core library only and put `libdrm.so.2` in `/usr/lib/sgx/lib`, where it shadows the system one. |

The image must not keep state in `/var`, `/etc` is read-only on the running system, and a stale
`/etc/ld.so.cache` is baked in at build time, so everything above is done in the image build.

## What worked, measured on the N2600

- GNOME on Wayland composites on the SGX (`gnome-shell` maps our `libgallium` and the render node).
- Xwayland has DRI3 and glamor, so X11 clients get the SGX (`glxinfo`: `PowerVR SGX545`, accelerated).
- Wayland-native clients get the SGX (`eglinfo` on the Wayland platform).
- A MonoGame game (ShapeStrife, desktop GL 2.1) runs on KMSDRM, native Wayland and X11. On KMSDRM
  without a compositor it holds 60 FPS at 1024x600. Under GNOME it also reaches 60, with dips when
  mutter's own composite misses a vblank (see finding 6).

## Findings

### 1. gma500's page flip never waits for the GPU (fixed: `drm/gma500/pending/0008`)

Symptom: on heavy frames part of the picture stayed dark, and GNOME itself glitched.
`gma_crtc_page_flip` (the legacy flip) does not look at the new framebuffer's fences. powervr_sgx
uses explicit sync: Mesa's winsys puts the job's fence on the shared dma-buf (`shared_signal` in
`sgx_powervr_sgx.c`, `DMA_BUF_IOCTL_IMPORT_SYNC_FILE`). Nothing on the KMS side waited for it, so a
frame that took longer than a refresh was scanned out unfinished. Waiting for the write fences
before the flip removes the dark tiles and the glitching, and costs 5 to 10 FPS when the game
renders flat out.

### 2. Not blocking the caller (`drm/gma500/pending/0009`, effect not measured)

The wait in finding 1 holds the caller in the ioctl, so the CPU cannot prepare the next frame while
the GPU renders. 0009 queues the flip and programs it from a work item when the fences signal.
Review points: a mode set, disable or destroy takes a queued flip back (`gma_flip_abort`); the work
item does not take modeset locks, only its own mutex, because the abort paths run under them; the
reference counting around `plane->fb` is subtle (the core assigns `plane->fb` and takes its own
reference after a successful flip, which `gma_flip_abort` has to undo). Whether it helps was not
measured against 0008. `gma500_gfx.defer_flips=0` goes back to blocking.

### 3. Wayland and Xwayland found no GPU: libdrm cannot see the render node

Mesa's Wayland platform takes the compositor's main device from the dma-buf feedback and finds its
render node through libdrm (`loader_get_render_node`). Stock libdrm does not describe devices on the
auxiliary bus, and the SGX render node is one (a child of gma500's PCI function). No node was found,
mutter has no `wl_drm` fallback, and Mesa fell back to llvmpipe. In Xwayland the same failure meant
`EGL setup failed, disabling glamor`, so no DRI3. The loader logs `pci id for fd N: 8086:0be1,
driver (null)` and `failed to get driver name for fd -1`. `libdrm/` already contains the fix (see
`libdrm/README.md`); it only has to be built into the image. With it, Wayland and Xwayland pick the
SGX.

### 4. Two owners of one GEM handle crashed Xwayland (fixed in this branch)

With DRI3 working, Xwayland crashed (SIGSEGV in `util_fill_rect`, called from `glClearTexImage`)
as soon as an X11 game ran. The winsys keeps one `psgx_bo` per imported dma-buf, looked up by GEM
handle. Xwayland exports the pixmaps glamor makes and imports the dma-buf again; the kernel returns
the same handle for the same object in the same file, so two `psgx_bo` owned one handle: the exported
buffer the winsys had allocated (never in the import cache) and an import of it. Releasing the first
closed the handle under the second. The next effects were failed submits (`SUBMIT_JOBS failed: -2`),
then the number being reused by a different, bigger dma-buf, which the cache matched to the old
12 KB buffer: an 800x480 clear through a 12 KB mapping. Fix: register exported buffers in the cache,
match entries by the dma-buf's inode as well as the handle, and let a matching zombie go before
importing (its pending close would take the new import's handle with it).

How it was found: a debug Mesa build (`-Ddebug=true -Doptimization=1`), the Xwayland core from
`coredumpctl dump`, `gdb` with `set solib-search-path` and `frame N` / `p *dst` / `info proc
mappings`, then temporary `fprintf` calls in `psgx_bo_import`, `psgx_bo_free`, `bo_release` and
`gem_close`. The log showed `bo_free handle 10 ino 0 ... shared 1` for an object that was never
imported.

Not done: piglit or dEQP runs with the change, and a check of the CE5300 and other boards.

### 5. A GL 2.1 context and MonoGame (not a driver bug)

On KMSDRM the game stopped at "MonoGame requires either ARB_framebuffer_object or
EXT_framebuffer_object". The driver is correct. SDL's native library reads `GL_MAJOR_VERSION` right
after creating the context, which is `GL_INVALID_ENUM` on any desktop GL below 3.0 (Mesa logged
`GL_INVALID_ENUM in glGetIntegerv(pname=GL_MAJOR_VERSION)`), and leaves the error set. MonoGame's
`GL.LoadExtensions` reads the extension string, calls `glGetError`, and drops the list if the error is
non-zero. It works on AMDGPU because the context there is GL 4.6. Any GL 2.x driver on an EGL
platform is affected. A probe (EGL on GBM, GL 2.1, `glGetString` then `glGetError`) shows our driver
returns no error and the extension list contains `GL_ARB_framebuffer_object`. The game worked around
it (`GlExtPreload`, now also for `kmsdrm`); the proper fix is in MonoGame, which should clear the error
first.

### 6. GNOME's composite costs frames, and direct scanout is not available (open)

Without a compositor the game holds 60 FPS; under GNOME it dips to about 45-50 now and then, with
vsync on or off. `SGX_DEBUG=stats` shows the driver is not the limit (no target, slot or sync waits,
low draw and flush time) and the dips do not follow the amount of geometry. The game already
declares an opaque region, uses a viewport and a fullscreen window, and its buffers are `XR24`.
Mutter 51 can scan out a fullscreen client's buffer directly, which is what makes fullscreen cheap on
Intel and AMD. Here it cannot, as far as I can tell: gma500 only exports dma-bufs (patch `0002`) and
cannot import the SGX's, and gma500 is a legacy (non-atomic) KMS driver. Both are inferences from
reading the code; mutter's actual reason for rejecting direct scanout was not captured.

## Open work, roughly in order of value

1. Send finding 4 (a code change) and findings 1-3 (the `gma500` patches) as issues or pull requests
   against `dev`; add `Signed-off-by` to the patches first (`CONTRIBUTING.md` rule 3).
2. Measure `0009` against `0008`: ShapeStrife `--benchmark` and `SGX_DEBUG=stats`, with and without
   `gma500_gfx.defer_flips=0`.
3. Find out why mutter does not direct-scan out the game (capture mutter's debug output while a
   fullscreen XR24 client runs). If it is the missing import, teach gma500 to import dma-bufs (map the
   pages into its GTT) and see whether mutter's legacy KMS backend can use a client buffer on the
   primary plane at all. A cheaper experiment is a minimal kiosk compositor (cage, wlroots, which the
   libdrm README says was the qualified Wayland setup) instead of GNOME.
4. Flatpak apps use the runtime's own Mesa, which has no `sgx` driver, so they render in software.
   A `org.freedesktop.Platform.GL.sgx` extension has to be built inside the matching runtime SDK
   (a Mesa built on Arch needs a newer glibc than the runtime has).
5. Keyboards on KMSDRM: systemd gives session ACLs to gamepads but not keyboards, so SDL's KMSDRM
   backend cannot read them. The user needs the `input` group, or a udev rule with `TAG+="uaccess"`
   for keyboards.
6. `gma500: GPU: power management timed out.` still appears at boot with `0003` applied. The display
   comes up regardless.
7. GTK4 apps may not get a GL context on a GL 2.1 driver (`mutter-x11-frames` logs `Unable to create
   a GL context` under Xwayland); not investigated.

## Testing without a desktop

A compositor and a display are not needed to test most of this, and the GPU can be driven from SSH.

- Headless mutter on the render node (it uses `/dev/dri/renderD128`):
  `dbus-run-session -- mutter --headless --wayland --wayland-display wl-test --virtual-monitor 1024x600 -- <command>`
  with `XDG_RUNTIME_DIR` set. Mutter starts Xwayland and sets `DISPLAY` for the command. This is how
  findings 3 and 4 were tested.
- For a patched libdrm or a debug Mesa without touching the image: copy the libraries to a directory
  and run with `LD_LIBRARY_PATH` for both mutter and the client.
- SDL's KMSDRM backend can run from SSH when no compositor holds the display (the card nodes carry an
  ACL for the active user).
- Kernel-side: after changing a `gma500_gfx` module, reboot (the display holds it), and look for
  `powervr_sgx ... microkernel started` and `gma500_gfx.sgx.N` under `/sys/bus/auxiliary/devices/`.
- `SGX_DEBUG=stats` prints FPS, flush causes, waits and render latency every two seconds.
- When killing test processes over SSH, do not `pkill -f` a name that appears in your own command line.

## Not verified

The libdrm build and the winsys fix were tested on one N2600 only. The kernel patches were checked
against Linux 7.3.7 (mainline `gma500` plus 0001-0005); `0006` and `0007` were not combined with
them. Frame-rate numbers are from one machine, one game and one session each.
