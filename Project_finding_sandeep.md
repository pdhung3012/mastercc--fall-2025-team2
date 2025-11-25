# Project Compatibility Findings

Audit of 11 deep learning repositories against modern dependency stacks.

| # | Project | Repository | Status | Notes |
| --- | --- | --- | --- | --- |
| 1 | ConvNeXt | `facebookresearch/ConvNeXt` | ✅ Works w/ fixes | Adjust optimizer imports; replace Adafactor usage. |
| 2 | DEQ-DDIM | `locuslab/deq-ddim` | ✅ Working | No blocking issues observed. |
| 3 | RAFT | `princeton-vl/RAFT` | ✅ Working | Runs as-is. |
| 4 | NeRF | `bmild/nerf` | ⚠️ Partial | ImageIO and Keras API shifts break current build. |
| 5 | Soft-IntroVAE | `taldatech/soft-intro-vae-pytorch` | ✅ Working | No compatibility gaps found. |
| 6 | CTSMA | `cchao0116/CTSMA-ICML21` | ❌ Broken | Relies on removed TF random seeding API. |
| 7 | DeepSleepNet | `akaraspt/tinysleepnet` | ❌ Broken | Imports from deprecated `tf.contrib`. |
| 8 | TinySleepNet | `akaraspt/deepsleepnet` | ❌ Broken | Depends on removed `tf.app.flags` utilities. |
| 9 | Mask_RCNN | `matterport/Mask_RCNN` | ⚠️ Partial | Setup docs request `pip install distutils`. |
| 10 | StyleGAN2 | `NVlabs/stylegan2` | ❌ Broken | Requires `tf.contrib` components. |
| 11 | maskrcnn-benchmark | `facebookresearch/maskrcnn-benchmark` | ❌ Broken | References deleted `torch._six`. |

---

## Project #1 — ConvNeXt

- **Repo**: [`facebookresearch/ConvNeXt`](https://github.com/facebookresearch/ConvNeXt)  
- **Status**: ✅ Works with minor fixes  
- **Issues**
  - Update optimizer import: `from timm.optim.nadam import Nadam` → `from torch.optim import NAdam as Nadam`.
  - `transformers.optimization.Adafactor` removed upstream; swap to supported optimizer.

---

## Project #2 — DEQ-DDIM

- **Repo**: [`locuslab/deq-ddim`](https://github.com/locuslab/deq-ddim)  
- **Status**: ✅ Working fine  
- **Notes**: Last commit ~2 years ago but dependencies still install and run.

---

## Project #3 — RAFT & NeRF

### RAFT
- **Repo**: [`princeton-vl/RAFT`](https://github.com/princeton-vl/RAFT)  
- **Status**: ✅ Working

### NeRF
- **Repo**: [`bmild/nerf`](https://github.com/bmild/nerf)  
- **Status**: ⚠️ Partially broken  
- **Issues**
  - `imageio.imread(..., ignoregamma=True)` fails because `ignoregamma` was removed in imageio ≥2.9 / Pillow plugin.
  - Keras 3 (TF ≥2.15) requires tuple arguments in `Reshape`, so `Reshape((n))` must become `Reshape((n,))`.

---

## Project #4 — Soft-IntroVAE (ICLR 2021)

- **Repo**: [`taldatech/soft-intro-vae-pytorch`](https://github.com/taldatech/soft-intro-vae-pytorch)  
- **Status**: ✅ Working fine

---

## Project #5 — CTSMA (ICML 2021)

- **Repo**: [`cchao0116/CTSMA-ICML21`](https://github.com/cchao0116/CTSMA-ICML21)  
- **Status**: ❌ Broken  
- **Issue**: `tensorflow._api.v2.random` no longer exposes `set_random_seed`, signaling tight coupling to deprecated TF 1.x APIs.

---

## Project #6 — DeepSleepNet

- **Repo**: [`akaraspt/tinysleepnet`](https://github.com/akaraspt/tinysleepnet)  
- **Status**: ❌ Broken  
- **Issue**: Importing `tensorflow.contrib` fails under TensorFlow 2.x, preventing the model from loading.

---

## Project #7 — TinySleepNet

- **Repo**: [`akaraspt/deepsleepnet`](https://github.com/akaraspt/deepsleepnet)  
- **Status**: ❌ Broken  
- **Issues**
  - `tf.app.flags` removed, causing AttributeError at startup.
  - `model.py` also produces `SyntaxWarning: invalid escape sequence '\/'`; needs raw strings.

---

## Project #8 — Mask_RCNN

- **Repo**: [`matterport/Mask_RCNN`](https://github.com/matterport/Mask_RCNN)  
- **Status**: ⚠️ Partially broken  
- **Issue**: Setup instructions recommend `pip install distutils`, which is not available in Python 3.12+. Need updated install guidance (keep `setuptools`).

---

## Project #9 — StyleGAN2

- **Repo**: [`NVlabs/stylegan2`](https://github.com/NVlabs/stylegan2)  
- **Status**: ❌ Broken  
- **Issue**: `dnnlib/tflib/tfutil.py` imports `tensorflow.contrib`, blocking execution on TensorFlow 2.x.

---

## Project #10 — maskrcnn-benchmark

- **Repo**: [`facebookresearch/maskrcnn-benchmark`](https://github.com/facebookresearch/maskrcnn-benchmark)  
- **Status**: ❌ Broken  
- **Issue**: Uses `torch._six`, which was deleted from PyTorch 2.x, so imports fail immediately.

---

## Summary & Patterns

- **Working fine**: DEQ-DDIM, RAFT, Soft-IntroVAE.  
- **Working with fixes**: ConvNeXt (optimizer imports), NeRF (imageio + Keras APIs), Mask_RCNN (installation docs).  
- **Broken**: CTSMA, DeepSleepNet, TinySleepNet, StyleGAN2, maskrcnn-benchmark.  
- **Trend**: PyTorch repos typically run after light tweaks; TensorFlow 1.x-era projects fail due to removed APIs (`tf.contrib`, `tf.app`, old seeding utilities).
