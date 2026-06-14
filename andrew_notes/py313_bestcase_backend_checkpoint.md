# Py313 best-case backend checkpoint

Date: 06/14/2026 04:44:39

Install folder:
- H:\ComfyUI_Trellis2_Py313

Working stack:
- Python: 3.13
- Torch: 2.10.0+cu130
- Torch CUDA reported: 13.0
- Trellis2 wheels: wheels/Windows/Torch2100/CUDA 13.1/cp313
- Open3D: 0.19.0+241aaee cp313 GitHub Actions wheel
- triton-windows installed and flex_gemm imports
- xformers installed and backend works
- flash-attn: 2.8.3+cu130torch2.10 cp313 Windows wheel
- flash_attn_2_cuda works when torch lib path is on PATH

Launch note:
set PATH=H:\ComfyUI_Trellis2_Py313\venv\Lib\site-packages\torch\lib;%PATH%
python main.py

Known good:
- Basic Trellis generation worked.
- backend=xformers worked.
- sparse_backend=xformers worked.
- flash_attn_2_cuda import worked after PATH included torch\lib.
- Shared models folder works via junction.

Shared models:
- H:\ComfyUI_Trellis2_Py313\ComfyUI\models is a junction to H:\ComfyUI_Trellis2\ComfyUI\models

## Py313 xformers 0.0.35 / flash-attn checkpoint

Date: 06/14/2026 05:14:27

Working stack:
- Python 3.13
- Torch 2.10.0+cu130
- Torch CUDA reported: 13.0
- Trellis2 wheels: Windows / Torch2100 / CUDA 13.1 / cp313
- Open3D: 0.19.0+241aaee cp313 dev wheel
- xformers: 0.0.35
- flash-attn: 2.8.3+cu130torch2.10
- flex_gemm, o_voxel, natten, nvdiffrast, nvdiffrec_render import successfully
- flash_attn_2_cuda works when torch\lib is prepended to PATH

Launch requirement:
set PATH=H:\ComfyUI_Trellis2_Py313\venv\Lib\site-packages\torch\lib;%PATH%

Known-good test:
- Basic Trellis generation succeeded.
- backend=xformers / sparse_backend=xformers performed better than 0.0.34 in baseline test.

