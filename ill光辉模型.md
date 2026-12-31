# ill 光辉模型 LoRA 训练文档（矢量块面）

记录一次以 Illustrious-XL v0.1 为底模、矢量块面数据集为素材的 SDXL LoRA 训练参数，供后续复现与“一键训练光辉模型”使用。

## 1. 任务概况

| 项目 | 值 |
| --- | --- |
| 任务名 | `矢量块面ill_v0.1` |
| 任务类型 | `extension` / `diffusion_trainer`（UI 任务，job_type: train） |
| 创建日期 | 2026-12-31 |
| 初始状态 | stopped（未启动，可在 UI 点 Start） |
| 底模 | `J:\ai-toolkit-me\ai-toolkit\models\ill\illustriousXL_v01.safetensors`（arch: sdxl） |
| 数据集 | `J:\ai-toolkit-me\ai-toolkit\datasets\ill矢量块面`（52 张 1024×1024，txt 标注） |
| 输出目录 | `J:\ai-toolkit-me\ai-toolkit\output\矢量块面ill_v0.1` |
| 触发词 | 无（`trigger_word: null`，`xystyle` 已内嵌在每条标注开头） |

## 2. 参数记录

### 2.1 模型

| 参数 | 值 | 说明 |
| --- | --- | --- |
| `model.name_or_path` | `...\models\ill\illustriousXL_v01.safetensors` | SDXL 架构底模 |
| `model.arch` | `sdxl` | 不可写成 flux 系 |
| `model.quantize` / `quantize_te` | `false` / `false` | 24GB 显存可直接 bf16 全精度训练 |
| `model.low_vram` | `false` | 显存不足时再改 true |
| `model.dtype`（train） | `bf16` | 30/40 系推荐；老卡改 float16 |

### 2.2 网络（LoRA）

| 参数 | 值 |
| --- | --- |
| `network.type` | `lora` |
| `network.linear` | `32` |
| `network.linear_alpha` | `16` |

### 2.3 数据集

| 参数 | 值 |
| --- | --- |
| `folder_path` | `J:\ai-toolkit-me\ai-toolkit\datasets\ill矢量块面` |
| `caption_ext` | `txt` |
| `caption_dropout_rate` | `0.05` |
| `resolution` | `[1024]`（配 bucket，不要用偏离 1024 的奇怪比例） |
| `cache_latents_to_disk` | `true` |
| `num_repeats` | `1` |
| 图片数量 / 尺寸 | 52 张，全部 1024×1024 |

### 2.4 训练

| 参数 | 值 | 说明 |
| --- | --- | --- |
| `steps` | `12000` | 52 张 / batch 4 ≈ 每 epoch 13 步，约 923 epoch |
| `batch_size` | `4` | 24GB 显存 OK；OOM 时降到 2 |
| `gradient_accumulation` | `1` | |
| `lr` | `1e-4` | |
| `optimizer` | `adamw8bit` | |
| `optimizer_params.weight_decay` | `0.0001` | |
| `noise_scheduler` | `ddpm` | SDXL 是 epsilon 预测，不可用 flowmatch |
| `timestep_type` | `sigmoid` | |
| `train_unet` / `train_text_encoder` | `true` / `false` | 只训 UNet，TE 关闭 |
| `gradient_checkpointing` | `true` | |
| `cache_text_embeddings` | `false` | 已知兼容缺陷：开启会报 FakeTextEncoder 无 config 属性，SDXL 不要开 |
| `ema_config.use_ema` | `false` | |
| `loss_type` | `mse` | |

### 2.5 保存

| 参数 | 值 |
| --- | --- |
| `save_every` | `400`（共 30 个存档点） |
| `max_step_saves_to_keep` | `30` |
| `save_format` | `diffusers` |
| `save.dtype` | `bf16` |
| `push_to_hub` | `false` |

### 2.6 样例（采样）

| 参数 | 值 |
| --- | --- |
| `sampler` | `ddpm` |
| `sample_every` | `400` |
| `width` × `height` | 1024 × 1024 |
| `sample_steps` / `guidance_scale` | `25` / `6` |
| `seed` / `walk_seed` | `666` / `true` |
| `neg` | 空 |

## 3. 一键训练

### 方式 A：UI 直接启动（最省事）

1. 打开 AI Toolkit 界面 → Jobs 列表，找到任务 `矢量块面ill_v0.1`（状态 stopped）。
2. 点 Start 即可按上述参数原样开训；训练中断后再次点 Start 会自动从最近的存档点续训。
3. 想保留这条记录再改参数重训时，可用 UI 的复制/另存为生成新任务再调整。

### 方式 B：命令行一键跑（适合脚本化）

1. 把第 4 节的完整 YAML 保存为 `config/train_lora_ill_vector_block.yaml`。
2. 在项目根目录执行：

```powershell
.\.venv\Scripts\python.exe run.py train_lora_ill_vector_block
```

也支持直接传绝对路径：

```powershell
.\.venv\Scripts\python.exe run.py j:\ai-toolkit-me\ai-toolkit\config\train_lora_ill_vector_block.yaml
```

中断后重复这条命令即自动续训（依赖 `output\矢量块面ill_v0.1` 下的存档点）。换数据集或换底模时，只改 YAML 里的 `name`、`folder_path`、`model.name_or_path` 三处即可复用全部参数。

## 4. 完整配置（YAML）

```yaml
job: extension
config:
  name: 矢量块面ill_v0.1
  process:
  - type: diffusion_trainer
    training_folder: J:\ai-toolkit-me\ai-toolkit\output
    sqlite_db_path: j:\ai-toolkit-me\ai-toolkit\aitk_db.db
    device: cuda
    trigger_word: null
    performance_log_every: 10
    network:
      type: lora
      linear: 32
      linear_alpha: 16
      network_kwargs:
        ignore_if_contains: []
    save:
      dtype: bf16
      save_every: 400
      max_step_saves_to_keep: 30
      save_format: diffusers
      push_to_hub: false
    datasets:
    - folder_path: J:\ai-toolkit-me\ai-toolkit\datasets\ill矢量块面
      mask_path: null
      mask_min_value: 0.1
      default_caption: ''
      caption_ext: txt
      caption_dropout_rate: 0.05
      cache_latents_to_disk: true
      is_reg: false
      network_weight: 1
      resolution:
      - 1024
      controls: []
      shrink_video_to_frames: true
      num_frames: 1
      flip_x: false
      flip_y: false
      num_repeats: 1
    train:
      batch_size: 4
      bypass_guidance_embedding: false
      steps: 12000
      gradient_accumulation: 1
      train_unet: true
      train_text_encoder: false
      gradient_checkpointing: true
      noise_scheduler: ddpm
      optimizer: adamw8bit
      timestep_type: sigmoid
      content_or_style: balanced
      optimizer_params:
        weight_decay: 0.0001
      unload_text_encoder: false
      cache_text_embeddings: false
      lr: 0.0001
      ema_config:
        use_ema: false
        ema_decay: 0.99
      skip_first_sample: false
      force_first_sample: false
      disable_sampling: false
      dtype: bf16
      diff_output_preservation: false
      diff_output_preservation_multiplier: 1
      diff_output_preservation_class: person
      switch_boundary_every: 1
      loss_type: mse
    logging:
      log_every: 1
      use_ui_logger: true
    model:
      name_or_path: J:\ai-toolkit-me\ai-toolkit\models\ill\illustriousXL_v01.safetensors
      quantize: false
      qtype: qfloat8
      quantize_te: false
      qtype_te: qfloat8
      arch: sdxl
      low_vram: false
      model_kwargs: {}
      compile: false
    sample:
      sampler: ddpm
      sample_every: 400
      sample_start_step: 0
      width: 1024
      height: 1024
      samples:
      - prompt: xystyle, full body of a young woman, 6 head-tall proportions, pink-purple hair in a big side ponytail, black beanie with a red-orange striped band and round goggles, black round glasses, small smile, white cropped jacket with mechanical details, black crop top with a red collar piece, yellow ribbon at the neck, bare midriff, white baggy pants with wide cuffs, gray circular mechanical pads on the hips with orange centers, red straps and triangle accents on the pants, printed letters on the pants, black shoes with gold buttons, one hand touching the hat brim and the other hand on the hip, standing with legs apart, plain white background, full body three-quarter view, even lighting
      - prompt: xystyle, chibi crocodile warrior, 3 head-tall proportions, big head and short body, green scaly skin with dark green spots, cream colored belly and lower jaw, cream spikes along the back, large yellow eyes with narrow black pupils, white triangular fangs, white tooth necklace with brown cords, brown leather belt and loincloth, holding a wooden spear with a gray stone spearhead and brown wrapped binding, green tail with cream tip, a small green fist at his side, plain white background, three-quarter front view, even lighting
      - prompt: xystyle, chibi knight, 3 head-tall proportions, big head and short legs, gray metal helmet with a black visor gap, small black oval eyes, small smile, blond braid hanging out of the helmet, gray plate armor on the shoulders, arms and legs, black gloves, white tabard with a golden sun emblem, brown belt with a gold buckle, holding a large sword with a white and gray blade and a gold crossguard and pommel, brown handle, standing with legs apart, plain white background with a soft shadow, front view, even lighting
      - prompt: xystyle, a single faceted gemstone, hexagon shaped cut stone, pink, light pink, magenta and purple triangular facets, white highlight facet at the upper left, dark navy edge border, object alone and centered, plain white background, front view, even lighting, no cast shadow, no people
      - prompt: xystyle, chibi barbarian king, 3 head-tall proportions, big head and muscular bare torso, gold crown with orange-red diamond gems, long white beard and white eyebrows, angry gritted teeth, brown fur and leather loincloth, gold belt buckle, large gold gauntlet on the left fist, gold armor piece on the left leg, brown cape flying behind, barefoot with leather sandals, holding a gray stone axe with a wooden handle in the right hand, lunging low stance, plain off-white cracked stone background, three-quarter front view, dramatic side lighting
      neg: ''
      seed: 666
      walk_seed: true
      guidance_scale: 6
      sample_steps: 25
      num_frames: 1
      fps: 1
meta:
  name: '[name]'
  version: '1.0'
```

## 5. 样例 prompt 来源（随机 5 条标注）

| 序号 | 来源文件 | 内容概要 |
| --- | --- | --- |
| 1 | `datasets\ill矢量块面\slsk46.txt` | 6 头身少女全身，粉紫侧马尾、黑针织帽+护目镜、白短夹克 |
| 2 | `datasets\ill矢量块面\slsk26.txt` | Q版 3 头身鳄鱼战士，木矛+石矛头、白牙项链 |
| 3 | `datasets\ill矢量块面\slsk58.txt` | Q版 3 头身骑士，灰盔甲、金太阳纹罩袍、大剑 |
| 4 | `datasets\ill矢量块面\slsk96.txt` | 单颗六边形切面粉紫宝石物件 |
| 5 | `datasets\ill矢量块面\slsk62.txt` | Q版 3 头身蛮族王，金冠白须、金护手、石斧 |

## 6. 开训前检查与调参备查

- 底模、数据集路径存在，图片与 txt 同名配对（52 组）。
- 标注规范：全部以 `xystyle, ` 开头；只描述画面内容/物件/构图/视角/光影，不写风格词；Q版需写明“chibi / 3 head-tall proportions”。
- 24GB 显存（如 3090）：bf16 + batch 4 可直跑；若 OOM，依次尝试 batch 4→2、`model.low_vram: true`。
- 不要开启 `cache_text_embeddings`（SDXL 下已知报错）。
- 12000 步对 52 张属偏多配置，若中途样例出现画面僵硬、训练图泄漏，可在 6000~8000 步的存档点提前取用，不必跑满。
- 底座为 Illustrious-XL v0.1 预览版：在其上训练的 LoRA 与 v1.0/v1.1 兼容性有限，若要长期复用建议后续换官方正式版底座。

## 7. 变更记录

| 日期 | 内容 |
| --- | --- |
| 2026-12-31 | 创建任务 `矢量块面ill_v0.1`（12000 步 / 每 400 步保存 / 5 条随机标注样例），并记录本参数文档 |
