---
title: Bigme B6を買ったらBLUしてroot取る記事
date: 2026-12-02
tags: ["Android", "E-Ink", "Bigme", "root化", "BLU"]
---

ハードオフとかいう中古屋で結構きれいな Bigme B6 を 16.5k で買ったので、とりあえずBLUしてMagisk焼くまでのガイドです。

## スペック

ハードウェア

| Basic | Spec Sheet |
| --- | --- |
| SoC | MediaTek MT6765 (Helio P35) |
| CPU | 8x Cortex-A53 |
| GPU | PowerVR GE8320 |
| Memory | 4GB |
| Storage (eMMC?) | 64GB |
| Display | E-Ink, black 300ppi (1448x1072), color 150ppi (4096色) |
| Battery | 2100mAh |

ソフトウェア

| App | Version |
| --- | --- |
| Android | 14 (12ベース) |
| Linux | 4.19.191 (non-GKI) |
| ファームウェア | Bigme_V1.0 |
| Bigme OS | 2.2.6 |
| GMS | 野良 |

初代 HiBreak をベースにスペックダウンして Android 14 を移植したっぽい。

当然カーネルソースは非公開です。気が向いたらGPLヤクザします。

ケースはついてきませんでした...

## 本編

テスト環境 (Arch Linux):
- Linux 7.3.x
- Python 3.14.10
- uv 0.13.11
- Systemd 262.2
- android-tools 37.0.0.p1
- mtkclient f591dcffa90684ea6e6973c373dd06a8a0a5c640

多分普通のLinux系環境にPythonとandroid-toolsを入れたらできると思います。
Windowsは知らん。

### 1. mtkclientのセットアップ

まずはudevで一般ユーザーにmtkclientの通信手段を許可してください。

`/etc/udev/rules.d/71-mtkclient.rules` に

```
SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", ATTR{idProduct}=="2000", MODE="0660", TAG+="uaccess"
SUBSYSTEM=="usb", ATTR{idVendor}=="0e8d", ATTR{idProduct}=="0003", MODE="0660", TAG+="uaccess"
```

と書いて

```bash
sudo udevadm control --reload-rules
```

をすればok。

どうしても嫌なら今後のPython実行は `sudo ./.venv/bin/python` で行ってください。

次に

```bash
git clone --filter=blob:none https://github.com/bkerler/mtkclient
cd mtkclient
uv venv
. ./.venv/bin/activate
uv sync
```

### 2. 端末の準備

設定アプリでビルド番号を連打してDeveloper optionsを召喚したら、

- OEM unlocking
- USB debugging

を有効化してください。

### 3. preloaderモードに入れる

```bash
python mtk.py printgpt
```

を実行して待ちつつ、別ターミナルで

- 電源オフ
- `adb reboot`
- `adb reboot edl`

のどれかをしてください。

```
❯ python mtk.py --debugmode printgpt
Preloader - Status: Waiting for PreLoader VCOM, please reconnect mobile/iot device to brom mode

Port - Hint:

Power off the phone before connecting.
For brom mode, press and hold vol up, vol dwn, or all hw buttons and connect usb.
For preloader mode, don't press any hw button and connect usb.
If it is already connected and on, hold power for 10 seconds to reset.


.....Port - Device detected :)
Preloader - Detected regular mode !
Preloader - 	CPU:			MT6765/MT8768t(Helio P35/G35)
Preloader - 	HW version:		0x0
Preloader - 	WDT:			0x10007000
Preloader - 	Uart:			0x11002000
Preloader - 	Brom payload addr:	0x100a00
Preloader - 	DA payload addr:	0x201000
Preloader - 	CQ_DMA addr:		0x10212000
Preloader - 	Var1:			0x25
Preloader - Disabling Watchdog...
Preloader - HW code:			0x766
Preloader - Target config:		0x0
Preloader - 	SBC enabled:		False
Preloader - 	SLA enabled:		False
Preloader - 	DAA enabled:		False
Preloader - 	SWJTAG enabled:		False
Preloader - 	EPP_PARAM at 0x600 after EMMC_BOOT/SDMMC_BOOT:	False
Preloader - 	Root cert required:	False
Preloader - 	Mem read auth:		False
Preloader - 	Mem write auth:		False
Preloader - 	Cmd 0xC8 blocked:	False
Preloader - Get Target info
Preloader - 	HW subcode:		0x8a00
Preloader - 	HW Ver:			0xca00
Preloader - 	SW Ver:			0x0
Preloader - ME_ID:			27380433235E3444C04EED486FABB124
Preloader - SOC_ID:			1302823215097D245C80AFFD9D43646DCFFF1C0B8CBEFD5E0B6E3471E41DAB66
DaHandler - Device is unprotected.
DaHandler - Device is in Preloader-Mode.
DAXFlash - Uploading xflash stage 1 from MTK_DA_V5.bin
XFlashExt - Patching da1 ...
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "hash_check" in preloader
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "get_vfy_policy" in preloader
XFlashExt - Patching da2 ...
XFlashExt - Security check patched
XFlashExt - DA version anti-rollback patched
XFlashExt - SBC patched to be disabled
XFlashExt - Register read/write not allowed patched
DAXFlash - Successfully uploaded stage 1, jumping ..
Preloader - Jumping to 0x200000
Preloader - Jumping to 0x200000: ok.
DAXFlash - Successfully received DA sync
DAXFlash - Uploading stage 2...
DAXFlash - Upload data was accepted. Jumping to stage 2...
DAXFlash - Boot to succeeded.
DAXFlash - Successfully uploaded stage 2
DAXFlash - DA SLA is disabled
DAXFlash - EMMC FWVer:      0x0
DAXFlash - EMMC ID:         11S000
DAXFlash - EMMC CID:        2f011131315330303010f620df806ceb
DAXFlash - EMMC Boot1 Size: 0x400000
DAXFlash - EMMC Boot2 Size: 0x400000
DAXFlash - EMMC GP1 Size:   0x0
DAXFlash - EMMC GP2 Size:   0x0
DAXFlash - EMMC GP3 Size:   0x0
DAXFlash - EMMC GP4 Size:   0x0
DAXFlash - EMMC RPMB Size:  0x400000
DAXFlash - EMMC USER Size:  0xeaa000000
DAXFlash - Starting DA extensions ...
DAXFlash - Extensions were accepted. Jumping to extensions...
DAXFlash - Boot to succeeded.
DAXFlash - DA Extensions successfully added at 0x4fff0000
Main - Handling da commands ...

GPT Table:
-------------
boot_para:           Offset 0x0000000000008000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID f57ad330-39c2-4488-b09b-00cb43c9ccd4, Type EFI_BASIC_DATA
para:                Offset 0x0000000000108000, Length 0x0000000000080000, Flags 0x0000000000000000, UUID fe686d97-3544-4a41-21be-167e25b61b6f, Type EFI_BASIC_DATA
expdb:               Offset 0x0000000000188000, Length 0x0000000001400000, Flags 0x0000000000000000, UUID 1cb143a8-b1a8-4b57-51b2-945c5119e8fe, Type EFI_BASIC_DATA
frp:                 Offset 0x0000000001588000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID 3b9e343b-cdc8-4d7f-a69f-b6812e50ab62, Type EFI_BASIC_DATA
nvcfg:               Offset 0x0000000001688000, Length 0x0000000002000000, Flags 0x0000000000000000, UUID 5f6a2c79-6617-4b85-02ac-c2975a14d2d7, Type EFI_BASIC_DATA
nvdata:              Offset 0x0000000003688000, Length 0x0000000004000000, Flags 0x0000000000000000, UUID 4ae2050b-5db5-4ff7-d3aa-5730534be63d, Type EFI_BASIC_DATA
md_udc:              Offset 0x0000000007688000, Length 0x000000000169a000, Flags 0x0000000000000000, UUID 1f9b0939-e16b-4bc9-bca5-dc2ee969d801, Type EFI_BASIC_DATA
metadata:            Offset 0x0000000008d22000, Length 0x0000000002000000, Flags 0x0000000000000000, UUID d722c721-0dee-4cb8-838a-2c63cd1393c7, Type EFI_BASIC_DATA
protect1:            Offset 0x000000000ad22000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID e02179a8-ceb5-48a9-3188-4f1c9c5a8695, Type EFI_BASIC_DATA
protect2:            Offset 0x000000000b522000, Length 0x0000000000ade000, Flags 0x0000000000000000, UUID 84b09a81-fad2-41ac-0e89-407c24975e74, Type EFI_BASIC_DATA
seccfg:              Offset 0x000000000c000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID e8f0a5ef-8d1b-42ea-2a9c-835cd77de363, Type EFI_BASIC_DATA
sec1:                Offset 0x000000000c800000, Length 0x0000000000200000, Flags 0x0000000000000000, UUID d5f0e175-a6e1-4db7-c094-f82ad032950b, Type EFI_BASIC_DATA
proinfo:             Offset 0x000000000ca00000, Length 0x0000000000300000, Flags 0x0000000000000000, UUID 1d9056e1-e139-4fca-0b8c-b75fd74d81c6, Type EFI_BASIC_DATA
nvram:               Offset 0x000000000cd00000, Length 0x0000000004000000, Flags 0x0000000000000000, UUID 7792210b-b6a8-45d5-91ad-3361ed14c608, Type EFI_BASIC_DATA
logo:                Offset 0x0000000010d00000, Length 0x0000000000b00000, Flags 0x0000000000000000, UUID 138a6db9-1032-451d-e991-0fa38ff94fbb, Type EFI_BASIC_DATA
md1img_a:            Offset 0x0000000011800000, Length 0x0000000006400000, Flags 0x0000000000000000, UUID 756d934c-50e3-4c91-46af-02d824169ca7, Type EFI_BASIC_DATA
spmfw_a:             Offset 0x0000000017c00000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID a3f3c267-5521-42dd-24a7-3bdec20c7c6f, Type EFI_BASIC_DATA
scp_a:               Offset 0x0000000017d00000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID 8c68cd2a-ccc9-4c5d-578b-34ae9b2dd481, Type EFI_BASIC_DATA
sspm_a:              Offset 0x0000000017e00000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID 6a5cebf8-54a7-4b89-1d8d-c5eb140b095b, Type EFI_BASIC_DATA
gz_a:                Offset 0x0000000017f00000, Length 0x0000000001000000, Flags 0x0000000000000000, UUID a0d65bf8-e8de-4107-3494-1d318c843d37, Type EFI_BASIC_DATA
lk_a:                Offset 0x0000000018f00000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID 46f0c0bb-f227-4eb6-2fb8-66408e13e36d, Type EFI_BASIC_DATA
boot_a:              Offset 0x0000000019000000, Length 0x0000000002000000, Flags 0x0000000000000000, UUID fbc2c131-6392-4217-1eb5-548a6edb03d0, Type EFI_BASIC_DATA
vendor_boot_a:       Offset 0x000000001b000000, Length 0x0000000004000000, Flags 0x0000000000000000, UUID e195a981-e285-4734-2580-ec323e9589d9, Type EFI_BASIC_DATA
init_boot_a:         Offset 0x000000001f000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID e29052f8-5d3a-4e97-b5ad-5f312ce6610a, Type EFI_BASIC_DATA
dtbo_a:              Offset 0x000000001f800000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 9c3cabd7-a35d-4b45-578c-b80775426b35, Type EFI_BASIC_DATA
tee_a:               Offset 0x0000000020000000, Length 0x0000000000500000, Flags 0x0000000000000000, UUID e7099731-95a6-45a6-e5a1-1b6aba032cf1, Type EFI_BASIC_DATA
vbmeta_a:            Offset 0x0000000020500000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 8273e1ab-846f-4468-99b9-ee2ea8e50a16, Type EFI_BASIC_DATA
vbmeta_system_a:     Offset 0x0000000020d00000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID d26472f1-9ebc-421d-14ba-311296457c90, Type EFI_BASIC_DATA
vbmeta_vendor_a:     Offset 0x0000000021500000, Length 0x0000000000b00000, Flags 0x0000000000000000, UUID b72ccbe9-2055-46f4-67a1-4a069c201738, Type EFI_BASIC_DATA
md1img_b:            Offset 0x0000000022000000, Length 0x0000000006400000, Flags 0x0000000000000000, UUID 9c1520f3-c2c5-4b89-4282-fe4c61208a9e, Type EFI_BASIC_DATA
spmfw_b:             Offset 0x0000000028400000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID 902d5f3f-434a-4de7-8889-321e88c9b8aa, Type EFI_BASIC_DATA
scp_b:               Offset 0x0000000028500000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID bece74c8-d8e2-4863-fe9b-5b0b66bb920f, Type EFI_BASIC_DATA
sspm_b:              Offset 0x0000000028600000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID ff1342cf-b7be-44d5-5ea2-a435addd2702, Type EFI_BASIC_DATA
gz_b:                Offset 0x0000000028700000, Length 0x0000000001000000, Flags 0x0000000000000000, UUID a4da8f1b-fe07-433b-cb95-84a5f23e477b, Type EFI_BASIC_DATA
lk_b:                Offset 0x0000000029700000, Length 0x0000000000100000, Flags 0x0000000000000000, UUID c2635e15-61aa-454e-409c-ebe1bdf19b9b, Type EFI_BASIC_DATA
boot_b:              Offset 0x0000000029800000, Length 0x0000000002000000, Flags 0x0000000000000000, UUID 4d2d1290-36a3-4f5d-b4af-319f8ab6dcd8, Type EFI_BASIC_DATA
vendor_boot_b:       Offset 0x000000002b800000, Length 0x0000000004000000, Flags 0x0000000000000000, UUID fdce12f0-a7eb-40f7-5083-960972e6cb57, Type EFI_BASIC_DATA
init_boot_b:         Offset 0x000000002f800000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 0fbbafa2-4aa9-4490-8389-5329328505fd, Type EFI_BASIC_DATA
waveform:            Offset 0x0000000030000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID a76e4b2f-31cb-40ba-6a82-c0cb0b73c856, Type EFI_BASIC_DATA
dtbo_b:              Offset 0x0000000030800000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID f54ac030-7004-4d02-8194-bbf982036807, Type EFI_BASIC_DATA
tee_b:               Offset 0x0000000031000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID c4c310e2-4a7e-77d3-1848-61e2d8bb5e86, Type EFI_BASIC_DATA
super:               Offset 0x0000000031800000, Length 0x0000000300000000, Flags 0x0000000000000000, UUID 3734710f-0f13-1ab9-4c73-12a08ec50837, Type EFI_BASIC_DATA
vbmeta_b:            Offset 0x0000000331800000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 85a5b02f-3773-18b3-4910-718cde95107e, Type EFI_BASIC_DATA
vbmeta_system_b:     Offset 0x0000000332000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 6fce83a6-5273-4748-4511-c205ebb4b8ad, Type EFI_BASIC_DATA
vbmeta_vendor_b:     Offset 0x0000000332800000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID 3645e6a3-a7e3-19b2-4149-172c10190eef, Type EFI_BASIC_DATA
vcom:                Offset 0x0000000333000000, Length 0x0000000000800000, Flags 0x0000000000000000, UUID f60b92b4-0e2f-91b6-4afb-2d0b643bab4b, Type EFI_BASIC_DATA
userdata:            Offset 0x0000000333800000, Length 0x0000000b72cf8000, Flags 0x0000000000000000, UUID d05cedfe-20b7-68b3-f259-4fe25317f2fc, Type EFI_BASIC_DATA
otp:                 Offset 0x0000000ea64f8000, Length 0x0000000002b00000, Flags 0x0000000000000000, UUID 54060b67-fa74-5c82-1661-44821e54dced, Type EFI_BASIC_DATA
flashinfo:           Offset 0x0000000ea8ff8000, Length 0x0000000001000000, Flags 0x0000000000000000, UUID c0a128fb-59d1-0a9e-e8f0-ea3d36a9d658, Type EFI_BASIC_DATA

Total disk size:0x0000000eaa000000, sectors:0x0000000007550000
```

端末を放置するとmtkclientが応答しなくなるので、そのときはUSBケーブルを指し直せば復帰します。

### 4. パーティションダンプ

root化するために `boot_b` と `vbmeta_b` が必要です。
E-Inkのキャリブレーションデータなどもあるため、少なくとも `waveform` はバックアップしておきましょう。

`userdata` はどうせ消されるし、容量も大きいのでバックアップ不要。

適当なディレクトリを切ってmtkclientを実行:

```bash
❯ python ../../tmp/mtkclient/mtk.py --debugmode rl ./partitions --skip userdata
Preloader - Status: Waiting for PreLoader VCOM, please reconnect mobile/iot device to brom mode
Port - Device detected :)
Preloader - Detected regular mode !
Preloader - 	CPU:			MT6765/MT8768t(Helio P35/G35)
Preloader - 	HW version:		0x0
Preloader - 	WDT:			0x10007000
Preloader - 	Uart:			0x11002000
Preloader - 	Brom payload addr:	0x100a00
Preloader - 	DA payload addr:	0x201000
Preloader - 	CQ_DMA addr:		0x10212000
Preloader - 	Var1:			0x25
Preloader - Disabling Watchdog...
Preloader - HW code:			0x766
Preloader - Target config:		0x0
Preloader - 	SBC enabled:		False
Preloader - 	SLA enabled:		False
Preloader - 	DAA enabled:		False
Preloader - 	SWJTAG enabled:		False
Preloader - 	EPP_PARAM at 0x600 after EMMC_BOOT/SDMMC_BOOT:	False
Preloader - 	Root cert required:	False
Preloader - 	Mem read auth:		False
Preloader - 	Mem write auth:		False
Preloader - 	Cmd 0xC8 blocked:	False
Preloader - Get Target info
Preloader - 	HW subcode:		0x8a00
Preloader - 	HW Ver:			0xca00
Preloader - 	SW Ver:			0x0
Preloader - ME_ID:			27380433235E3444C04EED486FABB124
Preloader - SOC_ID:			1302823215097D245C80AFFD9D43646DCFFF1C0B8CBEFD5E0B6E3471E41DAB66
DaHandler - Device is unprotected.
DaHandler - Device is in Preloader-Mode.
DAXFlash - Uploading xflash stage 1 from MTK_DA_V5.bin
XFlashExt - Patching da1 ...
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "hash_check" in preloader
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "get_vfy_policy" in preloader
XFlashExt - Patching da2 ...
XFlashExt - Security check patched
XFlashExt - DA version anti-rollback patched
XFlashExt - SBC patched to be disabled
XFlashExt - Register read/write not allowed patched
DAXFlash - Successfully uploaded stage 1, jumping ..
Preloader - Jumping to 0x200000
Preloader - Jumping to 0x200000: ok.
DAXFlash - Successfully received DA sync
DAXFlash - Uploading stage 2...
DAXFlash - Upload data was accepted. Jumping to stage 2...
DAXFlash - Boot to succeeded.
DAXFlash - Successfully uploaded stage 2
DAXFlash - DA SLA is disabled
DAXFlash - EMMC FWVer:      0x0
DAXFlash - EMMC ID:         11S000
DAXFlash - EMMC CID:        2f011131315330303010f620df806ceb
DAXFlash - EMMC Boot1 Size: 0x400000
DAXFlash - EMMC Boot2 Size: 0x400000
DAXFlash - EMMC GP1 Size:   0x0
DAXFlash - EMMC GP2 Size:   0x0
DAXFlash - EMMC GP3 Size:   0x0
DAXFlash - EMMC GP4 Size:   0x0
DAXFlash - EMMC RPMB Size:  0x400000
DAXFlash - EMMC USER Size:  0xeaa000000
DAXFlash - Starting DA extensions ...
DAXFlash - Extensions were accepted. Jumping to extensions...
DAXFlash - Boot to succeeded.
DAXFlash - DA Extensions successfully added at 0x4fff0000
Main - Handling da commands ...
DaHandler - Dumping partition boot_para with sector count 2048 as /home/akku/bigme-b6/partbackup/partitions/boot_para.bin.
Progress: |██████████| 100.0% Read: (0x100000/0x100000), 21.49 MB/s
DaHandler - Dumped partition boot_para as /home/akku/bigme-b6/partbackup/partitions/boot_para.bin.
DaHandler - Dumping partition para with sector count 1024 as /home/akku/bigme-b6/partbackup/partitions/para.bin.
Progress: |██████████| 100.0% Read: (0x80000/0x80000), 19.75 MB/s
DaHandler - Dumped partition para as /home/akku/bigme-b6/partbackup/partitions/para.bin.
DaHandler - Dumping partition expdb with sector count 40960 as /home/akku/bigme-b6/partbackup/partitions/expdb.bin.
Progress: |██████████| 100.0% Read: (0x1400000/0x1400000), 21.01 MB/s
DaHandler - Dumped partition expdb as /home/akku/bigme-b6/partbackup/partitions/expdb.bin.
DaHandler - Dumping partition frp with sector count 2048 as /home/akku/bigme-b6/partbackup/partitions/frp.bin.
Progress: |██████████| 100.0% Read: (0x100000/0x100000), 21.77 MB/s
DaHandler - Dumped partition frp as /home/akku/bigme-b6/partbackup/partitions/frp.bin.
DaHandler - Dumping partition nvcfg with sector count 65536 as /home/akku/bigme-b6/partbackup/partitions/nvcfg.bin.
Progress: |██████████| 100.0% Read: (0x2000000/0x2000000), 21.87 MB/s   left
DaHandler - Dumped partition nvcfg as /home/akku/bigme-b6/partbackup/partitions/nvcfg.bin.
DaHandler - Dumping partition nvdata with sector count 131072 as /home/akku/bigme-b6/partbackup/partitions/nvdata.bin.
Progress: |██████████| 100.0% Read: (0x4000000/0x4000000), 20.69 MB/s  s left
DaHandler - Dumped partition nvdata as /home/akku/bigme-b6/partbackup/partitions/nvdata.bin.
DaHandler - Dumping partition md_udc with sector count 46288 as /home/akku/bigme-b6/partbackup/partitions/md_udc.bin.
Progress: |██████████| 100.0% Read: (0x169A000/0x169A000), 16.84 MB/s
DaHandler - Dumped partition md_udc as /home/akku/bigme-b6/partbackup/partitions/md_udc.bin.
DaHandler - Dumping partition metadata with sector count 65536 as /home/akku/bigme-b6/partbackup/partitions/metadata.bin.
Progress: |██████----| 61.5% Read: (0x13B0000/0x2000000), 20.83 MB/s  s left
```

合計 13GB あるので、30分くらい待ってたら終わると思います。

ついでにeMMCのboot領域もダンプしておきます:

```bash
❯ python ../../tmp/mtkclient/mtk.py r preloader ./emmc-boot1.bin --parttype boot1
Preloader - Status: Waiting for PreLoader VCOM, please reconnect mobile/iot device to brom mode
Port - Device detected :)
Preloader - Detected regular mode !
Preloader - 	CPU:			MT6765/MT8768t(Helio P35/G35)
Preloader - 	HW version:		0x0
Preloader - 	WDT:			0x10007000
Preloader - 	Uart:			0x11002000
Preloader - 	Brom payload addr:	0x100a00
Preloader - 	DA payload addr:	0x201000
Preloader - 	CQ_DMA addr:		0x10212000
Preloader - 	Var1:			0x25
Preloader - Disabling Watchdog...
Preloader - HW code:			0x766
Preloader - Target config:		0x0
Preloader - 	SBC enabled:		False
Preloader - 	SLA enabled:		False
Preloader - 	DAA enabled:		False
Preloader - 	SWJTAG enabled:		False
Preloader - 	EPP_PARAM at 0x600 after EMMC_BOOT/SDMMC_BOOT:	False
Preloader - 	Root cert required:	False
Preloader - 	Mem read auth:		False
Preloader - 	Mem write auth:		False
Preloader - 	Cmd 0xC8 blocked:	False
Preloader - Get Target info
Preloader - 	HW subcode:		0x8a00
Preloader - 	HW Ver:			0xca00
Preloader - 	SW Ver:			0x0
Preloader - ME_ID:			27380433235E3444C04EED486FABB124
Preloader - SOC_ID:			1302823215097D245C80AFFD9D43646DCFFF1C0B8CBEFD5E0B6E3471E41DAB66
DaHandler - Device is unprotected.
DaHandler - Device is in Preloader-Mode.
DAXFlash - Uploading xflash stage 1 from MTK_DA_V5.bin
XFlashExt - Patching da1 ...
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "hash_check" in preloader
Mtk - Patched "Patched loader msg" in preloader
Mtk - Patched "get_vfy_policy" in preloader
XFlashExt - Patching da2 ...
XFlashExt - Security check patched
XFlashExt - DA version anti-rollback patched
XFlashExt - SBC patched to be disabled
XFlashExt - Register read/write not allowed patched
DAXFlash - Successfully uploaded stage 1, jumping ..
Preloader - Jumping to 0x200000
Preloader - Jumping to 0x200000: ok.
DAXFlash - Successfully received DA sync
DAXFlash - Uploading stage 2...
DAXFlash - Upload data was accepted. Jumping to stage 2...
DAXFlash - Boot to succeeded.
DAXFlash - Successfully uploaded stage 2
DAXFlash - DA SLA is disabled
DAXFlash - EMMC FWVer:      0x0
DAXFlash - EMMC ID:         11S000
DAXFlash - EMMC CID:        2f011131315330303010f620df806ceb
DAXFlash - EMMC Boot1 Size: 0x400000
DAXFlash - EMMC Boot2 Size: 0x400000
DAXFlash - EMMC GP1 Size:   0x0
DAXFlash - EMMC GP2 Size:   0x0
DAXFlash - EMMC GP3 Size:   0x0
DAXFlash - EMMC GP4 Size:   0x0
DAXFlash - EMMC RPMB Size:  0x400000
DAXFlash - EMMC USER Size:  0xeaa000000
DAXFlash - Starting DA extensions ...
DAXFlash - Extensions were accepted. Jumping to extensions...
DAXFlash - Boot to succeeded.
DAXFlash - DA Extensions successfully added at 0x4fff0000
Main - Handling da commands ...
Progress: |██████████| 100.0% Read: (0x400000/0x400000), 20.9 MB/s
Dumped partition preloader as /home/akku/bigme-b6/partbackup/emmc-boot1.bin.
❯ python ../../tmp/mtkclient/mtk.py r preloader ./emmc-boot2.bin --parttype boot2
Main - Handling da commands ...
Progress: |██████████| 100.0% Read: (0x400000/0x400000), 17.52 MB/s
Dumped partition preloader as /home/akku/bigme-b6/partbackup/emmc-boot2.bin.
❯ ll
total 28M
-rw------- 1 akku akku 4.0M Dec  1 18:13 emmc-boot1.bin
-rw------- 1 akku akku 4.0M Dec  1 18:13 emmc-boot2.bin
-rw------- 1 akku akku  183 Dec  1 18:13 hwparam.json
drwx------ 1 akku akku 1.2K Dec  1 18:08 partitions
-rw------- 1 akku akku  20M Dec  1 18:08 rl.log
```

RPMBは未初期化なのでダンプできません:

```bash
❯ python ../../tmp/mtkclient/mtk.py da rpmb r ./rpmb.bin
Main - Handling da commands ...
XFlashExt
XFlashExt - [LIB]: Error on sector 0x0: Authentication key not yet programmed)
Progress: |██████████| 100.0% RPMB read: (0x400000/0x400000),0.00 MB/s
XFlashExt
XFlashExt - [LIB]: Couldn't read rpmb.
```

### 5. fastbootに入る

```bash
python mtk.py reset
sleep 100
adb reboot bootloader
fastboot devices
```

E-Inkのリフレッシュをしないので `Rebooting to bootloader...` が残留しますが、気にしたら負け。

ちなみに、 `adb reboot recovery` をしたら普通のrecoveryに入ります。
メニューは

- Reboot system now
- Reboot to bootloader
- Enter fastboot
- Apply update from ADB
- Apply update from SD card
- Apply update from OTG
- Wipe data/factory reset
- A/B OTA reset
- Mount /system
- View recovery logs
- Run graphics test
- Run locate test
- Power off

画面下にある5つのボタンは、 四角4つのボタン: 上、歯車ボタン: 下 として使えます。
`View recovery logs` では画面タッチ操作でもスクロールできます。

```bash
❯ fastboot devices -l
B6CLR0B2GASB006000078  fastboot usb:1-10.2
❯ fastboot flashing get_unlock_ability
(bootloader) unlock_ability = 16777216
OKAY [  0.026s]
Finished. Total time: 0.026s
❯ fastboot getvar all
(bootloader) max-download-size: 0x8000000
(bootloader) variant:
(bootloader) logical-block-size: 0x200
(bootloader) erase-block-size: 0x80000
(bootloader) hw-revision: ca00
(bootloader) battery-soc-ok: yes
(bootloader) battery-voltage: 4178mV
(bootloader) partition-size:sgpt: 8000
(bootloader) partition-type:sgpt: raw data
(bootloader) partition-size:flashinfo: 1000000
(bootloader) partition-type:flashinfo: raw data
(bootloader) partition-size:otp: 2b00000
(bootloader) partition-type:otp: raw data
(bootloader) partition-size:userdata: b72cf8000
(bootloader) partition-type:userdata: ext4
(bootloader) partition-size:vcom: 800000
(bootloader) partition-type:vcom: raw data
(bootloader) partition-size:vbmeta_vendor_b: 800000
(bootloader) partition-type:vbmeta_vendor_b: raw data
(bootloader) partition-size:vbmeta_system_b: 800000
(bootloader) partition-type:vbmeta_system_b: raw data
(bootloader) partition-size:vbmeta_b: 800000
(bootloader) partition-type:vbmeta_b: raw data
(bootloader) partition-size:super: 300000000
(bootloader) partition-type:super: raw data
(bootloader) partition-size:tee_b: 800000
(bootloader) partition-type:tee_b: raw data
(bootloader) partition-size:dtbo_b: 800000
(bootloader) partition-type:dtbo_b: raw data
(bootloader) partition-size:waveform: 800000
(bootloader) partition-type:waveform: raw data
(bootloader) partition-size:init_boot_b: 800000
(bootloader) partition-type:init_boot_b: raw data
(bootloader) partition-size:vendor_boot_b: 4000000
(bootloader) partition-type:vendor_boot_b: raw data
(bootloader) partition-size:boot_b: 2000000
(bootloader) partition-type:boot_b: raw data
(bootloader) partition-size:lk_b: 100000
(bootloader) partition-type:lk_b: raw data
(bootloader) partition-size:gz_b: 1000000
(bootloader) partition-type:gz_b: raw data
(bootloader) partition-size:sspm_b: 100000
(bootloader) partition-type:sspm_b: raw data
(bootloader) partition-size:scp_b: 100000
(bootloader) partition-type:scp_b: raw data
(bootloader) partition-size:spmfw_b: 100000
(bootloader) partition-type:spmfw_b: raw data
(bootloader) partition-size:md1img_b: 6400000
(bootloader) partition-type:md1img_b: raw data
(bootloader) partition-size:vbmeta_vendor_a: b00000
(bootloader) partition-type:vbmeta_vendor_a: raw data
(bootloader) partition-size:vbmeta_system_a: 800000
(bootloader) partition-type:vbmeta_system_a: raw data
(bootloader) partition-size:vbmeta_a: 800000
(bootloader) partition-type:vbmeta_a: raw data
(bootloader) partition-size:tee_a: 500000
(bootloader) partition-type:tee_a: raw data
(bootloader) partition-size:dtbo_a: 800000
(bootloader) partition-type:dtbo_a: raw data
(bootloader) partition-size:init_boot_a: 800000
(bootloader) partition-type:init_boot_a: raw data
(bootloader) partition-size:vendor_boot_a: 4000000
(bootloader) partition-type:vendor_boot_a: raw data
(bootloader) partition-size:boot_a: 2000000
(bootloader) partition-type:boot_a: raw data
(bootloader) partition-size:lk_a: 100000
(bootloader) partition-type:lk_a: raw data
(bootloader) partition-size:gz_a: 1000000
(bootloader) partition-type:gz_a: raw data
(bootloader) partition-size:sspm_a: 100000
(bootloader) partition-type:sspm_a: raw data
(bootloader) partition-size:scp_a: 100000
(bootloader) partition-type:scp_a: raw data
(bootloader) partition-size:spmfw_a: 100000
(bootloader) partition-type:spmfw_a: raw data
(bootloader) partition-size:md1img_a: 6400000
(bootloader) partition-type:md1img_a: raw data
(bootloader) partition-size:logo: b00000
(bootloader) partition-type:logo: raw data
(bootloader) partition-size:nvram: 4000000
(bootloader) partition-type:nvram: raw data
(bootloader) partition-size:proinfo: 300000
(bootloader) partition-type:proinfo: raw data
(bootloader) partition-size:sec1: 200000
(bootloader) partition-type:sec1: raw data
(bootloader) partition-size:seccfg: 800000
(bootloader) partition-type:seccfg: raw data
(bootloader) partition-size:protect2: ade000
(bootloader) partition-type:protect2: ext4
(bootloader) partition-size:protect1: 800000
(bootloader) partition-type:protect1: ext4
(bootloader) partition-size:metadata: 2000000
(bootloader) partition-type:metadata: raw data
(bootloader) partition-size:md_udc: 169a000
(bootloader) partition-type:md_udc: ext4
(bootloader) partition-size:nvdata: 4000000
(bootloader) partition-type:nvdata: ext4
(bootloader) partition-size:nvcfg: 2000000
(bootloader) partition-type:nvcfg: ext4
(bootloader) partition-size:frp: 100000
(bootloader) partition-type:frp: raw data
(bootloader) partition-size:expdb: 1400000
(bootloader) partition-type:expdb: raw data
(bootloader) partition-size:para: 80000
(bootloader) partition-type:para: raw data
(bootloader) partition-size:boot_para: 100000
(bootloader) partition-type:boot_para: raw data
(bootloader) partition-size:pgpt: 8000
(bootloader) partition-type:pgpt: raw data
(bootloader) partition-size:preloader_b: 40000
(bootloader) partition-type:preloader_b: raw data
(bootloader) partition-size:preloader_a: 40000
(bootloader) partition-type:preloader_a: raw data
(bootloader) partition-size:preloader: 40000
(bootloader) partition-type:preloader: raw data
(bootloader) serialno: B6CLR0B2GASB006000078
(bootloader) off-mode-charge: 1
(bootloader) warranty: yes
(bootloader) unlocked: no
(bootloader) secure: yes
(bootloader) kernel: lk
(bootloader) product: k65v1_64_bsp
(bootloader) is-userspace: no
(bootloader) slot-retry-count:b: 1
(bootloader) slot-retry-count:a: 0
(bootloader) slot-unbootable:b: no
(bootloader) slot-unbootable:a: no
(bootloader) slot-successful:b: yes
(bootloader) slot-successful:a: no
(bootloader) slot-count: 2
(bootloader) current-slot: b
(bootloader) has-slot:sgpt: no
(bootloader) has-slot:flashinfo: no
(bootloader) has-slot:otp: no
(bootloader) has-slot:userdata: no
(bootloader) has-slot:vcom: no
(bootloader) has-slot:super: no
(bootloader) has-slot:waveform: no
(bootloader) has-slot:vbmeta_vendor: yes
(bootloader) has-slot:vbmeta_system: yes
(bootloader) has-slot:vbmeta: yes
(bootloader) has-slot:tee: yes
(bootloader) has-slot:dtbo: yes
(bootloader) has-slot:init_boot: yes
(bootloader) has-slot:vendor_boot: yes
(bootloader) has-slot:boot: yes
(bootloader) has-slot:lk: yes
(bootloader) has-slot:gz: yes
(bootloader) has-slot:sspm: yes
(bootloader) has-slot:scp: yes
(bootloader) has-slot:spmfw: yes
(bootloader) has-slot:md1img: yes
(bootloader) has-slot:logo: no
(bootloader) has-slot:nvram: no
(bootloader) has-slot:proinfo: no
(bootloader) has-slot:sec1: no
(bootloader) has-slot:seccfg: no
(bootloader) has-slot:protect2: no
(bootloader) has-slot:protect1: no
(bootloader) has-slot:metadata: no
(bootloader) has-slot:md_udc: no
(bootloader) has-slot:nvdata: no
(bootloader) has-slot:nvcfg: no
(bootloader) has-slot:frp: no
(bootloader) has-slot:expdb: no
(bootloader) has-slot:para: no
(bootloader) has-slot:boot_para: no
(bootloader) has-slot:pgpt: no
(bootloader) has-slot:preloader: yes
(bootloader) version-baseband: N/A
(bootloader) version-bootloader: k65v1_64_bsp-6a8a9742fa7-20260509192048
(bootloader) version-preloader:
(bootloader) version: 0.5
all: Done!!
Finished. Total time: 0.007s
```

何も操作をしていなければ、多分 `secure: yes` `unlocked: no` です。
この後の操作の前提として `unlock_ability = 16777216` (16進数で 0x1000000) ならok。

MediaTekのLKはソースコードが大体落ちてるので、 `lk/app/mt_boot/sec_unlock.c` を調べてください。

6. unlock + vbmetaをいい感じに

```bash
❯ fastboot flashing unlock
(bootloader) Start unlock flow

OKAY [  3.144s]
Finished. Total time: 3.144s
❯ fastboot --disable-verity --disable-verification flash vbmeta_b vbmeta_b.bin
Rewriting vbmeta struct at offset: 0
Sending 'vbmeta_b' (8192 KB)                       OKAY [  0.197s]
Writing 'vbmeta_b'                                 OKAY [  0.139s]
Finished. Total time: 0.344s
❯ fastboot --disable-verity --disable-verification flash vbmeta_a vbmeta_a.bin
Rewriting vbmeta struct at offset: 0
Sending 'vbmeta_a' (8192 KB)                       OKAY [  0.197s]
Writing 'vbmeta_a'                                 OKAY [  0.135s]
Finished. Total time: 0.343s
❯ fastboot getvar all
[snip]
(bootloader) warranty: no
(bootloader) unlocked: yes
(bootloader) secure: no
[snip]
all: Done!!
Finished. Total time: 0.007s
```

例によって画面は変わりません。

### 7. 初回起動フロー

`fastboot reboot` をすると起動画面でロード中のバーが何回か100%になって、多分パーティションを消去中。
そのあとは初回起動画面になります。
適当にセットアップしてください。

2の方法で再度 USB debugging を有効化してください。
OEM unlocking は有効状態でグレーアウトしています。

### 8. Magiskを焼く

**公式リリースから**Magiskをダウンロードしてください。

https://github.com/topjohnwu/magisk

他のサイトは詐欺です。 F-Droid でもビルドされていますが、公式リリースの方が安定しているようです。
`fastboot getvar all` で `current-slot: b` だったことを確認してください。

```bash
adb install net/Magisk-v31.1.apk
adb push boot_b.bin /storage/emulated/0/Download
```

端末でMagiskを起動し、 `boot_b.bin` をパッチしてください。

次に出力されたファイル名を確認し、

```bash
adb pull /storage/emulated/0/Download/magisk_patched-31100_ayqcx.img
adb reboot bootloader
sleep 100
fastboot flash boot_b magisk_patched-31100_ayqcx.img
fastboot reboot
```

```bash
❯ adb shell su
Permission denied
```

完璧です。

### 9. Magiskを設定

- Shellにrootアクセスを許可してください
- Zygiskを有効化しましょう
- 再起動する

これで完了。

XDA民が HiBreak に LineageOS 18.1 を移植したっぽいので試してみるのもいいと思います。

気が向いたらE-InkのリバースエンジニアリングとメインラインLinuxの移植をするので続報をお待ちください。

## 参考

- [daaaaan/bigme-b6-mt6765: Bigme B6 Root & Setup Guide - GitHub](https://github.com/daaaaan/bigme-b6-mt6765)
- [Bigme B6 - Root and Debloat - Instructables](https://www.instructables.com/Bigme-B6-Root-and-Debloat/)
- [[Bigme Hibreak] Root (Mediatek 6765) - XDA Forums](https://xdaforums.com/t/bigme-hibreak-root-mediatek-6765.4697830/)
- [楽天市場](https://item.rakuten.co.jp/bigmestore/b6c/)

## おまけ

```
Smartphone:/ $ uname -a
Linux localhost 4.19.191 #9 SMP PREEMPT Wed May 13 21:48:28 CST 2026 aarch64 Toybox
```

USBのIDとか知りたいと思うので、ホストPCの dmesg を貼っておきます。
どれがどのモードかは覚えていないので察してください。

```
[ 1143.751429] usb 1-10.2: new high-speed USB device number 9 using xhci_hcd
[ 1143.824434] usb 1-10.2: device descriptor read/64, error -32
[ 1143.999672] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2008, bcdDevice= 2.23
[ 1144.001246] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 1144.001255] usb 1-10.2: Product: HiBreak
[ 1144.001260] usb 1-10.2: Manufacturer: Bigme
[ 1144.001264] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 1272.010544] usb 1-10.2: USB disconnect, device number 9
[ 1272.575440] usb 1-10.2: new high-speed USB device number 10 using xhci_hcd
[ 1272.659525] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 1272.659812] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 1272.659814] usb 1-10.2: Product: HiBreak
[ 1272.659815] usb 1-10.2: Manufacturer: Bigme
[ 1272.659816] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2564.812107] usb 1-10.2: USB disconnect, device number 10
[ 2566.693519] usb 1-10.2: new high-speed USB device number 11 using xhci_hcd
[ 2566.767583] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 2566.768120] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 2566.768127] usb 1-10.2: Product: MT65xx Preloader
[ 2566.768132] usb 1-10.2: Manufacturer: MediaTek
[ 2566.845251] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 2566.845257] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 2566.871473] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 2566.871497] usbcore: registered new interface driver cdc_acm
[ 2566.871499] cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
[ 2569.676051] usb 1-10.2: USB disconnect, device number 11
[ 2595.928520] usb 1-10.2: new high-speed USB device number 12 using xhci_hcd
[ 2595.991528] usb 1-10.2: device descriptor read/64, error -32
[ 2596.168581] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 2596.168857] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2596.168859] usb 1-10.2: Product: HiBreak
[ 2596.168860] usb 1-10.2: Manufacturer: Bigme
[ 2596.168862] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2642.636119] usb 1-10.2: USB disconnect, device number 12
[ 2643.910523] usb 1-10.2: new high-speed USB device number 13 using xhci_hcd
[ 2643.994623] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201d, bcdDevice= 2.23
[ 2643.994907] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2643.994908] usb 1-10.2: Product: HiBreak
[ 2643.994910] usb 1-10.2: Manufacturer: Bigme
[ 2643.994911] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2689.228210] usb 1-10.2: USB disconnect, device number 13
[ 2691.222525] usb 1-10.2: new high-speed USB device number 14 using xhci_hcd
[ 2691.295612] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 2691.296087] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 2691.296089] usb 1-10.2: Product: MT65xx Preloader
[ 2691.296090] usb 1-10.2: Manufacturer: MediaTek
[ 2691.318708] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 2691.318746] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 2691.399011] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 2694.092530] usb 1-10.2: USB disconnect, device number 14
[ 2720.678526] usb 1-10.2: new high-speed USB device number 15 using xhci_hcd
[ 2720.741540] usb 1-10.2: device descriptor read/64, error -32
[ 2720.918593] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 2720.918882] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2720.918884] usb 1-10.2: Product: HiBreak
[ 2720.918885] usb 1-10.2: Manufacturer: Bigme
[ 2720.918886] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2768.332262] usb 1-10.2: USB disconnect, device number 15
[ 2769.471529] usb 1-10.2: new high-speed USB device number 16 using xhci_hcd
[ 2769.544622] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 2769.545027] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2769.545037] usb 1-10.2: Product: HiBreak
[ 2769.545041] usb 1-10.2: Manufacturer: Bigme
[ 2769.545045] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2781.900323] usb 1-10.2: USB disconnect, device number 16
[ 2783.790532] usb 1-10.2: new high-speed USB device number 17 using xhci_hcd
[ 2783.875616] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 2783.876189] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 2783.876198] usb 1-10.2: Product: MT65xx Preloader
[ 2783.876203] usb 1-10.2: Manufacturer: MediaTek
[ 2783.899192] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 2783.899201] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 2783.979564] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 2786.764292] usb 1-10.2: USB disconnect, device number 17
[ 2812.703535] usb 1-10.2: new high-speed USB device number 18 using xhci_hcd
[ 2812.777572] usb 1-10.2: device descriptor read/64, error -32
[ 2812.960639] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 2812.960965] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2812.960967] usb 1-10.2: Product: HiBreak
[ 2812.960969] usb 1-10.2: Manufacturer: Bigme
[ 2812.960970] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2857.676368] usb 1-10.2: USB disconnect, device number 18
[ 2858.979546] usb 1-10.2: new high-speed USB device number 19 using xhci_hcd
[ 2859.055623] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201d, bcdDevice= 2.23
[ 2859.055916] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 2859.055918] usb 1-10.2: Product: HiBreak
[ 2859.055919] usb 1-10.2: Manufacturer: Bigme
[ 2859.055920] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 2904.012463] usb 1-10.2: USB disconnect, device number 19
[ 2905.991156] usb 1-10.2: new high-speed USB device number 20 using xhci_hcd
[ 2906.065605] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 2906.066124] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 2906.066125] usb 1-10.2: Product: MT65xx Preloader
[ 2906.066127] usb 1-10.2: Manufacturer: MediaTek
[ 2906.088820] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 2906.088826] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 2906.168974] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 2908.876458] usb 1-10.2: USB disconnect, device number 20
[ 3287.871568] usb 1-10.2: new high-speed USB device number 21 using xhci_hcd
[ 3287.945575] usb 1-10.2: device descriptor read/64, error -32
[ 3288.128676] usb 1-10.2: New USB device found, idVendor=18d1, idProduct=4ee0, bcdDevice= 4.19
[ 3288.129009] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3288.129011] usb 1-10.2: Product: HiBreak
[ 3288.129012] usb 1-10.2: Manufacturer: Bigme
[ 3288.129013] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 3326.412933] usb 1-10.2: USB disconnect, device number 21
[ 3333.679564] usb 1-10.2: new high-speed USB device number 22 using xhci_hcd
[ 3333.763652] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 3333.764282] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 3333.764284] usb 1-10.2: Product: MT65xx Preloader
[ 3333.764286] usb 1-10.2: Manufacturer: MediaTek
[ 3333.786959] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 3333.786969] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 3333.867131] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 3336.652962] usb 1-10.2: USB disconnect, device number 22
[ 3339.431567] usb 1-10.2: new high-speed USB device number 23 using xhci_hcd
[ 3339.504659] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 1.00
[ 3339.505067] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3339.505074] usb 1-10.2: Product: Android
[ 3339.505078] usb 1-10.2: Manufacturer: MediaTek
[ 3339.505083] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 3441.613070] usb 1-10.2: USB disconnect, device number 23
[ 3443.389575] usb 1-10.2: new high-speed USB device number 24 using xhci_hcd
[ 3443.463870] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 3443.464398] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 3443.464406] usb 1-10.2: Product: MT65xx Preloader
[ 3443.464411] usb 1-10.2: Manufacturer: MediaTek
[ 3443.487428] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 3443.487436] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 3443.567601] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 3446.221097] usb 1-10.2: USB disconnect, device number 24
[ 3472.031575] usb 1-10.2: new high-speed USB device number 25 using xhci_hcd
[ 3472.104584] usb 1-10.2: device descriptor read/64, error -32
[ 3472.289651] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 3472.290093] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3472.290098] usb 1-10.2: Product: HiBreak
[ 3472.290101] usb 1-10.2: Manufacturer: Bigme
[ 3472.290103] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 3508.429136] usb 1-10.2: USB disconnect, device number 25
[ 3510.472579] usb 1-10.2: new high-speed USB device number 26 using xhci_hcd
[ 3510.545664] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 3510.546173] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 3510.546180] usb 1-10.2: Product: MT65xx Preloader
[ 3510.546185] usb 1-10.2: Manufacturer: MediaTek
[ 3510.569124] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 3510.569131] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 3510.649282] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 3513.293180] usb 1-10.2: USB disconnect, device number 26
[ 3516.205581] usb 1-10.2: new high-speed USB device number 27 using xhci_hcd
[ 3516.279617] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 1.00
[ 3516.279941] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3516.279943] usb 1-10.2: Product: Android
[ 3516.279944] usb 1-10.2: Manufacturer: MediaTek
[ 3516.279945] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 3715.789342] usb 1-10.2: USB disconnect, device number 27
[ 3718.534601] usb 1-10.2: new high-speed USB device number 28 using xhci_hcd
[ 3718.608782] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 3718.609309] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 3718.609312] usb 1-10.2: Product: MT65xx Preloader
[ 3718.609314] usb 1-10.2: Manufacturer: MediaTek
[ 3718.633980] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 3718.633986] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 3718.714140] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 3721.421388] usb 1-10.2: USB disconnect, device number 28
[ 3750.140685] usb 1-10.2: new high-speed USB device number 29 using xhci_hcd
[ 3750.213664] usb 1-10.2: device descriptor read/64, error -32
[ 3750.401788] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 3750.402156] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3750.402164] usb 1-10.2: Product: HiBreak
[ 3750.402169] usb 1-10.2: Manufacturer: Bigme
[ 3750.402173] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 3789.773556] usb 1-10.2: USB disconnect, device number 29
[ 3792.238665] usb 1-10.2: new high-speed USB device number 30 using xhci_hcd
[ 3792.311742] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 3792.312109] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 3792.312112] usb 1-10.2: Product: HiBreak
[ 3792.312113] usb 1-10.2: Manufacturer: Bigme
[ 3792.312114] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4073.677863] usb 1-10.2: USB disconnect, device number 30
[ 4075.736619] usb 1-10.2: new high-speed USB device number 31 using xhci_hcd
[ 4075.810674] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4075.811198] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4075.811200] usb 1-10.2: Product: MT65xx Preloader
[ 4075.811202] usb 1-10.2: Manufacturer: MediaTek
[ 4075.833821] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4075.833826] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4075.913949] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4078.541820] usb 1-10.2: USB disconnect, device number 31
[ 4105.728638] usb 1-10.2: new high-speed USB device number 32 using xhci_hcd
[ 4105.801658] usb 1-10.2: device descriptor read/64, error -32
[ 4105.983724] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 4105.983971] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4105.983974] usb 1-10.2: Product: HiBreak
[ 4105.983975] usb 1-10.2: Manufacturer: Bigme
[ 4105.983976] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4142.029917] usb 1-10.2: USB disconnect, device number 32
[ 4143.103619] usb 1-10.2: new high-speed USB device number 33 using xhci_hcd
[ 4143.179709] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201d, bcdDevice= 2.23
[ 4143.180159] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4143.180162] usb 1-10.2: Product: HiBreak
[ 4143.180163] usb 1-10.2: Manufacturer: Bigme
[ 4143.180164] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4247.502031] usb 1-10.2: USB disconnect, device number 33
[ 4249.751627] usb 1-10.2: new high-speed USB device number 34 using xhci_hcd
[ 4249.824722] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4249.825272] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4249.825280] usb 1-10.2: Product: MT65xx Preloader
[ 4249.825284] usb 1-10.2: Manufacturer: MediaTek
[ 4249.849674] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4249.849691] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4249.929858] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4252.622012] usb 1-10.2: USB disconnect, device number 34
[ 4275.321632] usb 1-10.2: new high-speed USB device number 35 using xhci_hcd
[ 4275.384670] usb 1-10.2: device descriptor read/64, error -32
[ 4275.559746] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 4275.560069] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4275.560071] usb 1-10.2: Product: HiBreak
[ 4275.560072] usb 1-10.2: Manufacturer: Bigme
[ 4275.560073] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4314.830115] usb 1-10.2: USB disconnect, device number 35
[ 4315.812629] usb 1-10.2: new high-speed USB device number 36 using xhci_hcd
[ 4315.888695] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201d, bcdDevice= 2.23
[ 4315.889020] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4315.889022] usb 1-10.2: Product: HiBreak
[ 4315.889023] usb 1-10.2: Manufacturer: Bigme
[ 4315.889024] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4327.374100] usb 1-10.2: USB disconnect, device number 36
[ 4329.478649] usb 1-10.2: new high-speed USB device number 37 using xhci_hcd
[ 4329.552693] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4329.553203] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4329.553204] usb 1-10.2: Product: MT65xx Preloader
[ 4329.553206] usb 1-10.2: Manufacturer: MediaTek
[ 4329.577185] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4329.577214] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4329.657302] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4332.238129] usb 1-10.2: USB disconnect, device number 37
[ 4355.806631] usb 1-10.2: new high-speed USB device number 38 using xhci_hcd
[ 4355.879635] usb 1-10.2: device descriptor read/64, error -32
[ 4356.054752] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201c, bcdDevice= 2.23
[ 4356.055121] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4356.055128] usb 1-10.2: Product: HiBreak
[ 4356.055132] usb 1-10.2: Manufacturer: Bigme
[ 4356.055136] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4394.446289] usb 1-10.2: USB disconnect, device number 38
[ 4395.270636] usb 1-10.2: new high-speed USB device number 39 using xhci_hcd
[ 4395.344742] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=201d, bcdDevice= 2.23
[ 4395.345147] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4395.345157] usb 1-10.2: Product: HiBreak
[ 4395.345162] usb 1-10.2: Manufacturer: Bigme
[ 4395.345166] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4442.574263] usb 1-10.2: USB disconnect, device number 39
[ 4456.991638] usb 1-10.2: new high-speed USB device number 40 using xhci_hcd
[ 4457.075702] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4457.076233] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4457.076236] usb 1-10.2: Product: MT65xx Preloader
[ 4457.076237] usb 1-10.2: Manufacturer: MediaTek
[ 4457.098943] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4457.098950] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4457.179243] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4459.982250] usb 1-10.2: USB disconnect, device number 40
[ 4489.813642] usb 1-10.2: new high-speed USB device number 41 using xhci_hcd
[ 4489.886672] usb 1-10.2: device descriptor read/64, error -32
[ 4490.062743] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=20ff, bcdDevice= 2.23
[ 4490.063838] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4490.063841] usb 1-10.2: Product: HiBreak
[ 4490.063842] usb 1-10.2: Manufacturer: Bigme
[ 4490.063844] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4490.065817] hid-generic 0003:0E8D:20FF.0005: hidraw4: USB HID v1.01 Device [Bigme HiBreak] on usb-0000:00:14.0-10.2/input0
[ 4496.078260] usb 1-10.2: USB disconnect, device number 41
[ 4499.726638] usb 1-10.2: new high-speed USB device number 42 using xhci_hcd
[ 4499.800698] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4499.801136] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4499.801138] usb 1-10.2: Product: MT65xx Preloader
[ 4499.801140] usb 1-10.2: Manufacturer: MediaTek
[ 4499.823843] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4499.823855] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4499.904151] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4502.478300] usb 1-10.2: USB disconnect, device number 42
[ 4520.895640] usb 1-10.2: new high-speed USB device number 43 using xhci_hcd
[ 4520.970716] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4520.971283] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4520.971285] usb 1-10.2: Product: MT65xx Preloader
[ 4520.971286] usb 1-10.2: Manufacturer: MediaTek
[ 4520.994143] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4520.994148] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4521.074268] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 4523.726353] usb 1-10.2: USB disconnect, device number 43
[ 4543.136643] usb 1-10.2: new high-speed USB device number 44 using xhci_hcd
[ 4543.199647] usb 1-10.2: device descriptor read/64, error -32
[ 4543.374755] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=20ff, bcdDevice= 2.23
[ 4543.375117] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[ 4543.375124] usb 1-10.2: Product: HiBreak
[ 4543.375129] usb 1-10.2: Manufacturer: Bigme
[ 4543.375133] usb 1-10.2: SerialNumber: B6CLR0B2GASB006000078
[ 4543.378029] hid-generic 0003:0E8D:20FF.0006: hidraw4: USB HID v1.01 Device [Bigme HiBreak] on usb-0000:00:14.0-10.2/input0
[ 4661.454505] usb 1-10.2: USB disconnect, device number 44
[ 4670.214665] usb 1-10.2: new high-speed USB device number 45 using xhci_hcd
[ 4670.299771] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 4670.300285] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 4670.300290] usb 1-10.2: Product: MT65xx Preloader
[ 4670.300293] usb 1-10.2: Manufacturer: MediaTek
[ 4670.324395] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 4670.324403] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 4670.404533] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 5123.279226] usb 1-10.2: USB disconnect, device number 45
[ 5127.565705] usb 1-10.2: new high-speed USB device number 46 using xhci_hcd
[ 5127.649859] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 5127.650518] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 5127.650521] usb 1-10.2: Product: MT65xx Preloader
[ 5127.650522] usb 1-10.2: Manufacturer: MediaTek
[ 5127.674785] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 5127.674790] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 5127.754979] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 5505.743674] usb 1-10.2: USB disconnect, device number 46
[ 5511.462708] usb 1-10.2: new high-speed USB device number 47 using xhci_hcd
[ 5511.536769] usb 1-10.2: New USB device found, idVendor=0e8d, idProduct=2000, bcdDevice= 1.00
[ 5511.537241] usb 1-10.2: New USB device strings: Mfr=1, Product=2, SerialNumber=0
[ 5511.537243] usb 1-10.2: Product: MT65xx Preloader
[ 5511.537244] usb 1-10.2: Manufacturer: MediaTek
[ 5511.559950] cdc_acm 1-10.2:1.1: Zero length descriptor references
[ 5511.559961] cdc_acm 1-10.2:1.1: probe with driver cdc_acm failed with error -22
[ 5511.640112] cdc_acm 1-10.2:1.0: ttyACM0: USB ACM device
[ 6238.935481] perf: interrupt took too long (2514 > 2500), lowering kernel.perf_event_max_sample_rate to 79000
```
