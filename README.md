---
license: other
license_name: open-government-data-license-1.0
language:
- zh
- en
size_categories:
- 1K<n<10K
task_categories:
- text-retrieval
- text-generation
tags:
- legal
- taiwan
- law
- markdown
---

# Taiwan Law Markdown Dataset

結構化 Markdown 版台灣現行法規（1343 部），**每部法規一個 `.md` 檔**，
保留原始「編 / 章 / 節 / 款 / 目 / 條」章節層級。

## 資料來源與定位

```
法務部全國法規資料庫 (law.moj.gov.tw)
    ↓ 每週同步
lianghsun/tw-law (HF dataset)
    ↓ scripts/build_tw_law_md.py
本資料集（純格式轉換）
```

**本資料集不重複爬 MOJ**，直接從 [`lianghsun/tw-law`](https://huggingface.co/datasets/lianghsun/tw-law) 讀取結構化 JSONL，
轉換為 Markdown heading hierarchy + SQLite FTS5，方便：

- 人類閱讀與 AI context 載入
- 透過 Git diff 追蹤修法變化
- 離線全文檢索（SQLite FTS5 trigram，查詢 < 1ms）

## 檔案結構

```
├── tw-law-md/                    # 1343 部法規，每部一個 .md
│   ├── 憲法/
│   │   └── 中華民國憲法.md
│   ├── 行政＞法務部＞法律事務目/
│   │   └── 民法.md
│   └── ...
├── tw-law.parquet                # 同樣內容的 parquet 表
└── tw-law.db                     # SQLite + FTS5，供本地查詢
```

## 使用方式

### 載入 Parquet（HF datasets）

```python
from datasets import load_dataset
ds = load_dataset("lawchat-oss/tw-law-md")
print(ds["train"][0]["md_content"][:500])
```

### 下載 SQLite 做本地查詢

```python
from huggingface_hub import hf_hub_download
db_path = hf_hub_download(
    repo_id="lawchat-oss/tw-law-md",
    filename="tw-law.db",
    repo_type="dataset",
)

import sqlite3
conn = sqlite3.connect(db_path)
for name, in conn.execute(
    "SELECT name FROM laws WHERE rowid IN "
    "(SELECT rowid FROM laws_fts WHERE laws_fts MATCH ?) LIMIT 10",
    ("消滅時效",),
):
    print(name)
```

### 直接讀 MD 檔

```python
from huggingface_hub import snapshot_download
local_dir = snapshot_download(repo_id="lawchat-oss/tw-law-md", repo_type="dataset")
with open(f"{local_dir}/tw-law-md/行政＞法務部＞法律事務目/民法.md") as f:
    print(f.read())
```

## Markdown 格式規範

```markdown
---
pcode: "B0000001"
name: "民法"
name_en: "Civil Code"
modified_date: 2021-01-20
source_url: "https://law.moj.gov.tw/..."
---

# 民法

## 第 一 編 總則            (← h2: 編)
### 第 一 章 法例           (← h3: 章)
#### 第 一 節 ...           (← h4: 節)

##### 第 1 條               (← h5: 條，固定層級)
民事，法律所未規定者...
```

條文一律使用 `h5`，確保不論章節單位深淺都低於任何章節 heading。

## 授權

- **原始資料**：法務部全國法規資料庫，[政府資料開放授權條款 1.0](https://data.gov.tw/license)
- **上游工具**：[lianghsun/tw-law](https://huggingface.co/datasets/lianghsun/tw-law)（MIT）
- **本資料集**：同上游授權（Open Government Data License 1.0）

## 產出工具

本資料集由 [mcp-taiwan-legal-db/scripts/build_tw_law_md.py](https://github.com/lawchat-oss/mcp-taiwan-legal-db) 產出。
每週自動同步，commit diff 對應上游異動。
