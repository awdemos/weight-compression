# weight-compression

<!-- product-intro-video -->
<a href="https://github.com/awdemos/weight-compression/releases/download/intro-video/awdemos-weight-compression-intro.mp4?v=3"><img src="https://github.com/awdemos/weight-compression/releases/download/intro-video/awdemos-weight-compression-preview.gif?v=3" alt="Weight Compression intro video preview (click for full video with sound)" width="100%"></a>

<p align="center"><a href="https://github.com/awdemos/weight-compression/releases/download/intro-video/awdemos-weight-compression-intro.mp4?v=3">Watch or download the intro video with sound (MP4)</a> | <a href="https://github.com/awdemos/weight-compression/releases/download/intro-video/awdemos-weight-compression-poster.jpg?v=3">Poster image</a></p>
<!-- /product-intro-video -->


Lossless compression for BF16 (brain float 16, a 16-bit floating point format) LLM weights. The compressed weights are roughly 25-30% smaller than the original, and decompressing them gives back bytes identical to the input, so there is no quantization error and no quality tradeoff. The compressed data is laid out in a fixed-width form, meaning a matrix multiply kernel can read it without a variable-length decode step. The results here are from the whole NVIDIA Nemotron-3-Nano-30B-A3B-BF16 model: all 6,174 BF16 tensors reconstruct exactly.

- **Read it:** the visual writeup is live at https://brianbell-x.github.io/weight-compression/, and the same page is in the repo at [index.html](index.html), with the candidate 0009 version at [writeup/index.html](research/candidates/0009-fusible-exponent-codebook/writeup/index.html).
- **Test it:** [REPRODUCE.md](research/candidates/0009-fusible-exponent-codebook/REPRODUCE.md).

## What is in the box

Candidate 0009 (`fusible-exponent-codebook`) is the approach behind the headline numbers. Each candidate directory holds a brief describing the idea, the test notes, the scripts that produced the measurements, and the JSON or CSV artifacts those scripts wrote.

## Quick start

Prerequisites: `uv` installed, Python 3.12 or newer (the project requires `>=3.12`), and a local BF16 safetensors checkpoint to point the script at.

```bash
uv sync
# verify losslessness and size reduction on a BF16 model you have locally:
uv run python research/candidates/0009-fusible-exponent-codebook/tools/reproduce.py --model /path/to/model.safetensors
```

Replace `/path/to/model.safetensors` with the path to your own checkpoint. The script reports a bit-exact round-trip check; `bit-exact round-trip : ALL PASS` is the whole point, and it means the compression is confirmed lossless for that model.

For the GPU benchmarking steps, see [GPU_RUN.md](research/candidates/0009-fusible-exponent-codebook/tests/GPU_RUN.md). Full instructions, including reproducing the headline reduction on the real 30B model, are in [REPRODUCE.md](research/candidates/0009-fusible-exponent-codebook/REPRODUCE.md).

## Where to look for other work

- [research/candidates/](research/candidates/) holds the other experiments, including `0001-bf16-exponent-plane`, `0002-f32-dead-precision`, `0003-cross-expert-base-delta`, `0004-embedding-vocab-tail-redundancy`, `0010-similarity-survey`, and `0012-lossless-ceiling`.
- [research/notes/findings-ledger.md](research/notes/findings-ledger.md) is the running record of what each experiment found, with [mental-model.md](research/notes/mental-model.md) and [NEXT_DIRECTIONS.md](research/notes/NEXT_DIRECTIONS.md) alongside it.
- [research/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16/](research/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16/) contains notes on the model itself, including a shard walkthrough and a model breakdown.

## License

See [LICENSE](LICENSE).
