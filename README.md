# Prebuilt Kernel — Xiaomi Redmi Pad SE (`xun`)

Kernel prebuilt **GKI `5.15.178`** untuk **Xiaomi Redmi Pad SE (`xun`, SM6225 / Snapdragon 680)** yang diekstrak dari firmware resmi **HyperOS 2 `OS2.0.209.0.VMUMIXM`**, disiapkan untuk **LineageOS 24.0 (Android 17 / `cp2a`)**.

> Branch `lineage-24.0` digunakan bersama seluruh tree `utrcepu/*`. Halaman rilis: [utrcepu.github.io](https://utrcepu.github.io/)

## Isi Repositori

| Komponen | Keterangan |
| :--- | :--- |
| `kernel` | Image kernel prebuilt GKI `5.15.178` (`~45 MB`) |
| `dtbo.img` | Device Tree Overlay image (`8 MB`) |
| `dtbs/` | Compiled device tree blobs (`SM6225 / khaje`) |
| `kernel-headers/` | UAPI kernel headers untuk build HAL (`Android.bp` bersih tanpa duplikasi `qti_display_kernel_headers` / `sched_param`) |
| `modules/` | `473` file modul `.ko` (terbagi ke `vendor/` dan `ramdisk/`) |
| `extract-files.sh` | Skrip ekstraksi dari dump firmware stock |

## Dukungan Touchscreen Multi-Panel (Unified Build)

Kernel membundel kedua driver sentuh sebagai modul `.ko` di `modules/vendor/` dan `modules/ramdisk/` sehingga satu build ROM mendukung seluruh varian panel LCD `xun`:

- `nt36532_spi.ko` (panel **Tianma**)
- `focaltech_ts_spi.ko` (panel **Huaxing** & **BOE** `FT8203`)
- `xiaomi_touch_game.ko` (fitur sentuh Xiaomi)

Kedua driver membaca parameter `tpsensor` dari `/proc/cmdline` untuk saling eksklusi saat `probe()`, sehingga tidak terjadi konflik bus SPI. Firmware `.bin` pasangan modul ini dibundel di [android_vendor_xiaomi_xun](https://github.com/utrcepu/android_vendor_xiaomi_xun).

## Repositori Terkait

- Manifest lokal (1× `repo sync`): [utrcepu/local_manifests](https://github.com/utrcepu/local_manifests)
- Device tree: [utrcepu/android_device_xiaomi_xun](https://github.com/utrcepu/android_device_xiaomi_xun)
- Vendor blobs: [utrcepu/android_vendor_xiaomi_xun](https://github.com/utrcepu/android_vendor_xiaomi_xun)
- SEPolicy Xiaomi: [utrcepu/android_device_xiaomi_sepolicy](https://github.com/utrcepu/android_device_xiaomi_sepolicy)

## Kredit

Diekstrak dari firmware resmi Xiaomi (`OS2.0.209.0.VMUMIXM`) dan disusun berbasis struktur [Xiaomi-Redmi-Pad-SE-Resources](https://github.com/Xiaomi-Redmi-Pad-SE-Resources).
