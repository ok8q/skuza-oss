# Title

RX 580 (Polaris) support: legacy-barrier fallback behind an env flag

# Body

VODKA (tested 0.9.1) exits immediately on a Radeon RX 580 8 GB:

```
WARN larp_gpu::host: host device: skipping unsupported adapter vendor=4098 device=26591
     error=the host device has no D3D12 enhanced barriers (D3D12_OPTIONS12.EnhancedBarriersSupported)
ERROR larp_gpu::host: host device: no D3D12 device; command lists will not run
Error: VODKA requires Direct3D 12 enhanced barriers (0x887A0004).
```

Polaris (GCN) drivers never report `EnhancedBarriersSupported`, so RX 580-class
cards — still a large budget-PC base — are locked out completely, even though
the rest of the stack could potentially run.

I looked at the source to see how big a fallback would be:

- The rejection itself is localized: `enhanced_barriers()` in
  `crates/larp-gpu/src/host.rs` (~line 4632) plus a DXR gate in `dxr.rs`.
- All title/layer synchronization funnels through `crates/larp-gpu/src/barriers.rs`
  (~4,200 lines) as enhanced barriers on `ID3D12GraphicsCommandList7`.
- Title textures are created in their final layout via `ID3D12Device10`.

Request: an opt-in legacy mode (e.g. `LARP_LEGACY_BARRIERS=1`) that

1. accepts adapters without enhanced barriers in `enhanced_barriers()`,
2. translates the records in `barriers.rs` to legacy
   `ID3D12GraphicsCommandList::ResourceBarrier` calls (split barriers can
   collapse to full barriers — slower but correct),
3. creates host textures in COMMON state and transitions explicitly.

Proof this class of hardware can run the title at all: the OldWolf/Simo fork
of VIctory already runs this game on an RX 580 by translating everything to
legacy D3D12 (it gets ~8–12 fps, CPU-bound, but it boots and plays). VODKA's
much faster prep path on top of a legacy-barrier backend would be a huge win
for these users.

I understand wave-32 shaders, descriptor indexing tier, and mesh shaders are
separate gates after barriers; happy to test iteratively on the RX 580 and
report exactly where it stops next.

Environment: Windows 11, RX 580 8 GB (vendor 1002, device 26591),
driver 31.0.21925.1001. Command:
`vodka.exe run game_scarlett_master.exe --execute --console series-s`
