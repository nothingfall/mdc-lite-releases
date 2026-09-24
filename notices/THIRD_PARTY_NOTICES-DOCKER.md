# Third-party notices for the internal v4 Docker candidate

This inventory describes bundled components; it does not assign a new license to the mdc-lite project. Project-wide provenance and authorization for external closed-source redistribution have not been fully established. This build is for the owner's internal validation and use; no public redistribution clearance is claimed.

## Python runtime dependencies

Versions are pinned in `requirements-release.txt`. License labels below were read from the installed distribution metadata. Complete license and notice files must remain in the installed distributions, including OpenCV/FFmpeg bundled notices; the table is not a replacement for their terms.

| Distribution | Version | Metadata license |
| --- | --- | --- |
| annotated-doc | 0.0.5 | MIT |
| annotated-types | 0.8.0 | MIT |
| anyio | 4.14.2 | MIT |
| APScheduler | 3.11.3 | MIT License |
| certifi | 2026.7.22 | Mozilla Public License 2.0 (MPL 2.0) |
| cffi | 2.1.1 | MIT-0 |
| charset-normalizer | 3.5.1 | MIT |
| click | 8.4.2 | BSD-3-Clause |
| curl_cffi | 0.16.1 | MIT |
| fastapi | 0.141.1 | MIT |
| h11 | 0.16.0 | MIT License |
| idna | 3.18 | BSD-3-Clause |
| Jinja2 | 3.1.6 | BSD License |
| MarkupSafe | 3.0.3 | BSD-3-Clause |
| numpy | 2.4.6 | BSD-3-Clause AND 0BSD AND MIT AND Zlib AND CC0-1.0 |
| opencv-python-headless | 5.0.0.93 | Apache Software License |
| pillow | 12.3.0 | MIT-CMU |
| pycparser | 3.0 | BSD-3-Clause |
| pydantic | 2.13.4 | MIT |
| pydantic_core | 2.46.4 | MIT |
| PyYAML | 6.0.3 | MIT License |
| requests | 2.34.2 | Apache Software License |
| starlette | 1.6.0 | BSD-3-Clause |
| typing-inspection | 0.4.4 | MIT |
| typing_extensions | 4.16.0 | PSF-2.0 |
| tzlocal | 5.4.4 | MIT |
| urllib3 | 2.7.0 | MIT |
| uvicorn | 0.52.3 | BSD-3-Clause |

The Python base image and Debian packages retain their `/usr/share/doc/*/copyright` files. The release inventory must record installed package versions. FFmpeg is invoked as a separate executable. Preserve FFmpeg and OpenCV notices and evaluate the obligations of the actual binaries before external distribution.

## YuNet model

Bundled file: `models/face_detection_yunet_2023mar.onnx` (232589 bytes).

SHA-256: `8f2383e4dd3cfbb4553ea8718107fc0423210dc964f9f4280604804ed2552fa4`.

Model origin: https://github.com/opencv/opencv_zoo/tree/47534e27c9851bb1128ccc0102f1145e27f23f98/models/face_detection_yunet

The upstream MIT license is preserved in `models/LICENSE-YUNET.txt`. The local model was compared byte-for-byte by SHA-256 with the upstream model; builds must fail on a mismatch.

## Browser bundles

The runtime browser bundles include Vue 3.5.42 and vue-router 4.5.1. Their installed-package license texts follow. Build-only TypeScript/Vite tools are not copied into the runtime image.

### vue

The MIT License (MIT)

Copyright (c) 2018-present, Yuxi (Evan) You

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

### vue-router

The MIT License (MIT)

Copyright (c) 2019-present Eduardo San Martin Morote

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Application resources and external services

`resources/actress_identity_overrides.json` is a small reviewed project rule set used by the accepted identity behavior. It is included for internal functionality, with its original provenance marker retained. Additional external-distribution provenance review remains pending.

Empty seed placeholders, scraped people databases, snapshots, avatars, production state, media, and credentials are excluded. Gfriends, Minnano and other remote metadata sources are runtime services; their data are not licensed or bundled by this notice. The independently maintained person catalog remains an optional external mount.
