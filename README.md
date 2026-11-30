# githubnow

GitHub Trending 榜单的个人存档仓库，按日 / 周 / 月三个周期自动生成。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `trending/daily/` | 每日榜单 |
| `trending/weekly/` | 每周榜单 |
| `trending/monthly/` | 每月榜单 |
| `trending/index.md` | 榜单索引 |

## 更新方式

本地定时任务负责抓取与渲染，每个周期生成一个独立提交并开 PR，确认内容无误后合并。榜单文件本身只追加不修改，历史版本可以从 git 历史里追溯。

## 说明

榜单内容仅作个人归档与趋势回溯用，不代表任何推荐。
