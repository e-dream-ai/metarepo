---
name: edream-sdk
description: infinidream Python package (python-api repo) reference - install, client API, supported infinidream_algorithm values and their key params, and the gen.py test script. Use when writing Python that talks to the e-dream backend API, downloading dreams, or submitting dreams by algorithm.
---

# Shared SDK (infinidream)

**Quickstart:** https://docs.google.com/document/d/1sXfGgogyrDyaOOxCyG6uvkG1l6uTUE2iNdkqVAa-N0Q

The `infinidream` package (python-api repo) is used by video, engines, and electric-sheep-engine for backend API communication.

```bash
# Install
pip install git+https://github.com/e-dream-ai/python-api.git

# Or clone and install locally
git clone https://github.com/e-dream-ai/python-api.git
cd python-api && pip install -r requirements.txt
```

In a requirements file, write `infinidream @ git+https://github.com/e-dream-ai/python-api.git@main` (or `#egg=infinidream`).
The version number does not change between commits, so `pip install -U` keeps the old copy. Use `--force-reinstall --no-deps` to update.

```python
from infinidream.client import create_client
client = create_client(backend_url, api_key)   # e.g. https://api-alpha.infinidream.ai/api/v1
dream = client.get_dream(uuid)                 # returns a plain dict, not an object
client.download_file(dream["original_video"] or dream["video"], "out.mp4")
```

`original_video` is the uploaded/rendered file; `video` is the transcoded `_processed.mp4`.

See `python-api/src/infinidream/client/` for the client API: `infinidream_client.py` (`create_client`),
`dream_client.py` (`get_dream`, `create_dream_from_prompt`), `playlist_client.py`, `file_client.py` (`download_file`).

### Supported Algorithms

| Algorithm    | `infinidream_algorithm` | Key Params                                               |
| ------------ | ----------------------- | -------------------------------------------------------- |
| Qwen Image   | `qwen-image`            | `prompt`, `size`, `seed`                                 |
| Wan T2V      | `wan-t2v`               | `prompt`, `duration`, `size`                             |
| Wan I2V      | `wan-i2v`               | `prompt`, `image`, `duration`                            |
| Wan I2V LoRA | `wan-i2v-lora`          | `prompt`, `image`, `high_noise_loras`, `low_noise_loras` |
| Deforum      | `deforum`               | `0` (prompt), `max_frames`, `width`, `height`            |
| AnimateDiff  | `animatediff`           | `prompts`, `frame_count`, `steps`                        |
| Enhance      | `enhance`               | `video_uuid`, `upscale_factor`, `interpolation_factor`   |

### Test Script

```bash
cd python-api
cp .env.example .env  # Add API_KEY from infinidream.ai/my-profile
python tests/gen.py --algo deforum
python tests/gen.py --algo qwen-image
python tests/gen.py --algo wan-i2v
```
