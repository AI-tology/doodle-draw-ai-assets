# Doodle Magic AI - Assets

Public assets for the Doodle Magic AI app including optimized AI models.

## Models

### Android - INT8 Quantized ORT Models

| Model | Path | Size | Format |
|-------|------|------|--------|
| SD 1.5 INT8 | `models/android/sd15-int8-ort/` | 991 MB | ORT (ONNX Runtime) |

#### SD 1.5 INT8 Details
- **Source**: runwayml/stable-diffusion-v1-5 via modularai/stable-diffusion-1.5-onnx
- **Quantization**: Dynamic INT8 (weights quantized, activations float32)
- **Peak RAM**: ~2-3 GB (vs 7.7 GB for FP16)
- **Components**: unet/model.ort (823MB), text_encoder/model.ort (118MB), vae_decoder/model.ort (48MB)
- **Resolution**: 512x512
- **License**: CreativeML Open RAIL-M

## Open-source licences

The app's Settings › Open-source licences screen lists the components it uses. Full licence texts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Our build fixes to the on-device translation engine (mozilla/translations) are in [bergamot/patches/](bergamot/patches/).
