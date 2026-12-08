# SSD 1TB 三平台价格采集

- `data/YYYY-MM-DD.csv`：每日主表（PCIe 4.0 白名单 14 型号 × 京东/淘宝/拼多多）
- `data/YYYY-MM-DD-pcie30.csv`：PCIe 3.0 专项表（8 型号 × 3 平台）
- `latest.csv`：最新主表副本，服务器只需读这一个文件

服务器拉取建议：`git clone --depth 1` 或 `git pull --depth 1`，只取最新提交。
