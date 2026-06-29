# Config OpenRouter - Nhà cung cấp rẻ nhất cho Kilo Code

Cấu hình này ép các model qua **provider rẻ nhất** trên OpenRouter để tiết kiệm chi phí tối đa khi dùng Kilo Code.

## Model Mapping

| Model | Provider |
|---|---|
| `deepseek/deepseek-v4-pro` | `deepseek` |
| `minimax/minimax-m3` | `minimax/fp8` |
| `z-ai/glm-5.2` | `gmicloud/fp8` |
| `qwen/qwen3.7-max` | `alibaba` |
| `deepseek/deepseek-v4-flash` | `gmicloud/fp8` |

## Cách dùng

Copy file `.kilo/kilo.jsonc` vào project của bạn hoặc global config tại:

- **Windows**: `%USERPROFILE%\.config\kilo\kilo.json`
- **macOS/Linux**: `~/.config/kilo/kilo.json`
