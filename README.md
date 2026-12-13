# AuthorKnot gated installer preview

[Download Install_AuthorKnot.exe](https://github.com/Loke-Gmbh/authorknot-installer/releases/latest/download/Install_AuthorKnot.exe) · [Request a one-time key through the Loke portfolio](https://portfolio-juanlemus.vercel.app/loke/?lang=en)

This public repository contains only the Windows bootstrap installer, its checksum, this README, and the MIT license. It contains no app-source archive, model weights, key-generation secret, or development history.

## Install

1. Download the installer above and verify it against SHA256SUMS.txt.
2. Request a key through the portfolio's WhatsApp button. The maintainer manually decides whether to gift a key or discuss a voluntary contribution; this project does not process payments.
3. Enter the key in the installer. Unused keys expire after 24 hours. First activation consumes the key and binds access to that Windows account/device.
4. The installer downloads the private app source and model archives through the key service, verifies pinned hashes, installs them locally, and prepares Python.
5. Open AuthorKnot. Analysis runs locally on your PC; documents are not sent to the key service or Hugging Face.

The key gate protects the official pre-activation download path. The bootstrap can be reverse engineered, but contains no app source, model weights, or server secrets. After activation and download, recipients can inspect or copy the installed files. This is access control, not unbreakable DRM.

## Preview status

The candidate has passed local compilation and resource inspection. Cloudflare reports healthy, and unauthenticated source/model archive requests return HTTP 403. A clean first install and PDF result still need acceptance testing. Worldwide model and training-data rights remain under review; this preview does not claim legal clearance or authorize donation-backed general distribution.

No access keys are included or issued by this repository. Keep any key you receive private.
