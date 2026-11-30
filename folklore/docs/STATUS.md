# Folklore recomp — status

BCUS98147 (US disc, v1.00). ps3recomp `39a36296511c` + `patches/0001`..`0009`.
Last updated 2026-10-18.

## Where it is

| Milestone | State |
|---|---|
| EBOOT analysed, imports mapped | ✅ |
| PPU lifted (13,572 functions, ~1.5M lines) | ✅ clean lift, no unknown instructions |
| SPURS job binaries lifted (9 jobs, 3,766 SPU functions) | ✅ registered by fingerprint, not yet exercised |
| Port compiles + links | ✅ Linux/clang test build. Windows/clang-cl is next |
| CRT startup (TLS, heaps, mutexes, static constructors) | ✅ |
| System modules, memory containers, cellPad, GCM init, video out | ✅ |
| Flip thread, display buffers, frames cleared and flipped | ✅ (Linux null renderer) |
| First-boot game-data install | ✅ completes on Windows; matches RPCS3 install |
| SPURS jobs dispatched to lifted SPU code | ✅ (verified locally) |
| Real Sony SPURS (your libsre, lifted): kernel, system service, jm2, all 9 jobs | ✅ locally: audio, movie and logo threads start, no SPU faults in 90 s |
| Logo movies (cellVdec + FFmpeg) | ⏳ decoder opens; nothing on screen yet |
| Title screen / menus / gameplay | — |

Reference: `docs/reference/linux-boot-2026-10-18.log` is the boot as far as
it gets without the 9 GB of archives, ending at "An HDD access error
occurred" because `model.bin_` etc. are missing.

## The game, by the numbers

- EBOOT: 6.2 MB, `.text` 0x1022C–0x4ED680, TOC 0x56EB00, entry OPD 0x54D820
- 12,894 OPD functions → 13,298 after boundary recovery → 13,572 lifted
- 167 firmware imports from 15 libraries; no game-side `.sprx` modules
- SPU use is light: 9 SPURS **job-chain** jobs (cellSpursCreateJobChain etc.),
  raw blobs in their own data sections at 0x10079E00–0x100B9180, ~250 KB total.
  No SPURS tasks or raw-SPU programs.
- Data: `USRDIR/bin/{model,mt,etc}.bin_` archives (2.5–3.7 GB each) with
  `.fht_` indexes, MPEG-2 `.m2v_` cutscenes (decoded via FFmpeg) and `.sgb_`
  audio streams.

## Imports without a ps3recomp handler (28) → `src/hle/folklore_hle.cpp`

Behaviour mirrors RPCS3's for each:

- SIXAXIS: `cellPadSetSensorMode`, `cellPadInfoSensorMode`
- Dialog: `cellMsgDialogOpenErrorCode` (auto-OK)
- Storage/browser: `cellStorageDataImport/Export`, 9× `cellWebBrowser*`
- `_cellGcmFunc15` (no-op)
- L10n: `UTF8toUTF16` (real), `SJISstoUTF8s` (ASCII pass-through), `SJIStoUTF8`, `UTF8stoSJISs`
- Online: `sceNpManagerGetNetworkTime`, `sceNpScore*GameDataAsync` → NOT_INITIALIZED;
  `connect/listen/accept/send` → -1; `inet_addr` (real); `sys_net_show_ifconfig`
- `cellRtcFormatRfc3339LocalTime` (real, host time zone)

## Fixes made to ps3recomp (`patches/0001`)

1. **lv2 350 `sys_memory_allocate_from_container`** was unimplemented. Folklore
   creates four containers with lv2 341 (72, 39, 8 and 48 MB) and takes every
   heap from them. The stub returned no address, so the CRT aborted with
   *"not enough memory to initialize mutex"*, and everything later saw NULL
   (GCM context, IO address). Now a first-fit sub-allocator runs inside the
   region 341 hands out, honouring `sys_memory_free` (Folklore frees and
   re-takes a container during the data install). Containers from lv2 324 are
   supported too.
2. **`PS3_HDD1_ROOT`**: `/dev_hdd1` (system cache) can be mapped away from the
   disc dump, like the existing `PS3_HDD0_ROOT`.
3. **POSIX only**: the boot harness allocated guest memory with `calloc`, which
   isn't page-aligned, so every `mprotect` failed. It now uses `mmap`. This
   doesn't affect Windows.

`patches/0002`:

4. **cellFs open flags had the wrong values.** The SDK's are octal
   (`O_CREAT 000100`, `O_TRUNC 001000`, `O_APPEND 002000`), but `ppu_fs.cpp`
   and `sys_fs.h` had them as hex-looking numbers, so `O_WRONLY|O_CREAT`
   (0x41) never created the file. Folklore's install opens
   `TMP_HDD_COPY.DAT` that way, so it failed with "An HDD access error
   occurred" (first Windows run, 2026-10-18). `O_CREAT|O_TRUNC` (0x241) only
   worked by accident. `PS3_FS_OPENFLAGS=1` logs each open's flags.

`patches/0003`:

5. **SPURS jobs above 0x10000000 were rejected as "implausible".** Folklore's
   nine job binaries live in the EBOOT data segment (0x10079E00..). The check
   now accepts any mapped guest range. Job fingerprints are registered for
   every 16-byte size from the last non-zero byte to the section end, since
   the job header's size (0xD190 for job 0) is smaller than the padded section.

`patches/0004`:

6. **`cellFsUnlink`/`cellFsRmdir` were no-op stubs, and `cellFsRename` bypassed
   the hdd0/hdd1 mapping.** Folklore deletes its `TMP_HDD_COPY.DAT`
   "install in progress" marker once the install finishes. The stub left it in
   place, so the next boot reported "Game data is corrupt". The finished
   install now matches RPCS3's file for file (no marker; same `~` files and
   sizes). `run.ps1 -ResetInstall` wipes the port's hdd0/hdd1 to re-run it.

`patches/0005` (opt-in, `PS3_SPURS_JOBCTX_SBUF70=1`, set by run.ps1):

7. **Job context: scratch base at +0x70.** Folklore's jobs read their scratch
   buffer pointer from `jobContext+0x70`, beyond the 48-byte
   `CellSpursJobContext2` ps3recomp builds. That offset landed in the
   descriptor copy (0xFFFFFFFF on one audio job), so the job DMA'd 84 KB to LS
   −1 and job 0x10087000 then spun forever. That was the black screen on run 4.
   This is inferred from the job code, not checked against Sony's jm2, so it's
   opt-in. Running the real jm2 from firmware (docs/FIRMWARE_LLE.md) would
   settle it.

## Real SPURS from your firmware (`firmware_lle/`, `patches/0006`)

`tools/lift_firmware.sh` lifts your own decrypted `libsre.prx` into
`firmware_lle/` (never share that folder). With it, the build runs Sony's
SPURS instead of the runtime's HLE:

- PPU: 384 functions, 269 exports, loaded at 0x30000000. The game's
  cellSpurs calls go to it through the NID bridge.
- SPU: the SPURS kernel (LS 0x100, entry 0x818), the system service and the
  job-chain policy module jm2 (both DMA'd to LS 0xA00, told apart by the
  source address of that DMA).
- The jobs: jm2 caches job binaries in local store, so a job is not always at
  the same address. `tools/relift_lle_jobs.sh` lifts each job at every address
  it has been seen at (so far 0x4C00 for all, 0x12000 for job 0x10087000) into
  `src/spu_gen_lle/`, with switch-table targets from `tools/spu_jump_tables.py`.
  An unseen placement still runs, through the SPU interpreter, and the log says
  `[spu-ovl] code from 0x... placed at LS 0x..., which has no lift`.

What 0006 fixes in ps3recomp to make that run:

8. lv2 14 (`sys_process_is_spu_lock_line_reservation_address`) rejected the
   SPURS instance in .bss (0x10A60C00), so `cellSpursInitialize` failed.
9. SPU `stop 0x101/0x102` (group/thread exit) did not end the thread; the
   system service then spun in its exit path forever.
10. SPU group events: the runtime invented a "group stopped" event that libsre's
    event helper reads as "terminate", so SPURS lost its helper the first time
    the kernel idled out. Now only the connected event types are sent, like lv2.
11. Code regions valid at one LS address (for jm2's binary cache).

`patches/0007`:

12. **cellFsAioRead completed inside the submit call.** Folklore's movie
    streamer submits a read, then marks it outstanding and waits for the
    completion callback to clear the mark. That callback had already run, so
    the logo movie never received any data: the black screen on the first
    real-libsre Windows run (2026-10-18 18:03). Reads now complete on a worker
    thread. Locally, with the real logo movie, the whole of movie_995 now
    decodes (StartSeq, about 290 pictures, EndSeq), matching RPCS3.

13. **Logo movie: a race in the game's own movie player** (second real-libsre
    Windows run, 2026-10-18 18:25: 16 pictures decoded, none ever taken).
    MovieInit sets a "hold" flag; the presentation thread (MoviePostThread)
    and the input thread each check it on a 10 ms poll, and a thread that sees
    it does a handshake. If only MoviePost sees it, it waits on a condition
    variable that is never signalled. On the PS3 the threads' low priority
    keeps them in step; on PC threads they race (locally 3 runs in 4 hung).
    `tools/game_patches.py` gives that one wait a 100 ms timeout; the game's
    loop after it already copes. Locally the movie now completes 14 runs out
    of 14.
14. `patches/0008`: guest callbacks run on a per-thread callback stack rather
    than one scratch stack shared by every host thread (a vdec callback and
    the vblank ticker's flip handler could overlap on it), and AIO
    completions arrive after 25 ms like a disc read.

15. Third Windows run (19:05): the Sony Computer Entertainment logo plays, then
    the picture corrupts (FFmpeg rejected AUs 76-80, 209, 217) and the game
    stops after the movie. With the sound running, jm2 placed three jobs at
    LS addresses with no lift (0x18400, 0x1AC00, 0x1E400), so they ran in the
    SPU interpreter; those are now lifted, and a local store can hold eight
    resident code regions instead of four (`patches/0009`). The next log
    prints each rejected AU's hash to show whether its data was corrupt.

16. Fourth Windows run (19:32): the game gets through the logo movies, a new
    game and the intro cutscene to the player-select screen. Subtitles flicker
    and the player-select screen is dark, with only its left half showing the
    scene. The scene targets are 2x antialiased (DIAGONAL_CENTERED_2) with a
    10240-byte pitch; some passes declare them with a 2560-pixel clip, which the
    renderer doubled to a 5120-wide surface at the same address as the
    2560-wide one. The resolve then sampled either the stale 2560 surface or
    the 5120 one (scene in its left half). `patches/0010` clamps an AA
    surface's width to what its pitch holds (PS3_RSX_NO_AA_PITCH_CLAMP=1 turns
    that off) and adds `run.ps1 -Capture` / `capture.bat`: a per-draw CSV,
    #flip rows, images of the target every 8th draw, and the first six
    presented frames of each capture.

17. Intermittent crash during the logo movie (5 of ~12 runs, frame ~100-150):
    an access violation in a DLL copying from a wild pointer, called from
    cellVdecDecodeAu. The movie player reads each AU's size from
    movie_995.dat_ (300 x 8-byte entries, at 0x45325B00 in a local run), and
    on Windows that table is sometimes overwritten with stream-like data, so
    an AU comes through as e.g. "addr 0x49B52031 size 1163982640". Earlier
    runs where AUs 46-80 "did not decode" are the same corruption without the
    crash. `patches/0011`: DecodeAu skips an AU that does not fit in guest
    memory and logs the player's registers (size table, ring); PS3_FS_AIO_LOG
    (on in run.ps1) logs every file read with its guest buffer; the crash
    report names the faulting DLL and every frame's module. Locally (Linux)
    nothing overlaps the table after it is read -- the culprit is in a
    Windows log.

18. Found the AU table overwrite (Windows log 19:53): the table and the main
    thread's model.bin_ read (LCm998, not in the hdd cache) both landed at
    0x45433600. The game has one work-area allocator (top at [toc-0x263C]);
    the movie takes its table from the top, and the main thread's loader
    reads archives into the space above the top as scratch. Locally the
    loader finished first; on Windows (real 4 MB reads from G:) the logo
    movie opened in the middle of it. Game patches 0x1A3BA4 / 0x1A3124 /
    0x1A33F4 (tools/game_patches.py) reserve 256 KB after the player struct
    at boot and put the table there. Local run: table at 0x45315A40, all
    271 AUs decode.

19. The other boot failure (first logo pulses forever, 19:52 log): the main
    thread sits in libsre 0x30018EBC -> 0x3000A304, waiting on the semaphore
    for a workload shutdown, while SpursHdlr0 polls lwcond and SpursHdlr1
    waits for events; the SPURS kernel keeps starting and idling (stop
    0x101). Watchdog now prints r28-r31 per thread and dumps the SPURS
    instance (PS3_WATCHDOG_DUMP in run.ps1) for the next occurrence.

20. Fifth Windows run (20:05): logo movies clean (no bad AUs) and the
    player-select screen is no longer covered (the AA clamp fired for
    0x2A40000, clip 2560 with aa=3). Still: camera stutter and stray
    polygons in the 3D scene. The FIFO drain treated NV406E semaphore
    ACQUIRE as a no-op, so the RSX never waited for labels -- PS3 titles hold
    the GPU on those until SPU jobs finish the data it reads. `patches/0012`:
    with GCM_SEMA_ACQUIRE=1 (run.ps1) ACQUIRE spins up to 2 ms, then ends the
    drain pass and retries; after 250 ms on one ACQUIRE it logs and goes on.
    [gcm-sema] lines count ACQUIREs seen / waited / timed out.

21. Sixth Windows run (20:12): no change. No [gcm-sema] line at all, so
    Folklore never issues NV406E ACQUIRE -- not the cause (0012 stays, inert).
    The run was without -Capture, so no capture. Camera stutter: the vblank
    ticker stepped its 16 ms ticks off GetTickCount64, which only advances in
    ~15.6 ms steps on Windows -- ticks (and with them flip completions and
    presents) came in bursts and ran 4% fast. `patches/0013` drives it from
    steady_clock at 59.94 Hz (PS3_VBLANK_US overrides) and adds each draw's
    vertex attribute layout to the capture CSV. run.ps1 now always arms the
    capture, so capture.bat works on any run.

22. First render capture (21:37, player select, logs\capture-20261018-213719):
    the frame is ~96 draws into 0x2A40000, 10 into 0x1B40000, a few at
    640x480, then ~552 into the display buffer -- but the presents do not
    line up with that. Two flips in a row showed the same buffer, one frame
    lacked its last HUD draws ("Player Select"), and a flip of buffer 1 came
    after the next frame had already drawn 44 times into it. Folklore flips
    with cellGcmSetFlip (NID 0xDC09357E), which the runtime executed at call
    time instead of queueing in the command buffer. `patches/0014` queues it
    as a FIFO flip marker, as _cellGcmSetFlipCommand already did
    (PS3_GCM_SETFLIP_IMMEDIATE=1 restores the old behaviour). The 0013 tick
    clock did not change the camera on its own.

23. With 0014 the player select is smooth and clean. Selecting Keats and
    entering gameplay froze (21:44): the first fault is "unresolved indirect
    call -> 0x34DDF8" from func_0034D268. That function dispatches a 25-entry
    switch (table 0x34D3CC, 19 distinct cases) through a table base it keeps in
    a stack slot (`ld r7,-0xD0(r1)`), which the lifter's jump-table scan does
    not follow -- so the lifted function returned half way. 400 calls through
    NULL function pointers and wild writes (guest address 0x10 holds floats,
    the sgx switch table at 0x2A3C1C read back 0) followed, then the main
    thread stopped and SpursHdlr0 spun ([HOTREAD] spam). `patches/0015` adds
    PPU_JT_HINTS to ppu_lifter.py; relift.sh passes 34D3C8:34D3CC:19. Relift
    is otherwise identical (only func_0034D268 changes in substance; chunk
    boundaries move, so all 48 files are reshipped).

24. Gameplay reached (21:55). Too dark: capture-20261018-215537 shows the
    scene in 0x2A40000 lit correctly up to draw 144, then draw 145 -- a
    full-screen blended quad with stencil GREATER ref 0x80 -- darkens the
    whole frame. That is Folklore's stencil shadow pass: lit geometry writes
    REPLACE 0x80, shadow volumes DECR_WRAP, the quad shades stencil < 0x80.
    Every stencil draw showed write mask 0: the game never sets
    STENCIL_MASK and relies on the NV40 reset value 0xFF, which the
    register file did not seed, so nothing was written and everything read
    as shadowed. `patches/0016` seeds the reset stencil state (masks 0xFF,
    ALWAYS, KEEP; PS3_RSX_NO_STENCIL_RESET=1 to skip). Same patch: since
    0014 every in-FIFO flip was presented twice (the count-change present
    did not consume the pending flag) -- [fps] read 120 at the 60 fps
    menus; now one present per flip.

25. Lighting fixed by 0016. Further into the first area (22:02): geometry
    "messed up" and Keats' shadow wrong. capture-20261018-220253 has one
    partial frame (the 64 per-draw readbacks outlast the 2 s gate, so no
    flips were recorded). Seen so far: the previous frame's final image has
    rock meshes with whole triangles missing (sky showing through) and a
    black fence; the next frame starts with a full-screen quad copying the
    previous 0x1B40000 into 0x2A40000 (depth test off, depth write on), then
    sky/terrain draws 113-136 with depth test OFF, then grass/characters with
    depth test on -- the earlier, correct capture had a full depth-tested
    world pass instead. Shadow volumes are drawn with culling off, so they
    need two-sided stencil. `patches/0017` adds the back-face stencil state to
    the capture CSV; run.ps1 dumps every 64th draw (was 8) and capture.ps1
    records 4 s, so a capture now reaches the flips.
26. capture-20261018-221210 (same spot, complete frames 3609-3632). The frame
    structure is right: depth prepass, colour pass (LEQUAL, stencil REPLACE
    0x80), sky/trees, two-sided shadow volumes (front DECR_WRAP, back
    INCR_WRAP), the darkening quad (stencil < 0x80), then post. The broken
    rock meshes (e.g. v0 half4 stride 40 @ local 0x7AAC500, 2037-vertex
    DRAW_ARRAYS triangle lists) lose the same triangles in the prepass and in
    the colour pass, and stray triangles stretch past the silhouette: the
    vertex data in VRAM itself is wrong, not the render state. No 2D-engine
    copies were logged, so PPU or SPU code writes it. Two tools for the next
    run: `patches/0018` adds `ar=`/`ix=`/`el=`/`pos=..bad=` to each CSV row
    and, with LD_VB_DUMP (run.ps1 sets it), the raw vertex/index bytes of
    each mesh drawn during a capture (vb_*.bin / ib_*.bin); and
    `run.ps1 -InterpJobs` (FOLKLORE_INTERP_JOBS=all, or a list of image ids
    50-63) leaves the lifted SPURS job placements unregistered so the jobs
    run in the SPU interpreter -- if the rocks come out whole that way, a job
    lift is at fault and the id list narrows it down.
27. Found it: capture-20261018-222651 (normal) and -222905 (-InterpJobs)
    are equally broken, so the job lifts are cleared. The new `ix=` column
    shows the big rock mesh (vertices @ 0x7946800, 22770 of them, indices
    @ 0x7A36D00) always drawing exactly 65536 indices: the renderer queued at
    most 256 DRAW_INDEX_ARRAY packets per primitive, each packet is at most
    256 indices, and the rest of the mesh (~25%) was silently dropped -- the
    missing triangles. `patches/0019` merges contiguous packets on arrival
    (exact: the primitive stream is their concatenation) and raises the
    queue to 4096 packets, with a one-time log line if that is ever exceeded.
    The vertex data itself was fine (`bad=0` everywhere).
28. Rocks confirmed whole. Next: grass cards and a wire fence drawn solid
    (capture-20261018-223430). Those draws have the alpha test OFF, no
    blending, culling off and the alpha ref still 0xBF, on 2x AA targets --
    the signature of alpha-to-coverage, which the renderer never read
    (NV4097_SET_ANTI_ALIASING_CONTROL 0x1D7C). AA surfaces are stored at
    sample resolution rather than as D3D12 MSAA, so `patches/0020` emulates
    it as an alpha test GEQUAL 0.5 when bits 0 and 4 are set on an AA
    surface and the title's own alpha test is off (PS3_RSX_NO_A2C=1 turns it
    off). The CSV's `aac=` shows the register, to confirm on the next capture.
29. Grass and fence confirmed fixed. Keats' shadow (capture-20261018-224131):
    his shadow volumes (stride-96 meshes @ 0xA0E4600.., two-sided stencil)
    are skinned per triangle in the vertex program -- each vertex carries
    the triangle's three positions (v0/v10/v13) with weights (v8/v11/v14)
    and bone indices (v9/v12/v15), loaded into BOTH address registers. The
    decompiled HLSL (from scratch\rsx_shader_cache_v2, V_D5438F37...) wrote
    every ARL to a0 while the reads used a1, so one vertex's bones came from
    another's indices and the volume was extruded from a wrong silhouette.
    The VP decompiler took the ARL destination from addr_reg_sel (the field
    that picks the register an indexed READ uses); RPCS3 and the hardware
    use D0.dst_tmp. `patches/0021` fixes it (checked with a two-instruction
    program: ARL dst_tmp=1 now writes a1).
30. Shadow confirmed. Performance (run-20261018-225055): 55-60 fps in the
    first area, 25-30 on the cliff path, 6-14 at the beach. The beach frames
    carry ~585k vertices in ~550 draws (the grass area ~258k in ~690), all
    from static meshes the renderer re-decodes every frame. The audio SPU
    group (image 40) is started and joined ~185 times a second, independent
    of the frame rate -- one group per mix block -- and each restart printed
    five flushed console lines; `patches/0022` logs the first 16 of each and
    then every 4096th (PS3_SPU_LOG_ALL=1 for all). `run.ps1 -Profile` turns
    on the runtime's sampler (PS3_SAMPLE=3): every 10 s it reports the
    hottest guest functions, host modules, threads and runtime/renderer RVAs
    (resolved offline against folklore\build\folklore.map). Next step is
    a profile taken at the beach.
31. Beach profile (run-20261019-094217, PS3_SAMPLE=3): a flat 12.4 fps (five
    vblanks a frame). Only two threads are busy: the main guest thread (~40%
    lifted code, ~30% runtime code, ~30% waiting) and the renderer (~34%
    busy). Resolved against folklore.map, the main thread's runtime time is
    almost all the out-of-line guest STORE helpers (vm_write8/16/32/64 with
    their per-store diagnostics, null-page and coherence checks) -- a quarter
    of the thread. Loads were already inline; stores never were. The
    renderer's top costs are texture_content_hash (every bound texture fully
    re-hashed each frame) and per-draw vertex decode. `patches/0023`:
    inline guest stores (ppu_recomp.h / the lifter template; a store to a
    line an SPU has reserved, or with a store diagnostic armed, still goes
    out of line; PPU_NO_INLINE_STORES=1 turns it off), a four-lane texture
    hash, and a sampler addition that attributes each non-guest sample to
    the nearest lifted function on the stack ("[samp] wait/host tid N under
    func_X") so the main thread's waits are named. Checked locally: the
    Linux build with inline stores boots to the logo movie as before.
32. First Windows run with 0023 (run-20261019-100808, no profiler): 60 fps
    through most of the walk where it used to sag, ~28 on the cliff path,
    19.7 at the end. With -Profile the run died at boot: the new wait-site
    attribution scans every thread's stack, and a thread with no stack yet
    faulted -- the crash reporter is a vectored handler, so the __try never
    got to catch it. `patches/0024` bounds the scan with VirtualQuery.
33. Beach profile with 0023/0024 (run-20261019-101347): ~16 fps under the
    sampler (vs 12.4). The main thread's store helpers are gone from the
    profile (other=4 of 230 samples); it is now ~59% lifted code and ~40%
    waiting, the waits in cellGcmSys runtime code. (The "under
    func_004EEB64" lines are that runtime code: func_004EEB64 is the
    highest-addressed lifted function, and the sampler's extent guess for
    the last entry runs on into cellGcmSys.c.) Folklore calls
    cellGcmSetWaitFlip every frame, and the HLE blocked the calling thread
    until the next vblank -- the hardware call only queues a wait for the
    RSX. `patches/0025` adds GCM_WAITFLIP_NONBLOCKING=1 (run.ps1 sets it;
    -BlockingWaitFlip restores the old behaviour) and has the sampler also
    report the first runtime return address under each wait/host sample
    ("wait-rva"/"host-rva", for the link map).
34. Non-blocking was wrong for Folklore (run-20261019-102322): the logos
    ran at 164 fps -- the title paces on this wait -- and it bogged down at
    the Game Republic logo. Reworked: GCM_WAITFLIP_DEPTH=1 (what run.ps1
    now sets) keeps a count of flips issued and flips shown (drained to
    their marker and past a vblank, one per vblank in cellGcmTickFlip) and
    waits only while more than one flip is outstanding -- the next frame's
    CPU work overlaps the last frame's vblank wait, as on hardware, but the
    title can never run more than a frame ahead of the display.
35. With GCM_WAITFLIP_DEPTH=1 the logos run at normal speed and the beach is
    22 fps (21 under the sampler). Profile (run-20261019-102803): the main
    thread is now ~75% lifted code; the waits and store helpers are gone.
    The hot lifted code is VMX maths: ~10k vmaddfp sites, each a per-lane
    loop with a libm fmaf call per lane on baseline x86-64, and 1778 vperm
    sites emitted as a 16-iteration byte loop. `patches/0026`: SIMD paths in
    ppu_vmx.h for vaddfp/vsubfp/vmaddfp/vnmsubfp/vrefp/vrsqrtefp and a
    vmx_vperm helper (pshufb + blend), all bit-exact against the reference
    path (2M random cases incl. NaN/denormal/inf, both NJ settings; the
    lifter now emits vmx_vperm, and the 20 chunks with vperm were updated
    in place); FOLKLORE_CPU_LEVEL / PS3RECOMP_CPU_LEVEL (default
    x86-64-v3, set by CMakeLists/setup.ps1) so fmaf becomes one vfmadd and
    loads use movbe. Local Linux build boots to the same point as before.
36. First Windows run with 0026 (run-20261019-120051): froze on the
    install screen (the pulsing image), running at 60 fps with no SPU
    activity after the second SPURS kernel run. Workload 0 was left
    SHUTTING_DOWN with no SPU on it, the kernel had exited, SpursHdlr0
    waited for a runnable workload and the main thread waited in
    cellSpursWaitForWorkloadShutdown. Cause: PPU lwarx/stwcx. was emulated
    per word. libsre's cellSpursShutdownWorkload (0x3000A158) reserves the
    workload state, reads the SPU status byte 16 bytes away in the same
    128-byte line, then stores SHUTTING_DOWN or REMOVABLE; on hardware an
    SPU PUTLLC to that line in between fails the stwcx., here it committed
    against the stale status. A timing race, so occasional, and probably
    also the earlier "occasional SPURS boot hang". `patches/0027`: SPU
    PUTLLC/PUTLLUC/DMA PUT commits break every PPU reservation in the
    line (hook installed by the PPU runtime), and ppu_stwcx32/ppu_stdcx64
    re-check the reservation under the lock-line lock before committing.
    Locally the break fires on the SPURS line 0-7 times per boot (each one
    a commit that used to go through stale); 11 boots all reached the
    first movie. PPU_RESV_LINE_OFF=1 turns it off for comparison.
37. With 0027 the beach is ~25.5 fps (from ~22); the opening area ~50.
    `patches/0028`, two parts. (a) Every inline guest load and store in the
    lifted code checked four things against three globals (diagnostics
    armed, below 0x10000, at or above 0xE0000000, past the mapping, plus the
    gcm ref-poll word for loads and the SPU-reservation bit for stores).
    They are now one byte per 128-byte line, `g_vm_slow_lines`
    (spu_coherency.c): bit 0 sends a load out of line, bit 1 a store. The
    runtime marks the same regions (and the line before each, for accesses
    that run into one), and GETLLAR marks the reserved line for stores. The
    check becomes shift + test + branch; static instruction count of the
    hottest beach function (func_000116DC) drops 21%. ppu_recomp.h and the
    lifter template changed, so all lifted code rebuilds. (b) The [fps]
    heartbeat gains a second line, the average frame split into: guest
    blocked in cellGcmSetWaitFlip, present thread idle, CPU waiting on the
    GPU fence, and DXGI Present -- to tell whether the main thread or the
    render side is what holds the frame.
38. Run with 0028 (run-20261019-124954): beach 27 fps, 37 ms a frame;
    guest waitflip ~1 ms, present thread idle ~12 ms (busy ~25 ms, mostly
    vertex fetch/decode), gpu wait ~2 ms, swap 0.1 ms. -Profile run
    (run-20261019-125451) after ~85 s fell to 4.2 fps with the guest
    waiting ~194 ms per frame in cellGcmSetWaitFlip: the depth wait
    compared absolute counters (shown < flip request count), so once a
    flip went missing between issue and drain the shown count could never
    catch up and every frame ran into the 100 ms cap. `patches/0029`:
    shown advances by one per new drained request (relative), and a wait
    that hits the cap resynchronizes. The same profile shows the main
    thread at the beach spending most of its samples in sys_timer_usleep
    under func_00180E0C, the main loop: `while (elapsed() <= 4700) usleep
    (10000)`, elapsed in 10 us units (constant 1e-5 at TOC-0x494), i.e. a
    47 ms wait whose condition is r25 != 0. Whether that holds outside the
    sampler is the next question, so 0029 also adds a third [fps] line:
    the main thread's time per frame in usleep, other lv2 syscalls and HLE
    calls.
    Also in progress: folklore/tools/promote_regs.py, which keeps guest
    registers in C locals inside each lifted function (stores to
    ppu_context only before calls that take ctx and at returns, from a
    dirty-set dataflow over labels/gotos; reloads of the ABI-volatile set
    after calls). 12836 of 13563 functions convert; the converted build
    boots to the same point locally. Not delivered yet.
39. Run with 0029 (run-20261019-151715): beach 38.5 ms a frame; main
    thread usleep ~7 ms, HLE ~2.5 ms (waitflip ~1.5 of it), so ~29 ms of
    game work. One WaitFlip resync fired (issued 6688, requests 6685) and
    recovered. The usleep is the main loop's frame limiter in
    func_00180E0C: when [TOC-0x2B44] is non-zero, `while (elapsed() <=
    4700) usleep(10000)` (47 ms), else `while (elapsed() <= 3000)
    usleep(10000)` (30 ms), elapsed in 10 us units since the mark at the
    top of the frame. A 29 ms frame overshoots to ~39 ms. `patches/0030`:
    PS3_USLEEP_CLAMP=<lr>:<us>,... caps the sleep at named call sites;
    run.ps1 sets 0x00180F64:1000,0x00181344:1000 (-CoarseLimiter turns it
    off). The 3000 / 4700 constants are also the place a frame-rate unlock
    would start.
    Register promotion delivered: build.ps1 runs tools/promote_regs.py
    over src/recomp into build/recomp_promoted (only changed files) and
    builds that (FOLKLORE_RECOMP_DIR); -NoPromote builds as lifted.
    Callgrind, both builds side by side over the same 10 min of the local
    boot: PPU functions with 20+ calls run 14-19% fewer instructions with
    promotion (a few up to 15% more). Default mode reloads every promoted
    register after a call; --abi trusts the PowerPC ABI (volatile set
    only, CR fields 2-4 at returns).
40. With 0030 + promotion (run-20261019-152836): the beach holds the
    game's own 30 fps cap -- 31.6 ms a frame, ~8.6 ms of it the limiter
    sleeping, so ~21 ms of game work; the render thread is busy ~24 ms.
    Elsewhere 42-47 fps. Next limits: the 30 fps limiter itself, then the
    render thread.
    Engine menu (src/engine, Dear ImGui 1.91.9 in src/third_party/imgui):
    L3+R3 or F1 opens it; settings in folklore_settings.ini
    ($FOLKLORE_SETTINGS, set by run.ps1). Frame-rate cap (original 30 / 60
    / unlimited), precise limiter (1 ms wakes), performance overlay. The
    game's four main loops (func_0017AB20, func_0017D2D8, func_0017DC20,
    func_00180E0C) now call folklore_limiter_target() / _sleep_us() in place
    of their 3000 / 4700 and 10000 us immediates (tools/patch_limiter.py
    applied to src/recomp/ppu_recomp_013.cpp; re-run it after a relift), so
    the PS3_USLEEP_CLAMP of 0030 is no longer set by run.ps1.
    `patches/0031`: rsx_live_draw_set_overlay (a hook on the present thread
    with the frame in the backbuffer, RENDER_TARGET, before Present, both
    present paths); g_cellpad_block_guest_input (the game sees an idle pad
    while the menu is open); g_usleep_clamp_enabled; and
    rsx_vertex_fetch_many, the live renderer's vertex fetch done attribute by
    attribute in 128-vertex blocks with the format switch hoisted: 20000
    random plans byte-identical to rsx_vertex_fetch_one, 43 -> 9 ns per
    vertex for a 5-attribute layout locally. fetch/decode/remap was ~60% of
    the render thread's CPU samples at the beach.
41. 60 fps cap at the beach (run-20261019-181438, capture-20261019-181438):
    white triangle fans behind Keats, a blown-out sky, 47 -> 8 fps. The log
    shows the drain decoding floats as commands ("FIFO JUMP to unmapped IO
    0x1F000000 (word 0x3F000000)"), resyncing to `put`, and then the 100 ms
    WaitFlip resyncs. Cause: the game overwrote its 2 MB command ring ahead
    of the drain. Folklore writes a whole frame and publishes `put` once,
    just after its flip; nothing checked `get` in between. At 30 fps the
    game sleeps out each frame; uncapped it runs a frame ahead, and two beach
    frames do not fit. `patches/0032`: the runtime's ring shows the guest an
    `end` just short of the oldest unread command (gcm_ring_soft_end), so
    the game's own reserve check calls the buffer-full callback, which waits
    for the drain (cellGcm_fifo_reserve; now passed the word count). The
    ring wraps at the flip when a frame the size of the recent largest would
    not fit, `put` is published at the flip, and the drain publishes its
    position every 2048 words. The drain thread no longer recycles the
    runtime's ring (it rewound `current` under the guest). New [fps] line:
    largest recent frame and time the guest waited for the drain.
42. The pub (run-20261019-190707, capture-20261019-190707): 12-17 fps. The
    picture is right (409 draws a frame), but frames are 1.56 MB of commands
    (skinned characters upload their bone constants per draw), and the frame
    time is mostly waiting: 57 ms a frame with the game's render thread in
    cellGcmSetWaitFlip for 52 and the present thread idle for 33 (busy 24).
    No semaphore ACQUIREs at all, so the RSX is not waiting on SPU work.
    Six 100 ms WaitFlip resyncs, each of which let the game further ahead
    of the renderer for good. `patches/0033`: flip markers carry their flip
    number (bits 3-7), so a skipped marker is retired by the next one and the
    WaitFlip cap no longer forces the counters apart; flips are retired as
    soon as their frame is presented (cellGcm_note_frame_presented) rather
    than at the next vblank tick; publishing `put` at the flip and the ring
    back-pressure wake the present thread. New [fps] line: drain vs
    execute+present time on the present thread, flip latency game->drain and
    drain->shown, WaitFlip timeouts.
43. With 0033 (run-20261019-202714): the pub at ~40 fps. The present thread
    is now the limit: drain 22 ms a frame, execute+present 2 ms, idle 1 ms,
    and the game held for the drain ~20 ms a frame (which the overlay counted
    as "game" time). Profile (run-20261019-203308): of the present thread's
    samples, vertex conversion ~75% (rsx_vertex_fetch_many, remap_build, the
    index loop in fetch_batches_hoisted, rsx_live_guest_ptr),
    texture_content_hash ~10%, rsx_process_method ~5%. Logo movies and the
    opening cinematic ran too fast: 0033 retired every drained flip at
    present time, so flip-paced video was no longer held to one flip per
    vblank. `patches/0034`: flips retired at present only once per vblank
    (cellGcmTickFlip counts the ticks); rsx_geometry_cache.c, converted draws
    kept across frames, keyed by layout, formats, addresses, draw ranges and
    index contents and used only if the vertex spans they were decoded from
    still hash the same (LD_GEOM_CACHE=0 off, LD_GEOM_CACHE_MB budget, 384
    by default); [fps] line with its hits and misses. Overlay: the game's
    wait for the renderer (WaitFlip + ring) shown separately, render split
    into commands vs draw + present.
44. With 0034 (run-20261019-204951): 55-60 fps through the pub and on, drain
    9-11 ms (geometry cache ~95% hits). Reported: bloom blocky/stippled
    instead of soft; Keats walks with the stick in a corner; a freeze at the
    underworld portal (sound on, picture and game stopped, log silent after
    sound/work/w_040). Also in the log: the ring back-pressure let the game
    go twice after 150 ms while the present thread was compiling shaders,
    which can overwrite unread commands. `patches/0035`: RSX convolution
    filters (min 7, mag 4: quincunx/Gaussian, used for AA resolve and blur
    upscales) sampled bilinear instead of point, logged once; XInput sticks
    read as a pair (radial deadzone, round gate stretched to the DS3's
    square one); back-pressure gives up only when the drain completes 8+
    passes in 150 ms without moving (cap 5 s); hang watchdog dumps threads
    5 s and 20 s into any stall in presented frames.
45. 0035 never reached the game: setup.ps1 resets ps3recomp to the pinned
    commit, which leaves files a patch ADDED (0034's rsx_geometry_cache.c/h)
    in place as untracked files, so on the next setup `git apply` refused
    0034 and stopped; the old runtime library stayed. setup.ps1 now removes
    every file a patch adds before applying. Engine menu: save data
    snapshots (src/engine/engine_saves.cpp) -- copies of
    gamedata\dev_hdd0\home\00000001\savedata into save_snapshots\, restore
    with confirmation, the replaced saves kept as a snapshot.
46. With 0035 applied (run-20261019-211628): stick fixed. Bloom: the log
    confirms the bloom is magnified through the RSX convolution filter
    ("convolution filter on a 640x480 texture (min 7, mag 4, kernel 2)" --
    kernel 2 is Gaussian); bilinear softened it but left the texel grid.
    Freeze reproduced by opening the in-game menu (Select): the game reads
    menu_tex/LMenu.bi5_ (as it does at the title, where it then opens
    tk_batsu.dds_ and the rest) and stops; every host thread waits in
    ntdll, main thread polls usleep(10 ms), no WaitFlip timeouts, present
    thread idle. `patches/0036`: rsx_fp_apply_convolution -- the kernel in
    the shader for convolution-filtered units (Gaussian = four bilinear taps
    at half-texel diagonals = 3x3 [1 2 1]^2; quincunx = centre 1/2 + four
    diagonals at 1/8), part of the PSO key, LD_CONVOLUTION=0 to compare;
    the stall watchdog also prints every guest thread's call chain.
47. With 0036 (run-20261019-212756): bloom confirmed smooth. Froze entering
    the portal room, as movie_003 started. Chains: main (func_0021FC6C)
    calls EnvManager(1905, 0.25) and polls the voice's position every 1 ms
    until it moves; the voice is a disc stream whose FileOpen
    (func_0015C084, through the sound library's file table) never ran, so
    the position stays 0.0, the main loop never displays movie frames,
    movie_post waits for a free display buffer and cellVdec sits at 16
    queued pictures returning BUSY. Root cause: thread 64 was the last
    thread the game ever got -- here and in both earlier freeze logs.
    sys_ppu_thread_create ignored the flags and made every thread joinable,
    Folklore creates all of its threads (FadeOut, LoadThreadMain, stream_*,
    movie_lib) without SYS_PPU_THREAD_CREATE_JOINABLE and never joins them,
    so finished threads kept their slots and the 64-slot table filled after
    an hour of play; the next create returned EAGAIN and the game's error
    print is a no-op. `patches/0037`: non-joinable threads free their slot
    as their host procedure finishes (not in sys_ppu_thread_exit, where the
    thread is still running); ids carry a per-slot generation so an exited
    thread's id is never reused; guest stacks and TLS blocks of finished
    threads are reused (both were bump-allocated, ~2000 stacks / ~250 TLS
    blocks per session); join waits for the host thread before freeing;
    the reservation list dedupes reused contexts.
    PS3_THREAD_ALL_JOINABLE=1 restores the old behaviour. Unit test (Linux,
    3000 create/exit cycles, every tenth joined): all created, ids unique,
    no slots left, stack use bounded at ~15 stacks.
48. With 0037 (run-20261019-233331): through the portal cutscene, the game
    saved (cellSaveData SAVE BCUS98147-SAVEDATA-0000), Keats' prologue
    plays. Reported: a hitch the first time each effect plays, the beams
    when absorbing a defeated Folk missing, 52-58 fps in action, 30 fps in
    the story-event scenes. Found: (1) every new shader pair was compiled
    with fxc on the present thread inside the frame (32 pixel + 12 vertex
    misses that run); (2) the present waited for the GPU to finish each
    frame before decoding the next (ld_flush at present: CPU and GPU never
    overlapped); (3) the 60 fps limiter target of exactly 16.66 ms plus its
    wake slack missed vblanks, ~56 fps; (4) func_0017ADB0 (the event-scene
    loop) has two limiter sites with the sleep BEFORE the compare, which
    tools/patch_limiter.py missed, so those scenes stayed at 30; (5)
    BLEND_COLOR was never set (D3D12 blend factor stayed 0, so draws
    blending by CONSTANT_COLOR/ALPHA drew nothing) and polygon offset was
    ignored -- both candidates for the missing beams. `patches/0038`:
    background PSO builds (TrySubmitThreadpoolCallback; draws needing a
    pending PSO are skipped, shader caches under an SRW lock), hashed PSO
    lookup, frame pipelining (rings split into two banks, two allocators,
    per-bank retire lists, sampler tables fence-stamped; ld_submit_frame
    waits only for the frame before; LD_NO_PIPELINE=1 restores), render
    scale 1-4 (surfaces/zetas/snapshots/shared depth at scale x guest size,
    viewport/scissor/copies scaled, WPOS divided in the FP HLSL, slope bias
    scaled; LD_RENDER_SCALE overrides), a present pass (full-screen
    triangle: bilinear / FXAA / box downsample, letterboxed) with the swap
    chain following the window's client area, movies through it too,
    BLEND_COLOR(2) -> OMSetBlendFactor, POLY_OFFSET_FILL -> DepthBias /
    SlopeScaledDepthBias. Port: engine menu Graphics section (render
    resolution, FXAA, background shaders), 60 fps target 16.0 ms (the flip
    paces it), patch_limiter.py handles sleep-before-compare loops
    (ppu_recomp_013.cpp: 11 sites now), ImGui frames in flight 3.
49. Cloth and hair freaking out above 30 fps (RPCS3's wiki: "cloth physics
    break above 50 FPS"). Every Havok world is stepped through func_003C913C
    (from func_0004F188): setFrameTimeMarker(frame time), then
    stepDeltaTime(1/30) until the simulation reaches the marker. The cloth
    and hair objects (32 slots of 0x75B0 bytes, updated by func_0002BA64,
    callers pass 30 Hz, a few 60 Hz) drive their anchor bodies with hard
    keyframes computed for the frame time (func_0001FE14). At 30 fps that is
    one step per frame; above it some frames take no step and others a 1/30
    step with a velocity meant for a shorter frame, so the anchors overshoot
    and snap back and the cloth hanging off them whips around (a model of
    the loop: anchors up to 6 frames off at 60 fps with 0.8 ms of jitter,
    diverging at 90+). game_patches.py patch 0x3C913C now steps exactly the
    time to the marker, in equal steps of at most 1.15x the game's step
    (folklore_physics_plan_steps in engine_settings.cpp): one step of the
    frame time per frame, the original single 1/30 step at 30 fps, no step
    under 2 ms (carried to the next frame). Engine menu: Physics, "Step
    physics by the frame time" (physics_frame_step, default on).
50. Anisotropic filtering and sharpening (patches/0039). decode_sampler
    turns mip-mapped samplers that are linear for both min and mag into
    D3D12_FILTER_ANISOTROPIC with the chosen max anisotropy (render targets
    and point-sampled lookups unchanged); a change rebuilds the sampler
    cache and its descriptor tables at the next frame boundary after
    ld_wait_idle. The present pass gains contrast-adaptive sharpening
    (presentOptions.y, after FidelityFX CAS) in all three variants -- FXAA
    sharpens only the pixels it does not smooth -- and is used whenever
    sharpening is on; movies pass 0. Engine menu Graphics: anisotropic
    filtering (ini anisotropic_filtering, default 16) and sharpening (ini
    sharpening 0/30/60/100, default off). HLSL checked with glslang.
51. Bloom breaking up into stripes at 3-4x render scale (patches/0040).
    Folklore's surfaces (run-20261020-103039): 1280x720 scene and display,
    2560x720 AA, 2048x2048 shadow map, 640x480 x2 (bloom, Gaussian
    convolution) and 256x256 x2. The blur steps its taps by guest texels, so
    at 3x each tap covered a third of its footprint. Colour surfaces smaller
    than the canvas in either dimension now stay at 1x (surface_t.scale,
    ld_surface_scale_for); viewport/scissor, WPOS, slope bias
    (render_state_t.draw_scale, keyed), copies, readback and present use the
    surface's own scale. Blits between surfaces of different scales are not
    copied (logged); a depth-tested draw into a 1x target with a scaled zeta
    is logged. Zetas still all scale. LD_SCALE_ALL_SURFACES=1 restores the
    old behaviour.
52. Motion controls (patches/0041 + folklore_hle). Every capture finished
    by itself: Folklore's cellPadSetSensorMode HLE returned OK without
    recording SENSOR_ON, so cellPadGetData left button[20..23] 0, and the
    pad reader (func_001CCF30, 0x1CD550) stores word - 512 clamped to
    -512..511 -- full scale on every axis, a gesture completed at once.
    The runtime now implements cellPadSetSensorMode/InfoSensorMode (the HLE
    forwards to them) and reads a DualShock 3 over HID on its own thread:
    054C:0268 via SetupAPI, feature report 0xF2 (else 0x00) as in RPCS3's
    ds3_pad_handler Windows path (DsHidMini SXS), buttons/sticks/pressure
    into port 0, accel X/Y/Z + gyro (LE u16 at report +41/+45/+43/+47) into
    the sensor words. cellPad_set_motion_mode: 0 automatic (DS3 sensors,
    else the old all-zero words), 1 SIXAXIS only (else at rest), 2
    auto-capture. Engine menu Controls section (ini motion_controls); the
    menu itself reads the DS3 for L3+R3 and navigation. PAD_NO_DS3=1 turns
    the HID reader off.
53. Ultrawide (patches/0042 + folklore_apply_aspect). The game builds its
    perspective projections inline from a 16:9 constant in seven TOC slots
    (-28188, -16228, -13536, -13364, -6676, +316, +4360: m00 = cot / aspect,
    e.g. func_00145B20 at 0x145D70); at the first frame end they are set to
    the active aspect (Hor+). The renderer makes canvas-sized surfaces and
    zetas wider by aspect / (16:9) (g.widen, surface_t.scale_x; viewport,
    scissor, copies, WPOS per axis), so the horizontally squeezed guest frame
    is rendered at full resolution and presented at the target shape. 2D is
    stretched. Engine menu Graphics: aspect ratio (ini aspect_ratio
    16:9/display/21:9/32:9; LD_ASPECT overrides), next launch.
54. Capture beam (soul tether) still missing. Not dropped: no unsupported
    primitives, PSO drops only during shader warm-up. The capture shaders
    take fCapturePercentMovement / fCapturePercentColor, IN.position1/2,
    weight1/2, bone1/bone2 and boneMatrix/boneMatrixLast (parameter table
    at 0x1000D930, func_001A8268), i.e. a two-bone vertex program with
    indexed constants. Needs a capture during an absorb: F2 / PS button
    now starts one, and run.ps1 dumps every shader pair's HLSL to the
    capture's hlsl\ folder.
    Capture 20261020-122946 (F2 during "Flick the controller up!"): the
    tether IS drawn -- three tri-strip ribbons (pso c1c874d8753b813a, the
    generic VFX shader also used by the glow quads, 254 vertices each,
    world x 1288.8..1293.6 / y 7.1..8.4 / z -23.7..-22.3, i.e. from Keats'
    hand to the Id, colour FFFFFFBF, UV 0..1, texture 0x099FCF80 DXT5
    256x32, additive SRC_ALPHA/ONE, alpha test GEQUAL 5/255, depth LEQUAL
    no write, cull off) into the effects buffer 0x1B40000, plus 80 instances
    of the soul-particle mesh (53dbf9f98846bdda) after them. None of them
    changes a pixel (draw dumps i0192 vs i0256: 13 pixels), while the same
    shader's quads at either end do. Not dropped (no PSO drops in those
    frames), vertex data correct. patches/0043 adds LD_PROBE_PSO /
    LD_PROBE_AB (run.ps1 sets them for these two keys): probe.txt with the
    draws' constants, texture units and texel summary, and a four-frame A/B
    of the ribbons (as asked / no depth test / no alpha test / white
    texture) visible in the capture's flip images.
    Capture 20261020-170010 (three absorbs): the c1c874 ribbons are not the
    tether. The VS run offline on probe constants puts them on Keats' hand
    (world extent 2-5 units, rebuilt every few frames), and the flips show
    them there as the swirl around the glowing hand; none of the A/B
    variants adds a beam. The draws that follow an absorb and DO depend on
    something broken are the depth-faded ones: 58c818bae4441487 (additive,
    a 9.6-unit-long mesh into the scene) and 877f5ce684d6643d (the same
    mesh, refracting the scene into the effects buffer) bind the zeta
    0x22C0000 as an A8R8G8B8 texture (format 0xA5) and rebuild depth from
    its bytes (dot(tex.wxy, k)) for a soft fade. The renderer only took the
    depth snapshot for DEPTH24 formats, so those units read guest VRAM,
    which host depth never reaches: zeros fade the effect out entirely, and
    stale bytes turn it into speckle (the "TV static" on the soul).
    patches/0044 binds the depth snapshot for an ARGB8 read of a written
    zeta and rewrites those Sample() calls to rebuild the Z24S8 bytes
    (A = depth bits 23-16, R = 15-8, G = 7-0, B = stencil 0);
    LD_NO_ZETA_ALIAS=1 turns it off. Confirmed on Windows: the beam is
    back. run.ps1 no longer sets the probe.
55. Doolin at night drops to 27-49 fps (run 20261020-195739, capture at
    frame 9898). Not the GPU: the present thread's drain takes 19-32 ms a
    frame and holds the guest for up to 25 ms. The frame has 2,134 draws
    (1,545 of them the 48-vertex particle mesh 53dbf9f98846bdda) against
    ~800 elsewhere, at ~15 us of renderer CPU each. Every draw also had
    eight texture units enabled from stale state while its shader samples
    one or two, and each enabled unit cost a linear walk of the texture
    cache (630 entries by then) plus a content-hash check; and every draw
    rescanned and FNV-hashed its whole vertex program two or three times.
    patches/0045: texture units the fragment program does not sample are
    not bound (rsx_fp_texture_units, kept per PSO; LD_ALL_TEXTURE_UNITS=1
    restores binding them all); the texture cache has a hash index; the
    vertex program's size, TXL mask and hash are memoised per start slot
    and rsx.vp_generation (bumped on every program upload). The [fps]
    report gains a line splitting the renderer's per-draw time (vertex
    fetch / shader lookup / textures / constants+state+draw) so the next
    capture shows what is left. Same patch: borderless fullscreen
    (Alt+Enter, engine menu Graphics, ini fullscreen).
56. Running without run.ps1, and sharing (patches/0046, engine_portable.cpp,
    package.ps1). The boot harness calls ps3_host_bootstrap before loading
    the ELF: it fills in run.ps1's environment where unset, keeps hdd0/hdd1,
    gamedata (saves), the shader cache and logs in one data folder (beside
    the exe or data_dir; the working directory is set there), logs to
    logs\run-*.log and frees the console when nothing captures the output,
    and finds the EBOOT from the command line, game_dir, or a folder picker
    (checked: PS3_GAME, decrypted ELF, BCUS98147 in PARAM.SFO, 6,518,936
    bytes). run.ps1 sets FOLKLORE_LAUNCHER and falls back to the exe's own
    choice when its default dump path is absent. Escape no longer quits
    (PS3_ESCAPE_QUITS=1 restores it). package.ps1 -Kind Binaries copies the
    exe, FFmpeg and VC runtime DLLs and libsre_image.bin; -Kind BuildKit
    leaves out src\recomp, src\spu_gen*, analysis and firmware_lle, and
    setup.ps1 -GameDir/-LibsrePrx regenerates them through Git Bash
    (tools/relift.sh now also runs patch_limiter.py, and KEEP_GEN=1 keeps the
    shipped src/gen). Verified in the cloud: relift + patch_limiter
    reproduce src/recomp, src/gen, src/spu_gen and src/spu_gen_lle exactly;
    lift_firmware.sh reproduces firmware_lle except libsre_recomp.h, which
    the current lifter emits with the newer inline accessors.
57. Crunchy audio in loud moments (two captures at once). cellAudio summed
    the ports and folded Folklore's 7.1 port (nChannel 8: L/R + 0.707 C +
    0.5 LFE + 0.5 rear + 0.3 side) to stereo in float, then clipped flat at
    +-1.0 -- loud overlaps distorted. And the mixing thread, after any late
    wake-up, refilled its 20 ms WASAPI buffer in one burst, reading the
    game's blocks faster than its SPU mixer writes them (gaps). patches/0047:
    a peak limiter on the final mix (1 ms look-ahead, ~0.25 ms attack, 80 ms
    release, threshold 0.97; transparent below it; AUDIO_NO_LIMITER=1 turns
    it off); a 100 ms device buffer kept ~32 ms full (AUDIO_LATENCY_MS) and
    refilled at no more than 1.25x real time; the mixing thread registered
    with MMCSS "Pro Audio". The log gets a [cellAudio] line every 10 s when
    the device ran dry, the game was late with blocks, or the limiter acted,
    which tells the remaining causes apart.
58. Replacing libsre, step 1: a golden trace of the real one. Folklore
    needs Sony's libsre (lifted from the user's firmware) for its SPU work,
    which is the one thing the repository cannot ship. It uses only ten
    cellSpurs calls (Initialize/Finalize, Attach/DetachLv2EventQueue, the
    job-chain Create/Kick/Shutdown/Join, JobGuardInitialize/Notify) and nine
    job binaries from its own EBOOT, so a native job-chain runner can stand in
    for libsre. patches/0048 (runtime/spu/spurs_trace.c) records what the real
    one does, as the reference to write and check that runner against:
    SPURS_GOLDEN_TRACE=<file> (run.ps1 -TraceSpurs) logs every libsre call
    with its registers and the 512 bytes behind each pointer argument before
    and after; every SPU GET/PUT and lock-line atomic with who issued it (the
    SPURS kernel, the job-chain policy module, or a job), its address, size,
    a content hash and the bytes the first time each (address, size, content)
    appears; and every job entry and exit with the job context and descriptor
    in LS. Polling loops fold into REPEAT lines. Off, each hook is one load
    and a branch.
59. Replacing libsre, step 2: what the trace says. folklore/docs/SPURS.md
    has the details. Folklore uses one SPU and, after 13 short-lived boot
    chains in the first 1.2 s, a single job chain for the whole session: a
    guard, then seven jobs (five binaries) with SYNCs between them, then a
    jump back. The game releases one pass with cellSpursJobGuardNotify, about
    190 times a second (~1300 jobs/s). The jobs do all their own DMA; the
    job manager only fetches the descriptor and the binary (packed in LS from
    0x4C00 in order of first use, which is where the lifted placements come
    from) and calls it with the context at 0x48F0 and the descriptor in r4.
    libsre also serves the game's cellSyncMutex calls. The full trace is far
    too big for a session (17 MB/s, 4 GB in four minutes), so patches/0049
    adds a shape mode, now the default: each kind of event is written once
    in full and then counted once a second. That includes a job run with its
    entry registers, context, descriptor, stack and LS map, and the manager's
    and kernel's operations before it. It also records SPU mailbox sends. A
    session's steady state comes to a few lines a second.
60. Replacing libsre, step 3: the second trace (shape mode) gave the job
    environment. Stack: 16 KB above a working-memory area sized by the
    descriptor's u16 at +0x1E. Nothing is cleared. The jobs throw events to
    queue 3 on port 0x11; the last job does it once a pass, which is likely
    how the game learns a pass is done. All in folklore/docs/SPURS.md. It
    still filled 1 GB in 2.5 minutes because libsre also serves the game's
    cellSyncMutexLock/Unlock (~260/s), whose argument dumps were not folded.
    patches/0050 folds every call except the job-chain setup ones into
    counts, and caps the shape table so a mistake can no longer flood the
    file.
61. Replacing libsre, step 4: the port's own SPURS. A shape trace of
    Keats' first chapter showed nothing new; the job setups were identical
    across sessions. So src/hle/spurs_native.cpp and spurs_native_job.c now
    answer Folklore's ten cellSpurs calls:
    - a host thread per kicked chain walks the command list (GUARD / JOB /
      SYNC / NEXT);
    - each job is set up exactly as the traces show jm2 doing it, then the
      lifted job runs;
    - thrown events go through the runtime's SPURS port table.
    run.ps1 -NativeSpurs selects it. Builds without firmware_lle get it
    automatically, and src/spu_gen_lle (the jobs, lifted from the EBOOT) is
    now compiled in every build. Untested in play as of this entry.
62. The port now runs on its own SPURS by default, and needs no firmware.
    The first native run (entry 61) played through Ellen's chapter 1 at 60
    fps with no chain errors or dropped events. The main thread's time in
    library calls went from 4.6 to 0.6 ms per frame, since the lifted libsre
    PPU code no longer runs. So:
    - setup.ps1 no longer asks for libsre.prx; -LibsrePrx / -WithLibsre
      still lift it, for comparison;
    - libsre_load.cpp loads Sony's library only with FOLKLORE_SPURS=libsre
      (run.ps1 -Libsre);
    - package.ps1 no longer copies libsre_image.bin;
    - README's requirements are down to the disc and the decrypted EBOOT.
    The native handlers also go through SPURS_GOLDEN_TRACE now, so
    -TraceSpurs records a native run in the same form as a libsre one.
63. Native SPURS checked against libsre, job by job. Keats' chapter 1 was
    traced on the native SPURS and compared with the earlier libsre trace of
    the same chapter. All 19 kinds of job entry match: binary, LS
    placement, r1, context, descriptor and stack frame. Two cosmetic
    differences were fixed:
    - the dynamic event port is now 0x11, as libsre's;
    - the two-job load chain no longer puts its first job's working memory
      above the previous job's binary after a wait at the guard, which
      libsre only did once.
64. folklore.exe on its own, fixed. Double-clicked, it drew the title
    screen wrongly and stopped at a black screen, while the same exe in the
    same fresh folder played normally under run.ps1. The exact cause in the
    single-process start was not found. Now the double-clicked exe acts as
    its own launcher (engine_portable.cpp): it sets run.ps1's whole
    environment and starts itself again as a child, with the data folder as
    its working folder and output to logs\run-<stamp>.log. The child is in a
    kill-on-close job. That plays normally. Closing the window used to only
    stop presenting, so a game with no visible console kept running and
    playing audio. patches/0051 ends the process when the window closes.
65. The European release (BCES00050 v1.00) is supported, from a dump the
    user provided. Aligning the two executables function by function
    (folklore/docs/REGIONS.md) showed the same code with small shifts:
    13,284 of 13,298 functions match. Ten places differ in content, one of
    them the movie set-up the AU-table fix patches. The TOC is laid out a few
    entries differently, and the nine SPU job binaries are byte-identical.
    - tools/relift.sh recognises the release by EBOOT size, uses its code
      end and switch-table hint, and writes src/recomp/folklore_region.h.
    - game_patches.py takes --region, with each fix's function, anchors and
      TOC offsets per release. US output is byte-identical to before.
    - The aspect-ratio camera constants are per release (folklore_hle.cpp).
    - The exe's title and size check follows the build's release.
    - setup.ps1 accepts both, and relifts when -GameDir is the other
      release.
    - Binaries packages are named by release.
    Lifted in the cloud: all five fixes and the ten frame-limiter sites
    apply to the EU code. Untested in play as of this entry.
66. A language setting for the European release. The game asks for the
    console language once, as it starts (cellSysutilGetSystemParamInt,
    CELL_SYSUTIL_SYSTEMPARAM_ID_LANG), and the runtime always answered
    English. The EU executable keeps CELL_SYSUTIL_LANG 1-5 (English, French,
    Spanish, German, Italian) and turns anything else into English. Its
    text, subtitle, movie and sound loaders pick their files by that value,
    from a suffix table of _jp/_uk/_fr/_sp/_ge/_it (folklore/docs/REGIONS.md).
    - folklore_hle.cpp answers the language query from the engine menu's
      new Language setting (`language =` in folklore_settings.ini) and hands
      every other setting to the runtime.
    - The game reads it once, so a change applies on the next launch. The
      menu says so when the setting and the running language differ.
    - The US build is always told English. Its code accepts the same five,
      but its disc has only the English subtitle files.
    Untested in play as of this entry.
67. Motion controls on any controller that has them, and one switch for
    them. The menu's three-way choice (Automatic / SIXAXIS / Auto-capture)
    tied motion to the DualShock 3. It is now one setting, Motion controls,
    on or off (`motion_controls = on|off`; the old values still load):
    - on: the connected controller's motion sensors drive the gestures; a
      controller without them captures by itself (cellPad motion mode 0);
    - off: every capture completes by itself (mode 2).
    patches/0052 reads a DualShock 4, DualSense / Edge or Switch Pro
    Controller over HID, USB or Bluetooth. None of them is an XInput device,
    so before this they were not seen at all. Each gives buttons, sticks and
    motion on port 0, as the DS3 does (a DS3 wins if both are connected).
    - Report layouts and set-up follow SDL's HIDAPI drivers. A Bluetooth
      DualShock 4 / DualSense is switched to its full report by reading its
      calibration feature reports. A Switch Pro gets the USB handshake, IMU
      on, its stick calibration read from SPI, and full report mode 0x30.
    - Sensors become the SIXAXIS words the way RPCS3 converts a DualShock 4:
      113 per g and 123/90 per degree/s about 512, axes negated. The Switch
      Pro's axes are turned into the DualShock 4's frame first. A test
      against built reports checks that the same pose gives the same words on
      both.
    - The sticks go through the XInput path's round-to-square gate mapping
      (entry on Keats walking at diagonals), with a smaller deadzone.
    Untested on real controllers as of this entry; the sign of each axis is
    the one thing most likely to need a flip after a real capture.
68. No sound on some PCs (user report, EU release, logs 20261027-103446/
    -103736): `[cellAudio] WASAPI Initialize failed: 0x88890008`, then the
    game ran on silently. 0x88890008 is AUDCLNT_E_UNSUPPORTED_FORMAT: the
    port asked for 48 kHz stereo float in shared mode, which Windows only
    accepts when it is the device's own mix format -- a device at 44.1 or
    96 kHz, or set up as 5.1/7.1, refused it. patches/0053 asks for
    AUTOCONVERTPCM | SRC_DEFAULT_QUALITY so Windows converts the rate and
    channel count (the old requests stay as last fallbacks), logs the
    conversion, and on failure logs the device's mix format.
69. The 1.10 update, both regions (folklore/docs/REGIONS.md, "The 1.10
    update"). A third and fourth build target: relift.sh knows the two
    update EBOOTs by size (US 6,520,504, EU 6,520,480 bytes decrypted),
    game_patches.py has their addresses ("US-1.10", "EU-1.10"), and
    folklore_region.h now records the version. All five game patches and
    the 10 limiter sites apply to both lifts; the touched functions are
    unchanged from 1.00, only moved. A 1.10 build loads the update folder's
    EBOOT (update_dir / run.ps1 -UpdateDir / a second picker), reads the
    rest from the disc dump, and on each start copies the update's three
    data files (LMonS2.bi5_, the Spanish fix, their list) into hdd0 and
    records them in install.dat_, as the game's own installer would.
    setup.ps1 -UpdateDir lifts it; package_all.ps1 -UsUpdateDir/-EuUpdateDir
    builds the two extra copies. Rumble, which 1.10 adds (its Vibration
    option), goes to XInput pads, DualShock 4 and DualSense
    (patches/0054); the DS3's on/off small motor had been sent to XInput as
    257 of 65535. Lifted and patched here; not yet built or run on Windows.
70. Downloadable content (folklore/docs/DLC.md). The engine menu's "Add DLC
    from RPCS3..." imports the packs from RPCS3's folder (or a PS3 copy of the
    game's HDD folder) into hdd0, installed as the game's own installer would
    (install.dat_). The six paid packs' 259 files are licence-type-2 EDATs:
    each .rap becomes the RIF key (src/engine/engine_dlc.cpp, AES through
    BCrypt) and ps3recomp's edat_decrypt_file decrypts with it, checking
    every block; the files keep their .edat names and the runtime opens them
    as they are once decrypted. All of a pack or none of it. Tested off
    Windows with tools/test_dlc_import.cpp on a sample of the user's real
    packs and licences: all installed, sizes match, a missing or wrong
    licence leaves the pack out, re-import is a no-op. Not yet played with
    the packs in the port.
71. 1.10 captured every Folk at once, with motion controls on and a DS3's
    sensors live (user report, first 1.10 run). 1.10 calls the new import
    cellPadGetCapabilityInfo every pad update, with its CellPadCapabilityInfo
    at sp+180 and the CellPadData it has just read at sp+308
    (func_001CE17C). ps3recomp sized that struct by CELL_PAD_MAX_CODES (64
    words) instead of the PS3's CELL_PAD_MAX_CAPABILITY_INFO (32) and zeroed
    all of it: 128 bytes too many, over the pad data. The sensor words
    (sp+352..358, read right after) came out 0, which is full scale -- an
    instant pull. patches/0055 sizes it right. 1.00 never makes the call.
72. Either release's DLC in either build (folklore/docs/DLC.md, "Packs from
    the other release"). The importer falls back to the other release's game
    folder when the picked folder has none of this build's own packs, and
    installs every English file a second time under this build's English
    name: the European executable reads English as "_uk" / "uk\" (language
    table entry 1), the North American one as "_en" / "en\" (entry 12); the
    other languages are named alike and both releases' packs carry all five.
    Tested off Windows: US packs into a European build install with their
    _uk copies (identical content, in install.dat_), a US build of the same
    folder is unchanged, re-import is a no-op. Not yet played.
73. Removing DLC (folklore/docs/DLC.md, "Removing packs"): Remove per pack
    and Remove all DLC in the menu, confirmed by a second press, after a
    save snapshot named before-removing-DLC. Carried out at the next start
    in ps3_host_bootstrap, before the game opens any file: the files
    install.dat_ records under the pack are deleted (with the cross-release
    _uk/_en copies), their lines removed, emptied folders tidied; pack 17 is
    never removed. Tested off Windows with tools/test_dlc_import.cpp
    --remove on the European test install: pack files, copies and records
    go, pack 17 is refused, re-import restores everything.
74. Short stalls (patches/0056): the [fps] lines average five seconds, so a
    single 150 ms stall -- reported as lag when the first dialogue in the
    Doolin pub opens -- only shows as 57-58 fps there (about 10-15 frames
    lost around each comic panel and room change in run-20261030-160602).
    Each frame that takes 50 ms or more now gets a [hitch] line with its
    time split between the game thread (waitflip, usleep, HLE, cellFsRead
    time and bytes on all threads) and the present thread (drain, renderer
    with its fetch/shader/texture split, GPU wait, swap), plus the shaders
    compiled, draws waiting for background shaders, texture KB uploaded and
    render surfaces created in that frame. PS3_HITCH_MS sets the threshold
    (0 turns it off). Candidates from the averages: the comic panels' 2 MB
    of synchronous reads from etc.bin_ on the disc dump (LCmc*/LCmcTex are
    not in the hdd1 cache), a new 2560x720 surface, and new pipelines.
75. Dialogue stutter (patches/0057). The [hitch] lines of the pub
    (run-20261030-173204) showed it: as each dialogue opened, five to eight
    frames in a row of about 220 ms, each one the game thread in WaitFlip
    (two 100 ms caps) while the present thread sat idle with 60 draws to
    do; "[gcm] WaitFlip: no flip shown in 100 ms (issued=N+2 drained=N
    shown=N)". The dialogue path flips twice before flushing, so the newer
    flip's marker is in the ring but behind `put`: the drain has done all it
    was given and nothing can show the flip until the guest, blocked in
    WaitFlip, flushes. WaitFlip now returns as soon as every flip the drain
    has reached is shown and get == put (logged once as "the flips not
    shown are not flushed yet"), as the PPU would on a PS3, where the call
    only queues a wait for the RSX. Other [hitch]es: the game's own 100 ms
    usleeps while loading, and single 40-60 ms renderer frames uploading
    10-20 MB of new textures when an area first appears.
76. Skipping the opening logos (tools/game_patches.py: logoSkip,
    logoAlways, logoStills). The boot sequence (v1.00 US func_001ACACC)
    plays movie 995 (the logo movie) through the full-screen movie player
    (func_0021FC6C), then shows six still logos, textures Logo0-Logo5,
    through func_001AC750 (fade in / hold / fade out, no pad check; the
    lifter splits it, the loop is in func_001AC7BC). The movie loop reads
    the pad twice per pass; Start (bit 0x8 of the pad word at +4), after the
    movie's first 40 frames, skips any movie except 995. Engine setting
    skip_logos = off / start / always (menu: Opening logos; start by
    default): with start or always the 995 exception is gone; the Start bit
    goes through folklore_logo_movie_start_bit, which notes a Start press
    during the logo movie and reports Start held for 995 with always; the
    still logos' loop leaves through its own exit when Start was pressed
    during the logos (the movie's pad read, or the engine menu's controller
    and Enter key poll) or with always. Sites per release in REGIONS. The
    legal notice after the logos (tk_titlelegal) is not touched. build.ps1
    now runs game_patches.py on the lifted code before every build, so code
    lifted before a fix was added picks it up without a relift. Tested
    here: all four lifts take the patches, also on top of the first
    version, and the patched files compile. Not yet tried on Windows.
77. Unlimited frame rate above 60 (patches/0058). Reported: unlimited was
    "a mess" on a 120/144 Hz monitor. It could never pass 60: since 0034 a
    flip is retired at most once per 59.94 Hz vblank tick (movies are paced
    by flips and ran fast otherwise), and WaitFlip holds the game to that.
    So unlimited only took the game's limiter away, the game ran a frame
    ahead and blocked, and the frames reached a 144 Hz present unevenly.
    The game times its frames by the time base (mftb, func_0021CCB4 in the
    main loops), not the vblank count, so it can run faster: with
    cellGcm_set_flip_per_present(1), set by folklore_limiter_target when
    the cap is Unlimited, a flip is retired at every present -- which waits
    for the display's own refresh (Present(1, 0)) -- except while a video
    decoder is inside a sequence (StartSeq..EndSeq, cellVdec_open_count),
    so movies keep one flip per vblank. (The first version checked for an
    open decoder, and stayed at 60: the game keeps the logo movie's decoder
    open all session, run-20261030-184043.) The guest's vblank count and handlers stay at 59.94 Hz. Not yet
    tried on Windows; things to watch above 60: game speed and timers,
    animation, and the renderer keeping up (the pub drained in 9-11 ms).
78. Depth of field (patches/0059, src/engine/engine_dof.cpp). The capture
    capture-20261031-095951 shows the game's depth of field is the pass that
    resolves the 2560x720 scene (0x1B40000) to the 1280x720 display buffer,
    one draw a frame (pso 4fb2ef46cbd180a0, after the scene and its
    distortion passes): it reads depth through the ARGB8 alias, works a blur
    factor out of it (constants c0-c7, clamped below by c7.x, the in-focus
    value), and averages two taps pushed apart along a diagonal by
    factor x (c8.x, c9.y). In focus that is the 2x resolve; out of focus,
    two offset copies of the picture. 0059 adds a general hook,
    rsx_live_draw_set_ps_replacement(hash, hlsl): a translated pixel shader
    whose text (as LD_HLSL_DUMP writes it) hashes to `hash` (FNV-1a 64) is
    built from the title's HLSL instead ([ps-replace] in the log). Folklore
    registers a replacement for 0xBF822F2AE9CE0473 (engine setting
    depth_of_field = smooth, the default): the same factor and constants,
    the original two taps where the factor is at its in-focus value, and
    out of focus a 24-tap golden-angle disc as wide as the two copies' span,
    each tap weighted by whether its own blur reaches the pixel (no sharp
    edges bleeding into the blur). Both shaders compile (glslang's HLSL
    front end). First seen on Windows in capture-20261031-111758 (3x render
    scale, 21:9): [ps-replace] for every build of the pass, the background
    softly blurred with no doubling, the character's outline clean; but the
    ground showed horizontal streaks -- the disc had been scaled per axis by
    the game's (c8.x, c9.y), and the pair is mostly horizontal (the resolve
    is a 2x horizontal one). The disc is now round on screen, its radius the
    length of the pair's offset in screen pixels. The same run met a second
    version of the pass that blurs both sides of the focus (pso
    98dbb71efb61695f, text hash 0xBC72CEB2C64A1E3F: abs(depth*c2.x - c1.x)
    - c4.y, constants one slot later), now replaced the same way, and a
    four-tap one (0x857B42FDBCA02AF1, scaled by the scene's own colour) left
    as it is.
79. Bloom flicker (capture-20261031-115639, src/engine/engine_bloom.cpp).
    The bloom: the scene copy 0x2A40000 (2560x720 times the render scale) is
    reduced to 640x480 (0x31C0000) in one pass, pso 46f31d99b7711f43, which
    takes ONE bilinear sample per pixel, times col0, minus a threshold
    (c0.x); two 8-tap gaussian passes at 640x480 (4d9321e2..., 4ec95742...,
    via 0x3300000); composite 181474cd2e468dbb (2x2 conv_gauss, times col0,
    blended onto the screen). One sample per 4x1.5 source pixels (12x4.5
    at 3x render scale) misses small bright details on one frame and hits
    them the next: the reported flicker. Replacements (engine setting
    bloom = smooth, the default): the reduction averages every source pixel
    under each 640x480 pixel (footprint from ddx/ddy, up to 8x8 bilinear
    taps, each thresholded like the game's one sample); the composite uses a
    4-tap cubic B-spline when it enlarges (footprint under 0.75 texel) and
    the original 2x2 filter otherwise -- the same shader is used for other
    copies. The B-spline taps were checked against a direct 16-tap
    evaluation. Also from this capture: the depth of field pass with a cube
    map bound on unit 3 translates with rsx_texN declarations instead of
    rsx_tex[16], so its text hash differed and it was not replaced. 0059's
    hash is now normalised (from "cbuffer PSConstants" on, rsx_tex[N] read
    as rsx_texN); the depth of field hashes are 0x7E1621B76F8AF72E (behind
    the focus) and 0x1F15BEB3C708B830 (both sides), the bloom's
    0xD5315C03A3656365 and 0x5619049F34E0928F.
80. EBOOT.BIN decrypted by the port (folklore/docs/SELF.md,
    src/engine/engine_self.cpp). No more RPCS3 "Decrypt PS3 Binaries":
    setup builds tools\unself.exe (tools/unself_main.cpp + engine_self.cpp,
    clang-cl) and decrypts into decrypted\<hash>\EBOOT.elf; folklore.exe
    decrypts a folder's EBOOT.BIN into <data>\decrypted\<title>-<version>.elf;
    an RPCS3 EBOOT.elf beside it is still used first. Discs are application
    SELFs, the updates NPDRM (EU free licence, US local licence
    UP9000-BCUS98147_00-FOLKLORE20000003.rap, looked for in RPCS3's
    dev_hdd0\home\*\exdata). Own AES-128/256 (CBC, CTR), published keys,
    stb_image's inflate. All four outputs byte-identical to RPCS3's.
    setup.ps1: the compiler step is a function (Install-Compiler), also run
    when the decrypter is first needed, which can be before setup's own
    compiler step; the download helpers moved up for that. game_dir and
    update_dir are saved from the folders, not derived from the ELF's path.
81. Ambient occlusion (engine setting ambient_occlusion: off / subtle /
    strong, default subtle; engine_dof.cpp kAmbient). Added to the depth of
    field resolve-pass replacements, which run before the HUD with the depth
    buffer on unit 1. Depth only: 1/(1-z) as distance (up to a scale; far
    plane >> near), an assumed 60 degree field of view, normals from the
    nearer neighbour on each axis, 16 taps in a disc 3% of the screen high
    turned by a 4x4 pattern, occlusion from how far each tap rises above
    the surface's plane (bias 0.1), fading for taps beyond 6% of the
    distance, into the distance (depth 0.999-0.99995) and as the blur grows.
    Multiplied in at 0.6 (subtle) or 1.0 (strong). With the original depth
    of field it keeps the game's two taps. Not in the four-tap depth of
    field scenes. Every shader combination is built once and kept (the
    renderer keeps the pointer). Values to be tuned from a capture.
    Confirmed in capture-20261031-143200 (strong, 21:9): darkening where
    wall meets floor, under and around the sofa, the suitcase and lamp
    bases and the rock crevices; flat floor even, no halos, no visible
    pattern.
82. Texture detail (patches/0060, engine setting texture_detail: original /
    sharper / sharpest, default sharper). A mip bias of 0 / -0.5 / -1.0
    (rsx_live_draw_set_texture_lod_bias, hundredths, 0 to -200) on the
    game's mip-mapped, linearly minified textures -- the ones anisotropic
    filtering applies to; render targets and point-sampled lookups are
    untouched. Live: a change rebuilds the sampler cache at the next frame
    boundary, like anisotropy. The game's own bias field in the texture
    filter register (bits 0-12) is still not read, as before.
83. SMAA 1x (patches/0061, anti_aliasing = smaa, the default for new
    settings files; post AA mode 2). The reference SMAA.hlsl at its HIGH
    preset with its AreaTex/SearchTex, zlib-packed into
    libs/video/rsx_smaa_data.h (folklore/tools/make_smaa_data.py, from
    github.com/iryoku/smaa) and inflated with stb_image's inflate. Runs in
    ld_present_pass on the game's image only, at the image's own size
    (edges R8G8, weights and result R8G8B8A8, remade when the size
    changes), before the scale / box / sharpen pass; own root signature (4
    constants, 3-SRV table, linear + point static samplers), three RTVs
    after the surface cache's. Built on first use; on any failure it logs
    "[smaa] unavailable" and presents without it. No stencil pass: the
    weights pass runs over every pixel (cheap at this size). Inflated
    data and the embedded wrapper checked against the reference; all
    entry points compiled with glslang's HLSL front end.
84. Ultrawide HUD centred (patches/0062, hud_layout = centred / stretched,
    default centred, live). From capture-20261031-143200 (21:9): every
    draw into the display buffer -- the resolve, the bloom composite and
    the HUD -- uses one vertex program (efe6d52fedb092ae) whose clip
    position is dp4(v0, c256..c259); the HUD's quads are in screen
    pixels, the full-screen passes 0..1. At PSO creation
    ld_vs_position_rows reads that pattern from the decompiled HLSL (one
    write per component of o[0], v[0] = attribute 0); per draw,
    ld_hud_centred_draw takes draws into a display buffer, depth test
    off, on a widened surface, works out their x extent on screen from
    the vertices, and if it is under 95% of the width draws them into the
    middle 16:9 (viewport and scissor narrowed by the widening). Full-
    screen passes keep the whole width. Not handled: HUD drawn with a
    depth test, or by image blits.
85. Ultrawide HUD at the edges (patches/0063, hud_layout = edges, the new
    default, hud_edge = 0-100 %, both live). From capture-20261031-111758
    (a fight, the full HUD): map and icons centred within x 80-500, y
    0-330; health/ID gauges and the folk diamond x 744-1200, y 60-300;
    button hint text x 1020-1130, y 614-650. A HUD draw centred in the
    top-left (x <= 560, y <= 432 of 1280x720) is drawn hud_edge % of the
    way from the centred strip to the left edge; centred in the top-right
    (x >= 700, y <= 432) or the bottom-right (x >= 960, y >= 560), to the
    right; anything else stays centred. By centre, because the map's
    background is a turning square. Text is a draw per letter: one that
    continues the previous draw's line (same PSO, overlapping vertically,
    starting within 4% of the screen after it) goes the same way, so a line
    is never split. Also now required for any HUD placement: an
    orthographic w row (0,0,0,w) -- the enemies' gauges have their own
    vertex programs and follow the world. Checked against the three
    captures' HUD draws: every map draw goes left, every gauge, folk and
    hint draw right.
86. Soft shadows (patches/0064, shadows = original / soft / softer,
    default soft, live). The characters' shadows are stencil volumes
    (entries 24-29); the shadow itself is one full-screen quad
    (capture-20261031-115639 draw 112: stencil GREATER ref 0x80, masks
    0xFF, blend SRC_ALPHA / ONE_MINUS_SRC_ALPHA, RGB only, no depth test,
    PS = COLOR0, VS copying COLOR0 from v3). ld_soft_shadow_draw takes
    exactly that draw (2D VS covering the target, one colour on every
    vertex) and instead: draws a mask (R8, 1 where the same stencil test
    passes, through the same depth-stencil buffer), blurs it across then
    down (13 Gaussian taps, sigma 2 taps, spaced 0.5 or 1 screen pixel,
    in host pixels, so AA targets and render scale are allowed for), and
    blends the vertex colour over the scene with alpha = colour alpha x
    mask. Where the mask is 1 the result is the game's. Masks are at the
    target's host size, remade when it changes. The 2048x2048 shadow map
    seen in some areas is not touched (no capture yet shows its use).
87. Speech bubbles with the ultrawide HUD (patches/0065). In the story
    scenes (capture-20261031-161917) each bubble is drawn next to its
    speaker as 2D draws WITH a depth test (background d5f35b69, tail
    3be499b1), then its text one letter per draw without one -- so the
    text was moved (edges) or centred while the bubble stayed put.
    ld_hud_draw_place now records the rectangles of depth-tested 2D draws
    into the display buffer each frame and leaves any HUD-candidate draw
    centred inside one where the game draws it (lines carry on as
    before). Simulated on the three captures: every bubble letter stays
    with its bubble, the skip prompt (icons and text) still goes right,
    the gameplay HUD is unchanged.
88. Menus with the "edges" HUD (patches/0066). The folk / character
    select (capture-20261031-163543) is a window of 9-slice pieces
    (208-808 x 192-544, its middle 504x288) with lines of text across it,
    drawn over gameplay (the map is still drawn): the zones split it
    between left and right. A HUD-candidate draw at least 30% of the
    screen wide and 25% high, wholly on screen, marks a menu; while one
    was drawn this frame or the last, "edges" draws everything centred.
    The gameplay HUD never has such a draw (the map's turning background
    always starts above the top edge; the folk diamond is 20% wide).
    Simulated on all six captures: the menu frames all centred (bar the
    seven pieces before the panel, which the previous frame covers in
    play), every gameplay frame unchanged.
89. Doolin frame rate (capture-20261031-164309, run-20261031-164309): 45
    fps where it drops, ~2100 draws a frame; the present thread's drain
    is 20 ms a frame (13 ms in the draws at 6.3 us each: vertex fetch
    3.1, shader lookup 2.5, textures 2.4, the rest 5.0) and the game
    waits 9.5 ms a frame for ring space -- the renderer is the limit.
    1632 of 2180 draws in a frame use one pipeline, 1471 of them one
    24-vertex mesh with one texture (a small prop placed again and
    again), each with its own transform constants. (The 17 fps segment,
    frames 10332-10338 at 0.2-1.2 s each, is the capture itself.)
    patches/0067:
    - The dispatcher counts register writes that change a value
      (rsx_dispatch.state_generation; not the draw packets nor the
      constant/program upload windows). ld_repeat_draw: a draw with the
      same generation, vp_generation, primitive, draw packets and
      fragment-program instructions as the previous draw, in the same
      frame and ring epoch (g_ld_ring_epoch: rings reset, flush, SRV
      ring restart, sampler rebuild), re-records the previous draw with a
      new constant block (and the fragment constants, which the game may
      patch in place) instead of going through fetch, PSO lookup,
      texture binding and descriptor tables. Not for draws that sample
      a render target / depth / their own target, go to a display buffer,
      were soft-shadow passes, have inline vertices, or during a capture.
      Engine setting repeat_draws (default on, F1 checkbox).
    - Each draw copies only the transform constants its vertex program
      reads (ld_vs_constant_range from the HLSL; all 512 with indexed
      reads) instead of all 8 KB: the 1632 draws above read c256-c467,
      the 2D ones c256-c259.
    - [fps] now also prints the repeated draws per frame and splits the
      rest into vertex upload, constants and descriptor tables.
90. Health / spirit gauges with the edges HUD (patches/0068). The gauge
    frames are plain 2D draws (moved right), but the coloured fills and
    their sparkle strips (capture-20261031-111758 draws 486-496: vertex
    programs b0b720a3 / 33063bb4, a unit quad scaled and moved by
    constants first) did not match ld_vs_position_rows, so they stayed
    stretched and fell out of their frames. rsx_vp_evaluate_position (in
    the VP decompiler) runs a branch-free program on the CPU, operation for
    operation as the decompiled HLSL does (checked against a hand-built
    MAD + 4x DP4 program and its decompiled text); ld_hud_draw_place uses
    it for display-buffer draws whose program is not the plain kind
    (at most 1024 vertices; every vertex must have the same w, so
    perspective overlays stay with the picture), then places them like
    any other HUD draw.
91. HUD snapping back to centred while "EXP" shows (patches/0069,
    capture-20261031-171300). With 0068 the CPU-evaluated draws also
    counted towards the menu test (entry 88), and the EXP pick-up's
    particles (one draw of ~900 vertices, vertex program 1b53627e) cover
    a large area -- enough to look like a menu window, so the whole HUD
    went centred for those frames. Only plain 2D draws (the program menus
    use) can mark a menu now.
92. Id souls (engine setting id_souls, engine_ids.cpp, the 0059 hook;
    capture-20261031-222947). The soul shader (normalised hash
    19F0164E8EE06E0E, VS 3f0077e9, one 512x512 texture) adds the texture's
    channels together and feeds that through cos(shade * c1.x + time *
    c0.x) / 4 with a large c1.x, so neighbouring texels give unrelated
    values: static, several times finer than a pixel at the PC's render
    scale. Smooth takes the shade from a blurred copy, at a third of the
    frequency, and filters the cosine to the pixel (fades to its average
    where it would alias); Clear uses the average only. Colour, glow,
    alpha, alpha test and the second target are the game's.
93. Boss fight at ~45 fps (patches/0070, capture-20261101-144056). About
    520 draws a frame, but 12 ms of renderer time (23 us a draw against
    7 us in town): the boss and arena bind 94 textures (many 2048x2048,
    ~80 MB) and every bound texture was read in full every frame to look
    for changes; the boss model is drawn four times (shadow, depth,
    colour, outline) and each pass re-hashed the same ~800 KB of vertices
    to validate its cached copy. Now: a large texture unchanged for 8
    checks gets a 66-block quick look each frame and a full check every
    16 frames (any change -> every frame again; RSX_FULL_TEX_REFRESH=1 for
    the old behaviour), and large vertex spans are hashed once a frame.
    The [fps] report gains setup / state+draw / texture-check timings.
94. Resident geometry (patches/0071, capture-20261102-161629). After 0070
    the boss fight ran 55-60 fps with ~13.7 ms drain; the largest
    remaining item was copying every draw's vertices into the per-frame
    upload ring (~30 MB, ~2.2 ms) even for unchanged geometry-cache hits.
    A cache hit now uploads its vertices and indices once into a 256 MB
    buffer kept across frames and later draws use them in place; when the
    buffer fills, the GPU is waited for and it starts again. Off with
    LD_RESIDENT_GEOMETRY=0. The [fps] report gains a resident line.
95. DLC copied in by hand (user report: a European build, RPCS3's
    BCES00050 folder with European, North American and Japanese packs
    mixed, copied into hdd0\game). Costume names showed as text IDs,
    costumes' models and textures broke, the Netherworld Core crashed and
    leaving it hung on loading. RPCS3 keeps paid packs' files as licence
    type 2 EDATs; the runtime can only decrypt klicensee (type 3) files, so
    edat_resolve handed the game ciphertext. engineDlcRepairInstalled
    (engine_dlc.cpp, called at start after the removals) decrypts every
    type 1/2 file under bin in place with a licence from hdd0\home\*\exdata
    or licences\, reports the rest in red in the menu, and adds this
    release's English names for the other release's recorded files.
    Tested off Windows (tools/test_dlc_import.cpp --repair): the North
    American sample copied in as BCES00050 -> 22 files decrypted, 13 _uk
    copies, second start a no-op; without licences, the six packs listed.
96. "Game saved" notice (engine setting show_save_notice, on by default).
    patches/0072 counts the saves cellSaveData finishes (savedata_execute
    wraps the old body: CELL_OK -> done; any error but NODATA, which is the
    title cancelling, -> failed) behind cellSaveDataHostSaveCounts; the
    engine overlay polls it each frame and shows "Game saved" (or "Save
    failed -- see the log") at the top centre for 2.5 s, fading out.
97. Item pick-up box with the edges HUD (patches/0073,
    capture-20261102-171100): the box in the bottom right is drawn right to
    left -- icon (x 1128..1192), right end, middle (952..1096), left end
    (920..952) -- and the line continuation only followed pieces to the
    right, so the left end (centred at x 936, short of the 960 bottom-right
    line) stayed in the middle. A piece touching or overlapping the one
    before on either side now goes with it.
    Combat hitches (same run, frames 2688-2691 and 3767-3770, ~300 ms):
    4000-5900 draws in a frame (about 700 usually), so the per-bank
    constant and descriptor rings (4096 draws) ran out and the drain waited
    for the GPU mid-frame (gpu wait 122 ms). The [hitch] line now has a
    second line with the mid-frame GPU waits by reason, the soft shadow
    passes and the six pipelines drawn most, to find out what those draws
    are before changing anything.
98. The combat hitches found (patches/0074, run-20261102-172056, frame
    rate unlimited): frame 4362 took 472 ms and drew 14,054 draws with 16
    soft shadow passes -- sixteen game frames drawn, one shown (the
    character pipeline 1836e474 x2688 against x168 in a frame). The drain
    stops at each flip to present it unless the guest is more than
    GCM_FIFO_CATCHUP_BYTES (64 KB) ahead, when it goes on without
    presenting (for titles that would otherwise fill their ring). A
    Folklore frame is 1-2 MB, so being 64 KB ahead only meant the next
    frame had begun: after one slow frame (a shader built for the Id soul,
    new enemies' data) the drain merged two frames, took twice as long,
    fell further behind, and so on to sixteen. Catching up now also needs
    more than two of the largest recent frames of backlog (the ring is
    2 MB, so for Folklore it no longer happens); GCM_FIFO_CATCHUP_KB=<n>
    sets it outright. The "Game saved" notice did not show in the same run
    though the save completed; it now logs "[engine] save notice" when it
    fires, is larger, lower and stays 3.5 s.
    Not enough on its own (run-20261102-173152): frame 4571 still drew 19
    frames (747 ms) -- a long fight has frames up to 1.9 MB in the 2 MB
    ring, so two frames of backlog was still reached. On the runtime's own
    ring catching up is now off altogether: the buffer-full callback
    already holds the guest until the drain has read enough, so nothing
    deadlocks, and every frame is shown (titles with their own ring keep
    the old rule).
    Still there (run-20261102-174007: frame 2510, 839 ms, 14,403 draws,
    18 shadow passes), so the catch-up rule is not what merges the frames:
    with it off the drain stops at every flip marker, and the ticker
    presents each pending flip before draining again. Just before it the
    guest issued eight flips while the drain sat at get == put with the
    last drained flip eight behind ("not flushed yet"), i.e. frames the
    drain could not see yet. patches/0075 adds a third [hitch] line: flip
    words drained, drain passes, flips issued and flip requests seen by
    the renderer since the last present, to find where the presents go.
    Answer (run-20261102-175001, 60 fps cap, frame 3300, 489 ms): 17
    flips issued, 1 flip word drained. The drain never met the other 16
    markers, so it had nowhere to stop. A fourth [hitch] line now says how
    each flip was queued (marker + put published, marker left for the
    guest to publish, no marker) and whether the markers of the flips not
    yet drained are still in the ring or have been written over.
99. The lost flip markers (patches/0076, run-20261102-180554 frame 2958,
    579 ms: 14 flips issued, all queued with a marker and put published,
    one marker reached). The guest's write limit on the runtime ring
    (gcm_ring_soft_end) comes from g_gcm_fifo_drained_ea, which the drain
    only refreshed every 2048 words and at the end of a pass. A Folklore
    frame is close to the ring's size, so every flip wraps the ring: when
    the drain jumped back to the start for the next frame, the published
    position still said "near the end", and a guest that wrapped in that
    moment was allowed to write its next frame over the one the drain had
    just begun -- marker included. The drain then ran on through frame
    after frame with nothing to stop at. The position is now published at
    every JUMP, CALL and RET (inside a CALL, the return point in the ring,
    since everything after it there is still unread).
    Helped (run-20261102-181115: 7 and 5 frames merged instead of 14-18)
    but not all of it. patches/0077: the soft end only had addresses to
    go on, and "the drain is ahead of the guest in the previous lap" (the
    guest may write up to it) looks the same as "the drain is two laps
    behind" (the guest's last lap is unread). With a frame per lap, a
    guest one frame ahead wraps into the second case. The ring now counts
    laps -- the guest's at each wrap (after publishing put), the drain's
    at each JUMP to the ring's start, and brought forward to the guest's
    when the drain is caught up with put -- and the soft end holds the
    guest at its write position while it is two laps ahead.
    Still 9 frames (run-20261102-181911), and the WaitFlip lines show why:
    get == put while flips piled up. A frame that wraps published put at
    the ring's start -- where the drain also is, whenever it has just
    taken the previous wrap. get == put then reads as "nothing to do"
    though a whole frame lies between them: the drain idled on it, the
    guest wrote the next frame over it, and its marker was gone (and the
    "caught up" lap sync made it worse, so it is removed). patches/0078:
    a wrapping frame publishes put on its JUMP instead; the drain stops
    there after the flip marker and takes the JUMP when the guest next
    publishes. The ring's full/empty ambiguity, in other words.
    Regression (run-20261102-182600): once a fight began, 2-3 fps for
    good -- "ring back-pressure ... after 150 ms; letting the guest go"
    over and over. With put on the JUMP the drain waits for the guest to
    publish in the new lap, while a guest out of room waited for the
    drain: each broke only at the 150 ms stall limit. patches/0079: the
    guest publishes its write position (not at the ring's start) before
    it waits for room, as the SDK's buffer-full callback flushes; and the
    lap counts are re-derived whenever the drain is caught up with put
    (put's lap, or the one before when put is on a wrap's JUMP; the lap
    read on both sides of put), so a skipped jump cannot hold them apart.
100. Corruption as a save loads (patches/0080, capture-20261102-183530):
    the frames as the save fades in had 11-32 draws each left out
    (drop_pso: background shader builds still running), including the
    scene composite on some -- so the screen showed the HUD without its
    picture, a stale image of another place and stray pieces for a few
    frames. A frame with any draw left out for a pending shader is now
    not presented (the last whole frame stays up), at most 20 in a row.
    LD_HOLD_INCOMPLETE=0 shows every frame as before.
101. DualShock 4 without DS4Windows (patches/0081, a player's report): the
    DualShock 4 was already read directly, but only Sony's own IDs
    (054C:05C4/09CC/0BA0). Licensed and third-party PS4/PS5-style pads
    (SDL's controller_list.h: Hori, Nacon, Razer, PowerA, Mad Catz, Qanba,
    Victrix, ZEROPLUS, Brook...) are now read the same way; only a pad's
    controller collection is opened (not its keyboard/vendor ones), and a
    HID game controller that is not in the list is logged with its VID:PID.
102. Texture dump (patches/0082, run.ps1 -DumpTextures), the first step to
    higher-resolution textures: RSX_TEXTURE_DUMP=<folder> writes each
    texture once as the renderer uploads it, as DDS (DXT as BC1-3 with its
    mips, everything else as the decoded RGBA8, cube maps as DDS cubes),
    named <key>_<w>x<h>_<format>.dds and listed in index.csv. The key is the
    full content hash mixed with format, size, remap and cube flag, so it is
    the same on every run; it is what the replacement loader will look up.
    A cache entry whose contents change three times within 60 frames of
    each other is not dumped (movie frames). Render targets never reach the
    decode path, so they are not dumped either.
103. Texture packs (patches/0083; engine menu "High-resolution textures",
    setting texture_pack / texture_pack_dir, next launch): every .dds under
    textures\replace whose name starts with a dump key replaces that
    texture at any size, uploaded through its own upload buffer (a big one
    does not fit the shared ring) and bound with its own format in the SRV
    (the guest's remap still applies to a replaced DXT texture). BC1-BC7,
    RGBA8 and BGRA8, DX10 or legacy headers, sRGB read as UNORM; RGBA files
    without mips get them box-filtered. The folder is listed once, at the
    first texture decode.
104. Auto-capture does not finish boss captures (player report): the boss
    Ids use the Time / Beat / Balance / Stop & Go mechanics, which need the
    right motion at the right moment, and auto-capture only feeds constant
    full-scale motion. Doing them needs the game's capture state. The pad
    library keeps the sensor words (minus 512) at +24..+31 of each pad in
    its pad array (1.00: 0x109547F0, 104-byte pads; 1.10: 0x10955AFC,
    108-byte pads -- 1.10 added a field), but no code in the game reads them
    there in a way the disassembly shows (the library's own accessors are
    never called). Diagnostic, src/engine/engine_motion_watch.cpp: F3 makes
    that page a guard page for 20 s, and every access is logged with the
    game call chain (host stack unwound, frames mapped back through
    function_table), sensor readers first. Next: run it during a boss
    capture, then follow the reader to the capture state.
    Round 1 (run-20261106-131249, US 1.10, a boss capture): only the pad
    library touches the sensor words, plus one reader: func_000F8FC8 (axis
    0-3) reads them from the game's own copy (TOC -21232 -> 0x10149AF8,
    +8..+14) for func_000F90A0, which keeps the motion object (1.10
    0x1014ED5C, 1.00 0x1014ED4C; TOC -21700 / -21716): ten frames of the four
    values at +64..+207 and its gesture results at +244..+259. It is
    updated from the player's update (func_000F4AC4). The capture code is
    whatever reads the motion object, so round 2 watches that instead.
    Capture completion itself: func_00144B48 ("Captured c[%d]", adds the Id
    to the collection), reached through func_000FC160.
    The flickering seed in the same capture (capture-20261106-131249) is
    the game's own blink: its sprite (PSO 52e5ea..., 128x128 texture at
    0x9814700, two quads) is drawn in every frame where it shows and not
    issued at all in the others, three frames on and three off.
    Round 2 (run-20261106-132537, Cernunnos, the Time mechanic: flick up
    when the Id is red): the readers are the player's capture controller,
    the object at 0x1014F0F0 (updated by func_000FF864 through
    func_00103008), a state machine of 36 member-function states (table at
    TOC -20596 = 0x100328F0, current state at +208, func_00100CE8 changes
    state). During the whole capture it sat in state 1, func_00104D30, which
    asks func_000F8EBC (is the controller moving: |x| or |y| over a
    threshold) and func_00100B78 (sensor axis of a history frame, scaled).
    States 2, 3 and 10 (func_00103270, func_0010394C, func_00104308) read
    the motion the same way: probably the other mechanics. Where the Id's
    colour and the capture bar live is not found yet, so engine_capture_
    finder.cpp searches memory for them while the player says what is on
    screen (F5 red / F6 not red; F7 bar up / F8 bar down; F9 restart).
    Found (run-20261106-154928): the capture bar is a copy, at
    0x1014F6DC (the capture sound object's +12), of count / target on the
    capture controller: +292 / +288 in 1.10 (+268 / +264 in 1.00, where the
    controller is 0x1014F0D4 and its state is at +184; 1.10 added 24 bytes).
    State 1 (Time) writes count / target to the bar each frame and finishes
    the capture once count reaches target; states 2, 3 and 10 compare the
    same two fields. Fix, src/engine/engine_capture_assist.cpp: while the
    controller is in state 1, 2, 3 or 10 and auto-capture is in effect
    (motion controls off, or no motion sensors reporting), the count is
    raised to the target over about three seconds and never lowered, and the
    game completes the capture itself.
105. Netherworld Core (near the Twin Trees) crash and endless loading on
    leaving it (player report, EU 1.10, run-20261102-182402): there the
    load chain uses more job binaries than the traces ever showed. Packed
    from 0x4C00 in order of use, images 63, 61 and 56 landed at LS 0x18400,
    0x28800 and 0x2B000, where they have no lift (they ran in the
    interpreter), and image 53 at 0x2E800 left no room for its working
    memory and stack, so the runner dropped it ("memory 0x2E800..0x4C400
    does not fit") and the area load waited for it forever. Fix
    (spurs_native_job.c, with patches/0084 adding
    spu_overlay_lifted_placement to the runtime): a new binary goes to an
    address it has a lift for when the packed one has none; when it would
    not fit, the chain's layout starts again from 0x4C00; and a binary
    placed high gets its working memory below it. Jobs are fetched again
    for every run, so their LS address never matters to them.
106. FolkloreLauncher.exe (src/launcher, v0.5): a Win32 + D3D11 + Dear
    ImGui window over the same settings, folder checks and DLC code the
    engine uses (engine_settings, engine_portable, engine_dlc,
    engine_self), with the renderer calls stubbed. Play saves the
    settings and starts folklore.exe, then stays until the game's window
    is up and hands it the foreground (Windows lets only the window in
    front do that). run_launcher.bat opens it in a package or a project
    folder. "Add licences (.rap)..." (engine_dlc) copies licences in and
    repairs packs still encrypted.
107. Blue screen from the launcher in a project folder (not in a package):
    the FFmpeg DLLs are in tools\ffmpeg\bin, which only run.ps1 put on
    PATH, so cellVdec opened with no decoder, the logo movie ended at once
    and started again forever behind the window's blue background.
    engine_portable now puts tools\ffmpeg\bin (up to two folders above
    the exe) on PATH when no avcodec DLL is beside the exe.
108. Title bar size (patches/0085): it showed the PS3's 1280x720 whatever
    the render scale; it now shows the size frames are drawn at (render
    scale and aspect included) and the window's when that differs. (The
    first version of the patch also rewrote four CRLF lines of
    rsx_live_draw.c and git on Windows refused it; edit those files as
    bytes.)
109. Save slots. Folklore saves through cellSaveDataListSave2/ListLoad2
    into <title id>-SAVEDATA-NNNN directories; a PS3 shows the list and
    the player picks. Headless, dispatch_func_select took the first listed
    entry (the game passes the existing saves as its fixed list, plus a
    new-save name), so every load and save went to -0000. patches/0086:
    PS3_SAVEDATA_SELECT names one directory; listings hide the others of
    its family (name up to the trailing digits), and a List save writes it
    (created when new). engine_save_slots sets it from save_slot at boot
    and reads each slot's PARAM.SFO (SUB_TITLE: character, realm, area;
    DETAIL: both chapters and play time) and ICON0.PNG (the area, 320x176)
    for the launcher's Saves page; import/export/delete are folder copies
    (CopyFileA keeps the file times the "saved" date comes from), and an
    imported save of this release gets its SFO SAVEDATA_DIRECTORY renamed
    to its slot. Duplicate copies a slot into the next free one the same
    way.
110. Icons: folklore/CMakeLists.txt writes build\folklore_icon.rc
    ("1 ICON <project>\folklore_icon.ico") and adds it to folklore and
    FolkloreLauncher when that file exists (it is made from a game texture,
    so it is gitignored like launcher_art.jpg). The launcher's window class
    already loaded icon 1; patches/0087 makes the game window's class load
    it too.
111. Ultrawide place-name popup (capture-20261107-111421): the dark bubble
    is one 1050-vertex mesh, over ld_hud_draw_place's 1024 limit, so it was
    stretched with the picture; and its text, which starts on the bubble's
    left end (first letter centred at x 545 of 1280), went to the left
    edge in the "edges" layout while the bubble stayed in the middle.
    patches/0088: the limit is 4096, and HUD backgrounds (10% x 3% of the
    screen or more) are kept per frame with where they went; a draw that
    starts a line over one (its middle within the box's height, overlapping
    it with 5% of the screen to spare, half its width or less) goes with it.
112. Speech bubbles in ultrawide (patches/0089). The story scenes' bubbles
    were left stretched with the picture (87): the game aims each tail's
    tip at its speaker through the Hor+ camera, so the tip was right, but
    every bubble was wider by the aspect's gain and crowded over the
    characters, its text stretched. Now (layouts centred and edges) a
    bubble's pieces (tail outline, body, tail fill: depth-tested 2D,
    grouped as they come -- a triangle starts a bubble unless it repeats
    the latest tail's corners, a quad joins the latest bubble it overlaps)
    and its text are drawn at the game's proportions, pinned at the tail's
    tip (the corner furthest from the middle of the other two): viewport
    left = tip x (1 - shrink). Simulated on capture-20261031-161917: three
    bubbles, each with all its letters (18, 19, 33).
113. "Search" prompt jumping right (capture-20261107-122656, after 0088):
    the prompt is world-placed text over Ellen (x 604-676, y 194-230 of
    1280x720, the same every frame); in some frames it went to the right
    edge while its pill stayed. Nothing but a box (111) could send it
    there: a CPU-evaluated effect drawn before it (e062172c, its extent
    changing with the camera) was recorded as a box moved right. patches/
    0090: only boxes left in the middle pull text to them -- 111 needs no
    more (the place-name bubble is in the middle), and a moved-out box's own
    contents already go its way by the zones.
114. Player select arrows beside "Keats" (screenshot, no capture): the
    arrows between the two names went right with Keats after 0088. The
    likely cause is 0088's vertex limit: a mesh over 1024 vertices used to
    be left stretched (and so stayed in the middle); now classified, it
    could join Keats's line or go by the zones. patches/0091: such a big
    CPU-evaluated mesh keeps its proportions but always stays in the middle
    and never continues a line.
115. Dumping with a texture pack on: a texture the pack replaces was
    already never dumped (the replacement is returned first, looked up by
    the name's first 16 hex digits, size ignored), but the dump folder kept
    the originals from earlier runs, mixed in with those still to make.
    patches/0092: with both on, dumps the pack now replaces are moved once
    per run into <dump>\replaced.
116. Player select arrows, found (capture-20261107-173348): not a big mesh
    (114 guessed wrong; 0091 stays, harmless). The names and arrows are
    plain 2D quads in one program: Ellen 464-592, Keats 688-816, then the
    right arrow 648-680 and the left arrow 600-632 (x of 1280, y 312-408).
    The arrows came right after Keats, overlapped its line and were within
    0.04 of it, so they "continued" Keats's line and went right with it.
    patches/0093: a line runs left to right -- a piece starting left of
    the previous one does not continue it. Checked on that frame: the
    arrows now stay in the middle, and all 381 letter-to-letter
    continuations of its text are kept.
117. Experience bonus after a capture (capture-20261108-123135): the bonus
    runs a strip of sparkles along the top-right bars (x 744-988, y 68-128
    of 1280x720); it is one CPU-evaluated draw (e062172c, 180 vertices)
    whose quads span most of the width, so by its centre it stayed in the
    middle while the bars went right: the sparkles showed left of the
    bars. And as a box (111) it pulled the bars it crossed to the middle --
    the HUD shifting left and back. patches/0094: a CPU-evaluated draw
    whose middle is in the bars' band (y 56-140) and whose right end is on
    them (x 744-1210) goes right; and boxes are only panels (the plain 2D
    program or a big mesh), never effects.
118. Capture bonus, second capture (capture-20261108-125702): in one frame
    the gauges' Id icons, spirit bar and "Exp x1.0" went to the middle.
    The bonus's sparkle cloud is one draw of particle quads (e062172c,
    1920 vertices; 1272 a frame later): 0088 let draws up to 4096
    vertices into placement and 0091 made those a "big mesh" -- centred,
    and a box (111) that pulled what was drawn over it to the middle.
    The place-name bubble that 0088 was for is triangles (1050, prim 5);
    patches/0095: over 1024 vertices only triangles are placed, a cloud of
    quads (prim 8) is left stretched as before 0088.
    Also: F2 capture never ended (and the game crawled until killed) in a
    run where the engine menu had not been opened -- the timer's rate was
    only read when the menu was first drawn. engine_menu.cpp reads it on
    the first frame now.
119. Item pick-up box torn apart (capture-20261108-131244, "Warcadia
    picture book, pg. 1"): the box is drawn right to left -- icon
    1128-1192, end 1096-1128, middle 759-1096, left end 727-759 (x of
    1280, y 600-664) -- each piece touching the one before, and 0093's
    "a line runs left to right" stopped the middle and left end following
    the icon: they and the text over them stayed in the middle while the
    icon and the box's right end went right. patches/0096: a piece that
    ends exactly where the previous one starts still continues it (the
    player-select arrows end 8 pixels short of Keats, so 116 holds); and
    a moved-out panel now pulls text that lies wholly on it, as a centred
    one does (safe since 0094 keeps effects out of boxes). Simulated over
    all 16 captures: only the pick-up rows change.
120. Auto-capture fills a boss's left / right bar but never finishes it
    (run-20261108-131244: "[capture-assist] capture state 2: filling the
    bar"). State 2 (func_00103270 in 1.10, func_00102B70 in 1.00) keeps a
    phase at +48 of the capture controller: 0 waiting for a swing, 1 a
    swing landed -- wait for one back the other way, 2 won -- after a
    short wait it moves to the state at +220 (func_00100CE8). The count
    is compared with the target only as a swing lands (0x103884), and
    constant full-scale motion never swings back, so the full bar was
    never noticed. engine_capture_assist.cpp: in state 2, once the count
    is full the phase is set to 2, as the game does after the last swing,
    and the log says "bar full, swing phase N -> won".
    Boss capture bar in ultrawide (capture-20261108-131244, third F2): when
    a move lands, a glow (pso a23efbba..., 360 vertices) spills past the
    bar's frame (f082820f..., 360 vertices) by about 4:3 -- the glow is
    left stretched while the frame is placed. Both are CPU-evaluated 3D
    vertex programs (world and projection matrices c256-263); the capture
    has no constants, so which check refuses the glow is not known.
    patches/0097: a "[hud]" log line the first time each CPU-evaluated
    scanout draw is placed or refused, with the reason (not evaluated, w
    varies, w not positive, full width) and its extent.
121. The boss capture bar, found (run-20261108-134234, with 0097's log;
    auto-capture finished that boss, so 120 works): the bar's two meshes
    (360 vertices each) are placed most of the time, but in the intro
    animation and on each hit they grow to x 23-1277 of 1280 (soft
    transparent edges far wider than what shows) and were then taken for a
    full-screen pass and left stretched, so the bar jumped between the
    two widths. patches/0098: a CPU-evaluated draw less than a quarter of
    the screen high is never "full width". Every other full-width
    CPU-evaluated draw in that run is at least half the screen high.
122. Boss capture bar, the hard-edged block past its ends on a successful
    input (capture-20261108-140721): not the bar's meshes (0098 placed
    them) but its flash, an effect quad (draw 246, 6 vertices) that zooms
    out past the screen's edges and is clipped to the bar by its scissor
    (x 512-766, y 570-594 of 1280x720). Judged by the quad it was a
    full-screen pass, so it was left stretched and its scissor not
    shrunk: the block was exactly x 512-766, 4:3 wider than the placed
    bar. The bar's fills and the gauges' fills are quads cut down by a
    scissor the same way. patches/0099: a draw's extent is cut to its
    scissor when that is a real clip (under 95% of the surface wide), so
    placement goes by what shows; the fills land in the zones they did.
123. Hitches in run-20261108-140721 (70 [hitch] lines):
    - Frames 21779-21815: the F2 capture itself.
    - Area loads (frames 475, 1861, 5331, 7498, 10228, 11564; each after a
      100 ms usleep frame): 93-184 ms, the renderer uploading 56-90 MB of
      textures in one frame (the texture pack's large ones among them).
    - Frame 794: 241 ms building pipelines (231 ms; 32 draws waiting) on
      a first visit; the shader cache keeps them for later runs.
    - Frames 2123-2356, in a fight: 13 hitches of ~260 ms with "ring held
      ~238 ms" and "[gcm] ring back-pressure: drain still at 0x449xxxxx,
      N KB past the guest at 0x44900000 (the ring's start), after 151 ms;
      letting the guest go". The ring is 2044 KB and a fight frame reaches
      1835 KB, so the guest wraps about once a frame; just after a wrap it
      waits for room while the drain stands a few KB into the ring, until
      the 150 ms stall check lets it go. Same shape as the deadlock fixed
      for run-20261102-182600, but at the ring's start, where that fix
      does not publish put. patches/0100: the report now also gives both
      lap counts, put, the word the drain stands on, the room asked and
      the soft end offered (32 reports), to fix it from the next run.
124. Fight hitches, found (run-20261108-145159, with 0100's report):
    "guest lap 6725, drain lap 6724; put 0x00002BE8 (ea 0x44902BE8); word
    at the drain 0x20000000" -- the drain had caught up with put, which
    stood on the wrap's JUMP back to the ring's start; the guest was at the
    start asking for room. The drain takes that JUMP only once put moves
    past it, and the guest waited for the drain: 150 ms each. The fix for
    run-20261102-182600 publishes put before waiting, but not at the
    ring's start (a drain also at the start would read put == get as
    nothing to do). patches/0101: at the start too, unless the drain is
    there -- put at the start takes the drain through its JUMP.
125. Glitchy screen after "Load Game" (capture-20261108-145159): the first
    frames of the loaded area draw with ~190 pipelines still building in
    the background (drop_pso: all 46 scanout draws in frame 714, the
    scene's composite in 717 -- black with only the HUD). Such frames are
    held back (the last whole frame stays up), but for at most 20 frames,
    a third of a second at 60 fps, less than the builds take; the capture
    slowed every frame to 300-800 ms, so there they finished in 6 held
    frames. patches/0102: held for up to a second instead, and a log line
    when the limit shows an incomplete frame.
    Confirmed (run-20261108-151126, about 27,000 frames with fights and
    loads): no ring back-pressure stalls, no incomplete frame let through,
    and the player saw no glitch after Load Game. The hitches left are the
    area loads (one frame uploading 56-89 MB of textures, 110-220 ms,
    right after the game's own 100 ms load pause) and the boot.
126. HDR output (patches/0103, engine menu and launcher: hdr,
    hdr_peak_nits, hdr_paper_white_nits, hdr_highlights). Every surface the
    game draws is 8-bit (fmt 8 throughout capture-20261108-145159), clamped
    to white, so this is inverse tone mapping of the finished picture:
    - The swap chain switches live between R8G8B8A8 and R16G16B16A16_FLOAT
      with scRGB (G10, P709) colour space (ld_hdr_sync_swapchain, once a
      present; also notes every ~60 presents whether the window's display
      has Windows' HDR on, and its reported peak).
    - The present pass (scaling, FXAA/SMAA, sharpening) and the engine
      overlay still draw in 8-bit, into a composite the back buffer's size;
      a copy of it is made before the overlay. ld_hdr_compose then writes
      the back buffer: pow 2.2 to linear, x paper white / 80 nits, and above
      a knee (0.45, on a mix of luminance and the largest channel, so
      coloured glows lift too) a gain rising smoothly to peak / paper white
      at white, scaled by the Highlights setting. Colours are scaled whole,
      never past the peak.
    - The HUD stays at paper white: the first draw ld_hud_draw_place takes
      for an overlay in a frame (at 16:9 too, where HDR runs its decision
      without moving anything) copies the display buffer first
      (ld_hdr_scene_snapshot); where the presented image differs from that
      copy the HUD drew, and those pixels are not expanded. The engine
      overlay is found the same way from the copy before it. Movies are
      expanded whole.
    Built and checked in syntax here; not yet seen on an HDR display.
127. HDR too dim (run-20261109-181746: "[hdr] display: Windows HDR on,
    peak 600 nits"): paper white had to go to its 400-nit maximum to match
    HDR off. With Windows' HDR on, SDR games are shown at its SDR content
    brightness (Settings > System > Display > HDR), here about 400 nits,
    not the 200 the setting started at; the 1000-nit peak was also beyond
    the display's 600. patches/0104 and the menus: paper white and peak are
    automatic by default (0 in the ini, new keys hdr_paper_white and
    hdr_peak): Windows' SDR white level for the window's display
    (DisplayConfigGetDeviceInfo, DISPLAYCONFIG_DEVICE_INFO_GET_SDR_WHITE_LEVEL,
    matched to the DXGI output by its GDI device name; checked about every
    five seconds) and the peak DXGI reports. Either can still be set by
    hand (paper white up to 500 nits).
128. Keyboard and mouse together with a controller (patches/0105;
    engine_input.cpp, the launcher's Controls page, the engine menu).
    - cellPad.c: once the title calls cellPad_set_keyboard_mouse (the
      engine does at start and on every change), port 0 is the controller
      (XInput or HID) with the keyboard and mouse merged in: buttons OR'd
      (pressures 255), each stick from whichever source is pushed further.
      26 actions in CELLPAD_KBM_* order (pad buttons, both sticks'
      directions, walk = half-speed movement, capture motion = sensor words
      read as a full-scale yank, as automatic capture does), two codes each:
      virtual keys (mouse buttons too, via GetAsyncKeyState) or wheel
      up/down (held 90 ms a notch). Keys count only while this process has
      the focus; keys already down when it arrives or when a port menu
      closes are ignored until released (the focusing click, the Escape
      that closes the engine menu). The fixed no-controller keyboard
      fallback stands until the first call.
    - The mouse camera: rsx_null_backend registers raw mouse input; while
      cellPad_mouse_capture_wanted (keyboard and mouse on, mouse camera on,
      no port menu) and the window is in front, the cursor is hidden and
      clipped to the client area, and WM_INPUT deltas go to cellPad. There
      they are a speed (counts/s, smoothed over 25 ms so a 125 Hz mouse
      does not stutter): sensitivity 50 = 1500 counts/s for full deflection,
      every 20 points doubling; magnitude shaped as lift + (1 - lift) *
      m^0.75 so small movements clear the game's stick dead zone.
    - Settings keyboard_mouse, mouse_camera, mouse_sensitivity,
      mouse_invert_y, mouse_deadzone, key_<action> = name[, name]
      (round trip of every default and key name tested). Rebinding: click a
      binding, wait for everything to be let go, then the next key, mouse
      button or wheel notch; Delete or a right click empties it; a key bound
      is taken off other actions. Checked in the launcher under Wine
      (keys, mouse buttons, wheel, clearing); the in-game camera feel needs
      a real mouse.
129. Two movement keys (W and A) walked instead of running: diagonals were
    scaled to the circle, 0.71 on each axis, which Folklore reads as a
    walk. A real stick in the corner of its gate reads near full on both
    axes (a DualShock 3 gives about 0 and 255), so patches/0106 pushes
    both axes all the way (half with Walk held).
130. Ultrawide: the comic-book story pages showed their panels at three
    quarters of their width, pulled in towards the centre
    (capture-20261112-203512). Each panel is drawn into a 2560x720 canvas
    through the widened camera, then copied onto the screen by a
    full-screen quad scissored to the panel. Since patches/0099 a draw is
    judged by what its scissor lets through, so the copy looked like a box
    in the middle of the screen and was placed as HUD, narrowing it a
    second time. patches/0107 leaves a full-screen draw stretched when its
    first texture is a widened surface: it is already at the screen's
    proportions. The boss bar's flash, which 0099 was for, samples its own
    texture there and is placed as before.
131. Soft-edged foliage (patches/0108, engine setting soft_foliage). The
    cut-outs: alpha test GREATER 0.75 (ref 0xBF) with blending off on grass
    and leaves (capture-20261031-095951: 1590 draws, pso cb933e02 and
    fb65f31f), and alpha to coverage (ANTI_ALIASING_CONTROL 0x111) on the
    2x-wide AA surface, which the renderer stands in for with a hard GEQUAL
    0.5 (render_state_t, decode_render_state). Both kept or dropped whole
    pixels. Now an alpha test GREATER/GEQUAL with blending off
    (render_state_t.alpha_coverage, keyed) is translated by
    rsx_fp_apply_alpha_coverage: the alpha is sharpened to one pixel across
    the reference ((a - ref) / fwidth(a) + 0.5), and that coverage is kept
    against a 4x4 ordered pattern on host pixels -- alpha to coverage
    without MSAA; the 2x-wide surface's resolve, SMAA and the downsample
    average it into partial edges. A reference outside 0.1-0.9 keeps the
    hard test (particles test GREATER ~0 while blending and are excluded
    anyway). The pattern reads "(input).position" so ld_scale_wpos does not
    turn it into guest pixels. Edges alone hardly changed the shimmer in a
    simulation (thin blades sliding by sub-pixel steps, scored against
    36-sample coverage at display size): far away the mips blur a blade's
    alpha under 0.75 everywhere, so the hard test keeps none of its ~10%
    true coverage and it blinks in and out. So unit 0's samples record their
    mip level (rsx_fp_apply_cutout_lod, after the other Sample() rewrites;
    the level from GetDimensions and the coordinate's derivatives), and the
    alpha is scaled by 1 + 0.1 per level and its ramp widened by 0.4 per
    level (capped at 4 levels). Simulated: close up the error against true
    coverage 0.0075 -> 0.0048; at 2.5-8 texels per pixel coverage 0 ->
    0.08-0.14 (true 0.10) and the error about halved. Generated HLSL (single
    target, MRT, literal and fp_alpha.x reference, a cube map on unit 0
    left alone) compiled with D3DCompile ps_5_0 under Wine; not yet seen in
    the game.
132. Full-resolution effects (patches/0108, engine setting
    full_res_effects). The colour surfaces under the canvas size stay at
    1x (entry 51). Apart from the bloom (replaced, entry 79) the only 3D
    pass among them is the water reflection: the scene again, depth-tested,
    into 640x480 0x31C0000 (capture-20261106-131249 draws 1811-1827,
    capture-20261101-144056 1627-1675), sampled by the water (pso
    61d61106, unit 4) -- and the bloom reuses the same 640x480 memory later
    in the frame. With the setting on, a depth-tested draw into a reduced
    surface goes to a twin of it at the render scale (surface_t.raised,
    surface_get_variant; not widened, so ultrawide HUD placement ignores
    it), as does a blended pass when the twin was written last (the tint
    quad, draw 1827); the bloom's passes stay on the 1x surface. Texture
    reads of the address take the twin written last, clears clear both,
    and render_state_t.draw_scale follows the twin (viewport, WPOS, slope
    bias). The zetas were already canvas-scaled, so the reflection's depth
    now matches its colour.
133. Texture pack hitches (run-20261113-170825, patches/0109). Of its 37
    hitches, the ~100 ms ones with the game thread in usleep are the
    game's own waits while loading; a few first frames of a new area
    upload 30-85 MB of the game's textures. The ones in play: frames 1106,
    7714, 13580, 14687 and 33559, 25-130 ms in textures with almost none of
    the game's uploaded -- texture pack replacements (448 in use), each read
    from disk, and given mipmaps when the file had none, on the render
    thread the first time the game used the texture. ld_texture_pack_load
    is split into ld_texture_pack_prepare (file, checks, mipmaps; any
    thread) and ld_texture_pack_upload (render thread). A replacement not
    yet read is queued for two below-normal-priority threads
    (ld_texture_pack_request); the game's own texture is bound meanwhile
    (texcache_t.pack_pending) and swapped for the replacement the first
    time it is drawn after the file is ready (ld_texture_pack_take). Not
    dumped while pending. LD_TEXTURE_PACK_SYNC=1 loads on the render thread
    as before. Left alone: frames 58020 and 65035 (100-125 ms with the
    renderer at 9-13 ms and the game thread in nothing measured) and 5978
    (45 ms waiting for the GPU), one each.
134. Surround sound (patches/0110, engine setting audio_output). Folklore
    opens one 8-channel cellAudio port (PortOpen nChannel=8, nBlock=16),
    which the mixer always folded down to stereo for WASAPI; Windows then
    upmixed that to the device (the tester's: 8 channels). The 8 channels
    are in the PS3's order: front L/R, centre, LFE, surround L/R, rear L/R
    (RPCS3 issue 11066, from the SDK documentation). Now the mix has 2, 6
    or 8 output channels (s_out_channels): 7.1 is opened as float
    WAVEFORMATEXTENSIBLE with Windows' 7.1 mask 0x63F (FL FR FC LFE BL BR
    SL SR), so the PS3's surround pair goes to SL/SR and its rear pair to
    BL/BR; 5.1 (mask 0x3F) folds the rear pair into the surround pair at
    0.707; stereo is the old fold-down, unchanged. Automatic takes the
    channel count of the default device's mix format; a layout the device
    refuses falls back 7.1 -> 5.1 -> stereo. The limiter takes one gain for
    all channels. cellAudioOutConfigure now logs and remembers the channel
    count the game asks for, and GetConfiguration/GetState report it back
    (they said stereo). Routing checked by mixing a tone on each of the
    eight PS3 channels through audio_mix_one_block for each layout (built
    with MinGW, run under Wine); not yet heard on speakers.
135. Captures name textures by their dump/pack key (patches/0111): each
    enabled unit in draws.csv's texture column is followed by #<key>
    (ld_texture_replace_key of its cached copy's content hash, the name the
    dump writes and a pack file starts with) and "+pack" when the bound
    copy is a replacement (ld_capture_texture_key). For finding which file
    a texture on screen is -- first use: Doolin's scrolling cloud shadows,
    whose upscaled replacement looks wrong.
136. Texture ignore list (patches/0112). ignore.txt in the textures folder
    (the parent of the pack or dump folder) or in the pack or dump folder
    itself, all read once at start: one key per line (16 hex digits at the
    start, then the end, whitespace or _ . - , -- so file names work; #
    and ; lines are notes). A listed key is skipped when the pack folder
    is scanned (logged "[tex-ignore] not using ...") and never dumped.
    First entry: 5D64FB8D09B517E3, Doolin's cloud-shadow map (1024x1024
    DXT1, bound on almost every ground draw, capture-20261114-213244): its
    2048x2048 upscale turned the soft gradients into hard-edged patches.
137. Scene at screen width (patches/0113, engine setting
    scene_screen_width, off by default, next start). The 3D scene is the
    PS3's 2x-wide AA buffer (2560x720: 0x2A40000, 0x1B40000, zeta
    0x22C0000), resolved to the 1280x720 screen by the depth-of-field
    pass, so at 3x on 21:9 it, every transparent effect and its depth are
    10240x2160 -- the GPU load behind run-20261113-175149's 60-75 fps
    (5-8 ms a frame waiting for the GPU, ~360 blended draws). With the
    setting on and a render scale of 2 or 3, a canvas surface at least
    twice the canvas across and less than twice down (ld_surface_halved)
    gets half the canvas's horizontal scale (surface_t.halved), and so does
    its zeta (zdepth_t.scale_x, which now sizes the zeta, its depth
    snapshot and the snapshot dispatch). Viewports, scissors, WPOS and
    draw_scale_x follow from ld_surface_scale_x_for as before. Widened-ness
    (ultrawide HUD placement, 0107's widened-picture test) counts a halved
    surface at twice its scale (ld_surface_widened), and the HUD strip uses
    its unwidened scale. engine_dof.cpp's ambient-occlusion aspect and
    depth-of-field disc assumed a 2x-wide scene (0.5); they read
    LD_SCENE_SQUEEZE, which ld_apply_ps_replacement defines as 1.0 in
    front of a replacement that uses it when the scene is at screen width
    (the shader disk cache keys on the text, so the two compile apart).
    Not yet run.
138. Crash in a cutscene (run-20261117-174605, patches/0114). Frame 90264
    took 9212 ms, 9205 ms of it in vertex fetch (normally under 1 ms a
    frame); during it CreateGraphicsPipelineState failed with E_FAIL (the
    device not removed), and the log ends there. No draw reaches that
    honestly: the likely reading is one draw whose batches added up to
    tens of millions of vertex references (a BEGIN/END carries any number
    of 256-vertex packets, merged when contiguous), its fetch buffers
    growing to gigabytes until allocations, then the pipeline build, then
    the process failed. A draw of more than 4M references
    (LD_MAX_DRAW_VERTICES overrides) is now left out before fetching
    (counted as drop{fetch}) and the first eight are logged with their
    batches, packets, primitive, index array, pipeline and surface, to see
    where such a draw comes from if it happens again.
139. Follow-ups (run-20261117-181520, run-20261119-182012, both with
    0113's screen-width scene on): no draw over the 0114 limit and no
    pipeline failures, the second a long session at ~90 fps. The audio
    line: "WASAPI: 48000 Hz 7.1 (automatic); the device is 48000 Hz, 8
    channels" -- and the game configures 5.1:
    "AudioOutConfigure(audioOut=0): 6 channels". So its port carries a 5.1
    mix (front, centre, LFE, surround pair) and the PS3's rear pair is
    presumably silent; on a 7.1 output the surround pair plays from the
    side speakers (Windows' SL/SR), as a 5.1 source on a 7.1 PS3 setup
    would. Shipped as v0.65.

`run.ps1 -Libsre` runs on Sony's libsre instead, for comparison (entry 62). Locally (stand-in
data), HLE crashes in `sgx-audio-thr` within 25 s; the real libsre runs on to
the logo movie open, which needs the real movie files.

Still open (HLE path): the `sgx-audio-thr` thread (tid 8) calls through garbage function
descriptors in the sound library's heap (r2 ends up 0x4503xxxx). It happens on
Windows with real data too, so it isn't caused by the stand-in data.

All seven are general fixes, worth sending upstream once confirmed on Windows.

## Next steps

1. Windows run with the real libsre: logo movies, then the title screen.
2. Lift any job placements the log reports as interpreted.
3. Logos → title screen. Watch for unlifted SPU job misses (`logs\spu_miss`),
   cutscene decode (cellVdec/FFmpeg) and audio streaming.
4. Menus → gameplay → SIXAXIS gesture mapping.
