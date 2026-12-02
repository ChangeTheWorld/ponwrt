# AN7581 ClankerNPU (NOWIFI)

This device-specific integration builds ClankerNPU for the Nokia XG-040G-MD
(AN7581) with `SOC=AN7581 WIFI=NOWIFI`.

- Upstream: https://github.com/ClankerConstruction/ClankerNPU
- Pinned source commit: `735529c10d5120e10f7e4a6ddf97fb384fce9903`
- Required host compiler: `riscv64-unknown-elf-gcc` (upstream tested GCC 14.2)
- Firmware output: `an7581_npu_rv32.bin` and `an7581_npu_data.bin`
- Installed under `/lib/firmware/airoha/`; the Nokia MD device tree requests
  these exact names.

The source is fetched during the local OpenWrt package build; it is not copied
into this repository. The package intentionally does not redistribute the
resulting firmware binaries. Keep use and distribution within the authorization
granted by the upstream author.

Build prerequisite on the OpenWrt build host:

```sh
riscv64-unknown-elf-gcc --version
```

If the compiler uses a non-default prefix, set `RISCV_PREFIX` when invoking
the package build. The package build fails explicitly if the compiler is absent.
