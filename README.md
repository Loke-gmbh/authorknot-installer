# AuthorKnot gated installer preview

[Download Install_AuthorKnot.exe](https://github.com/Loke-gmbh/authorknot-installer/releases/download/v0.2.0-preview.8/Install_AuthorKnot.exe) · [Request a one-time key through the Loke portfolio](https://portfolio-juanlemus.vercel.app/loke/?lang=en)

This public repository contains the bootstrap installer, its checksum, this README, and the MIT license. It contains no app source archive, model weights, key-generation secret, or development history.

## Install, repair, or uninstall

1. Use the portfolio's WhatsApp button to request a key. The maintainer manually decides whether to gift one or discuss a voluntary contribution; AuthorKnot does not process payments.
2. Enter the key in the installer. Unused keys expire after 24 hours. First activation consumes the key and binds it to this Windows account/device.
3. The installer downloads the private app source and model archives through the key service, verifies pinned SHA-256 hashes, and installs them locally. It always provisions its bundled Python 3.14.11 runtime and pinned dependencies; a system Python installation is not required.
4. Open AuthorKnot. Analysis runs on this PC. Documents are not sent to the maintainer or to Hugging Face.

Run the installer again and choose **Repair** to restore the app, Python packages, or missing model files. An incomplete same-device installation can reuse its saved activation, and a complete installation repairs locally without another key. Choose **Uninstall** to stop the AuthorKnot app and its associated key-gate tunnel, then remove the entire `%LOCALAPPDATA%\\AuthorKnot` folder—including Python, models, caches, logs, and activation files—plus the shortcuts. Documents outside the install folder and the maintainer's separate key-generation tools are kept. A later reinstall requires a fresh key.

## Security and preview status

The bootstrap can be reverse engineered, but it contains no app source, model weights, or server secrets. The key gate controls first-time downloads; once a recipient has installed the files, they can inspect or copy them. This is access control, not unbreakable DRM.

The preview's dependency hash lock and installer build have been checked. A clean install and PDF analysis still need manual acceptance testing. Worldwide model and training-data rights remain under review; the MIT license does not grant rights to the separately stored weights or third-party models.

The MIT license in this repository applies to the bootstrap materials only. Model weights and third-party models have their own terms. Do not post keys or sensitive information in public GitHub Issues.

