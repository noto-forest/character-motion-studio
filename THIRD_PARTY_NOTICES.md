# Third-Party Notices

2026-12-05 / v0.2.8

## mp4-muxer 5.2.2

- Author: Vanilagy
- License: MIT
- Copyright (c) 2023 Vanilagy
- Source: https://github.com/Vanilagy/mp4-muxer
- Upstream license: https://github.com/Vanilagy/mp4-muxer/blob/main/LICENSE
- Versioned license: https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/LICENSE
- Runtime import: https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/build/mp4-muxer.mjs

The library is loaded from a CDN, not bundled in this repository. Its
original MIT license remains applicable and is not restricted by the
Noto-Forest Source Available License.

MIT License

Copyright (c) 2023 Vanilagy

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

## Browser APIs and future models

Canvas, WebGL, WebCodecs and MediaRecorder are browser APIs, not bundled
third-party libraries. AI background removal dependencies are listed below. Before adoption, review exact versions, license
compatibility, attribution and redistribution obligations. Add notices here
and preserve upstream license files where required. Codec patent and other
third-party rights are not granted by this notice.

## AI background removal (v0.3.0)

- Transformers.js 3.8.1 — Apache-2.0; https://github.com/huggingface/transformers.js ; https://cdn.jsdelivr.net/npm/@huggingface/transformers@3.8.1/LICENSE . Runtime loaded via jsDelivr, not vendored.
- ONNX Runtime Web — MIT; https://github.com/microsoft/onnxruntime/blob/main/LICENSE ; transitive runtime dependency of Transformers.js, not vendored. Upstream dependency notices apply.
- studioludens/birefnet-lite-512, revision 18d56c5 — MIT as stated in the model card; https://huggingface.co/studioludens/birefnet-lite-512 ; based on ZhengPeng7/BiRefNet_lite, https://huggingface.co/ZhengPeng7/BiRefNet_lite . Model weights downloaded directly from Hugging Face, not redistributed here. Attribution: Studio Ludens (ONNX export), BiRefNet authors (Zheng et al., 2024). Upstream license terms apply independently.
