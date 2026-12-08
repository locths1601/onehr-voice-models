Bản sao model **VieNeu-TTS v3 Turbo** (ONNX, CPU) và codec **MOSS-Audio-Tokenizer-Nano-ONNX**, đóng gói nguyên cấu trúc cache Hugging Face (`hub/models--…`), dùng cho skill lồng tiếng HDSD ONEHR khi môi trường không truy cập được huggingface.co.

- `vieneu-v3turbo-hf-cache.tar`: giải nén vào `~/.cache/huggingface/` rồi chạy `vieneu` với `HF_HUB_OFFLINE=1`.
- SHA-256: xem `vieneu-v3turbo-hf-cache.tar.sha256`.

Nguồn gốc và giấy phép (không chỉnh sửa model):
- pnnbao-ump/VieNeu-TTS-v3-Turbo, revision b5daee790bf7f94da74232259b4d8388dd2b80a7, Apache-2.0, tác giả Phạm Nguyễn Ngọc Bảo (https://github.com/pnnbao97/VieNeu-TTS).
- OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano-ONNX, revision ceff0d0749bfb3fa2d61149794ec6feef0d1e1ae, OpenMOSS Team (MOSS-TTS family, Apache-2.0).

## Cách tải và ghép
File được chia thành 7 phần (`.part00` … `.part06`, mỗi phần ≤ 90 MB) để vừa giới hạn của GitHub.
```bash
BASE=https://raw.githubusercontent.com/locths1601/onehr-voice-models/models/vieneu-v3turbo
for i in 00 01 02 03 04 05 06; do curl -fsSLO "$BASE/vieneu-v3turbo-hf-cache.tar.part$i"; done
cat vieneu-v3turbo-hf-cache.tar.part* > vieneu-v3turbo-hf-cache.tar   # kiểm tra với full.sha256
mkdir -p ~/.cache/huggingface && tar -xf vieneu-v3turbo-hf-cache.tar -C ~/.cache/huggingface
HF_HUB_OFFLINE=1 python3 -c "from vieneu import Vieneu; Vieneu(mode='v3turbo')"
```
