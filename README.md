# LUMEN

Android, Linux ve Mac için fotoğraf düzenleme uygulaması. Fotoğraflar cihazda işlenir. İnternet yalnızca yeni sürümü denetlemek ve indirmek için kullanılır. İstersen cihazlarını birbirine bağlayabilirsin; o zaman telefonun kamera fotoğrafları, düzenleme ayarların ve ön ayarların yerel ağ üzerinden, şifreli olarak yalnızca kendi cihazların arasında eşitlenir.

## Android

**[LUMEN.apk indir](https://github.com/FECstudios/lumen-app/releases/latest/download/LUMEN.apk)** (Android 10 ve üzeri)

## Linux

```bash
curl -fsSL https://github.com/FECstudios/lumen-app/releases/download/kurulum/install.sh | sh
```

x64 ve arm64. Kaldırmak için: `curl -fsSL https://github.com/FECstudios/lumen-app/releases/download/kurulum/install.sh | sh -s -- --kaldir`

İlk kurulumdan sonra uygulama kendini günceller. Bilgisayar güncellemeleri imzalıdır.

## Açık kaynak bileşenler

[Electron](https://github.com/electron/electron) (MIT, Chromium lisansları paketin içinde), [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (BSD-3-Clause), [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT), [libheif ve libde265](https://github.com/strukturag/libheif) (LGPL-3.0, [libheif-js](https://github.com/catdad-experiments/libheif-js) derlemesi), MozJPEG ve libwebp ([jSquash](https://github.com/jamsinclair/jSquash), Apache-2.0), React (MIT), Geist (OFL).
