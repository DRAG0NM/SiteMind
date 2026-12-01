# NOTICE

本文件说明 SiteMind（设施资产认知智能体）仓库所使用的第三方数据、标准、政策文件与开源组件，以及各自的来源与许可要求。

## 本仓库许可状态

除文件中另有说明外，本仓库的代码、文档与自制图形的版权归作者所有。仓库当前**未附带开源许可证（LICENSE）**；在补充许可证之前，不授予复制、修改或再分发许可，引用或复用前请先联系维护者。

## 随仓库分发的第三方数据与政策文件

以下内容以样例或切片形式随仓库分发，用于仿真运行、离线回放与评测验证，来源与许可如下：

| 内容 | 来源与出处 | 许可 | 仓库位置 |
| ----- | ----- | ----- | ----- |
| HIPE v1.0.1（一周切片） | KIT Energy Status Data；Bischof et al.，DOI [10.1145/3208903.3210278](https://doi.org/10.1145/3208903.3210278)；Zenodo [14054902](https://zenodo.org/records/14054902) | CC BY 4.0 | `fixtures/timeseries/hipe_excerpt.json`、`fixtures/packs/production/hipe_day_*.json` |
| PVGIS 5.3（2017 小时序列切片） | European Commission Joint Research Centre, PVGIS | 欧盟数据使用条款（[usage conditions](https://joint-research-centre.ec.europa.eu/photovoltaic-geographical-information-system-pvgis/general-information/usage-conditions-data-protection_en)） | `fixtures/timeseries/pvgis_2017_excerpt.json` |
| D05 资产级用电（一周切片） | Flynn et al. (2026), *Industrial Asset-Level Electrical Energy Dataset from a Manufacturing Facility (15-Minute Aggregates)*, v1.0, Zenodo，DOI [10.5281/zenodo.19180972](https://doi.org/10.5281/zenodo.19180972) | CC BY 4.0 | `fixtures/sites/factory/d05_week.parquet` |
| MetroPT-3（空压机 APU 切片） | Davari, Veloso, Ribeiro & Gama (2021), *MetroPT-3 Dataset*, UCI Machine Learning Repository，DOI [10.24432/C5VW3R](https://doi.org/10.24432/C5VW3R) | CC BY 4.0 | `fixtures/equipment/metropt3/*.csv` |
| MaintIE（gold 前 50 条样例） | [nlp-tlp/maintie](https://github.com/nlp-tlp/maintie) 提交 `825e7710e4129598da997276a38b3cb40b200bc2`；Bikaun et al., LREC-COLING 2024 | MIT（上游版权声明保留于 `LICENSE.md` 原文） | `fixtures/ontology/maintie/` |
| 江苏分时电价政策（原件与抽取规则） | 江苏省发展和改革委员会政策文件（苏发改价格发〔2025〕426 号，2025-04-28 印发） | 公开政府文件，按原文引用 | `fixtures/packs/tariff/sources/js-2025-426.pdf`、`fixtures/packs/tariff/jiangsu_2025_426.yaml` |

基于上述数据生成的图表、指标与分析结论属于派生结果，不代表原数据提供方的立场或认证。

## 引用但未随仓库分发的第三方数据

| 内容 | 来源 | 许可与使用说明 |
| ----- | ----- | ----- |
| BTS / DIEF_BTS | [cruiseresearchgroup/DIEF_BTS](https://github.com/cruiseresearchgroup/DIEF_BTS)，固定提交 `ad1f0d4` 的 `Site_B.ttl` | 代码采用 MIT；数据使用许可以上游为准。本仓库仅保留评测结果，不分发原始数据 |
| plastering | [plastering/plastering](https://github.com/plastering/plastering) | MIT；上游公开示例为合成数据，本仓库按合成数据标注引用 |
| Brick 1.2.1 / 1.4 | [BrickSchema/Brick](https://github.com/BrickSchema/Brick) | BSD-3-Clause；用于本体与版本对齐参考，未分发全文 |
| 其他对照数据（LBNL FDD、电梯门数据等） | 各上游项目 | 仅作研究对照，未随仓库分发 |

## 开源组件

以下仅列出直接依赖，传递依赖以各自发布的许可证为准；所有组件均通过包管理器安装，本仓库不分发其源码。

### Python 运行时依赖

| 组件 | 许可 | 组件 | 许可 |
| ----- | ----- | ----- | ----- |
| pydantic | MIT | PyYAML | MIT |
| tzdata | Apache-2.0 | starlette | BSD-3-Clause |
| uvicorn | BSD-3-Clause | fastmcp | Apache-2.0 |
| pyomo | BSD-3-Clause | highspy | MIT |
| pyoxigraph | MIT OR Apache-2.0 | simpy | MIT |
| numpy | BSD-3-Clause（含 0BSD / MIT / Zlib / CC0-1.0 部分） | duckdb | MIT |
| pyarrow | Apache-2.0 |  |  |

### 前端与构建依赖

| 组件 | 许可 | 组件 | 许可 |
| ----- | ----- | ----- | ----- |
| react / react-dom | MIT | vite | MIT |
| typescript | Apache-2.0 | echarts | Apache-2.0 |
| @antv/g6 | MIT | lucide-react | ISC |
| motion | MIT | zustand | MIT |
| tailwindcss / @tailwindcss/vite | MIT | tailwind-merge | MIT |
| clsx | MIT | vitest / jsdom | MIT |
| vite-plugin-singlefile | MIT | json-schema-to-typescript | MIT |

## 图标、截图与商标

* README 中的技术标识采用 [Simple Icons](https://simpleicons.org/) 矢量路径（CC0 1.0）；各品牌名称与图形商标归各自所有者，本项目仅用于说明技术栈与来源。

* 徽章由 [shields.io](https://shields.io/) 生成。

* 界面截图、架构图与流程图均为本项目自制，未使用第三方受版权保护素材。

## 免责与更正

* 本仓库的仿真结果、回放轨迹与评测指标仅用于技术研究与功能展示，不用于真实设备控制，也不构成对任何设备或工业系统的操作建议。

* 若上述署名、许可或链接存在疏漏，欢迎提交 Issue 或联系维护者更正。