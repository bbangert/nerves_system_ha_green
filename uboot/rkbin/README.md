# Rockchip rkbin blobs

RK3566 DDR-init TPL and RK3568 BL31 for U-Boot's binman. The BL31 goes into
`u-boot.itb`. The DDR blob is present only because binman refuses to finish
without a TPL: it ends up in an `idbloader.img` that is never installed, since
the board's stock first-stage loader does its own DDR init.

Source: https://github.com/rockchip-linux/rkbin, commit
`3e288fe814e059dd06833495f845cab04ac20a5c` (2026-06-26). Home Assistant OS
18.4 builds its Green U-Boot with the older DDR v1.18 and BL31 v1.43 from
commit `b4558da0860ca48bf1a571dd33ccba580b9abe23` (2023-07-26). License:
`LICENSE` (also `LICENSES/LICENSE.rockchip-rkbin`), the repository's license
text at that commit, verbatim.

| File | rkbin path | sha256 |
| --- | --- | --- |
| `rk3566_ddr_1056MHz_v1.26.bin` | `bin/rk35/rk3566_ddr_1056MHz_v1.26.bin` | `9966c21aadf00737ccecc2fad6fe3c902ff26956433029f70dfd759d4f60616a` |
| `rk3568_bl31_v1.46.elf` | `bin/rk35/rk3568_bl31_v1.46.elf` | `c81ac7e8e1fd727cf7f0db62a9aaea760bde2b270e34d98eb264a264b86df749` |
| `LICENSE` | `LICENSE` | `1b3cfbd212ef0e645b34aa6beee07343ce954a4f512338f12317ab297a9c9829` |
