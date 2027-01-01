# MAYC 变异猿 · 第二批 9,574 只（以太坊原版）

Mutant Ape Yacht Club（MAYC，以太坊主网 `0x60e4d786628fea6478f785a6d7e704777c86a7c6`）**第二批**：编号 10000–30006 区间内链上已铸的 9,574 只。
（第一批 0–9999 的 10,000 只在 `mayc-mutants` 仓库。）

## 目录

- `jpg/<编号>.jpg` —— 512×512 JPG（q88，平均 ~53KB/张）
- `traits.json` —— 每只的完整属性（Background / Fur / Eyes / Mouth / Clothes / Hat / Earring / Name），外加 `image_cid` 和 `rarity_score` / `rarity_rank`（本批内排名）

## 这批与第一批的区别

- 编号不连续：10000–30006 之间只有 9,574 个已铸编号，其余 10,433 个是链上不存在的空号
- 更偏 M2 血清：M1 7,248 / M2 2,319 / **Mega 7 只**
- Mega 7 只全在这批：30000 Mega Robot / 30001 Mega Death Bot / 30002 Mega Zombie / 30003 Mega Noise / 30004 Mega DMT / 30005 Mega Trippy / 30006 Mega Gold

## 来源

- 元数据：官方 API `https://boredapeyachtclub.com/api/mutants/<id>`（逐个编号探测，404 = 未铸）
- 原图：元数据里的 `image` CID，经 4 个 IPFS 网关（ipfs/apac/eu/latam.orbitor.dev）拉取，1262×1262 RGBA PNG，缩到 512 JPG

## 注意

Yuga Labs 官方美术资产，版权归 Yuga Labs。仅作研究与对照参考，不要商用。
