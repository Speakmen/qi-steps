# 陌生人验证路径（VERIFY）

**公开账本快照**：https://101.133.237.151.sslip.io/manual/ledger/（每日 23:05 发布；本页生成时为 2026-12-27 快照，8172 行，seq 1..8171）

```sh
mkdir -p qi-ledger && cd qi-ledger
for f in ledger_all.jsonl tail.json ledger_forks.json verify_dms_ledger.py; do
  curl -O https://101.133.237.151.sslip.io/manual/ledger/$f; done
TIP=$(python3 -c "import json;print(json.load(open('tail.json'))['tail_hash'])")
N=$(python3 -c "import json;print(json.load(open('tail.json'))['full_lines'])")
python3 verify_dms_ledger.py ledger_all.jsonl --forks ledger_forks.json --expect-tip "$TIP" --expect-count "$N"
```

**应看到**：

```
行数 8172｜seq 1..8171
自哈希复算通过 7820 行｜脱敏行 235（只核链接）｜void 312｜分叉 1
链尾 c71d1daba07c290a4acf46e074c024aefae6f5c0f4b1bceb50d7fd138263911e
✓ 一致：链接、各自哈希、行数、锚点都对得上
```

**解读**：脱敏行只核链接；void 312 是作废记录（链不能删）；分叉 1 = seq 4730（已登记在 ledger_forks.json 白名单）；外置盘 3 = 盘没插 → 不算核过也不算失败；内容级（ref→文件 sha256）需对应文件，公开快照只带账本行。

**失败 / 不一致**：到 https://github.com/Speakmen/qi-steps/issues 开 issue，附命令、tail.json 日期、期望值与实际输出（含行号/seq）。
