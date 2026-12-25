# 深澳珠中 12.27–12.29 旅行指南 · 瑞士风交互网页

深圳 → 中国澳门（搭船）→ 珠海 → 中山 → 深圳，3 天 2 晚。

## 交付内容

- `index.html`：单页瑞士风交互网页（SWISS EDITION V5，纯白底 / 黑色骨架线 / 国际橙 `#FF4D00`）
- `images/`：39 张 3:2 900×600 WebP 景点轮播图（含新增保利美高梅博物馆、景山公园）
- `audio/`：14 段微软晓晓神经语音景点讲解 MP3（`zh-CN-XiaoxiaoNeural`，网页优先播放，失败回退浏览器语音）
- `sights.json`、`meta.json`、`slots.json`：结构化数据源，供 `xhs-travel-guide` skill 重建

## 交互功能

- 景点详情抽屉：历史文化 3 段 + 1–3 张图片轮播（箭头 / 小方块 / 触摸滑动 / 键盘方向键）+ 醒目语音播报按钮 + 语速切换
- 美食筛选：全部 / 重点 / 早茶 / 正餐 / 晚餐 / 小吃 / 甜品 / 伴手礼
- 景点、美食均支持按距离排序（坐标系 GCJ-02）
- 所有导航按钮统一唤起地图 App 选择器（Apple 地图 / 高德 / 百度 / 复制地址）

## 内容说明与核对边界

- **小红书首位定榜（2026-12-25 重采）**：`fjafhyue` 单账号低速串行采集 6 组「景点攻略 + 美食攻略」共 136 帖 / 1157 条评论，0 错误、未熔断；另一账号 `ezp2jzdf` 因登录态过期未参与轮换。全部选点、重点标记与排序由真实提及与高赞原话决定（榜单见工作区 `shortlist.md`），联网仅核实白名单内差异项的门牌、坐标、营业与展期，网页内不写来源备注。
- **本轮关键变化**：新增保利美高梅博物馆（琉璃艺术展，展期 2026.10.1–2027.3.28，免费）与景山公园（索道/滑道）两处景点；美食新增兰香阁、百乐门粉面店、马庆康南天咖啡室、文记咖啡、金美食、诚咬金煲仔皇、开海海鲜大排档、云初甜品屋、豪益顺德桑拿鸡；益健按网友真实店名更正为「益健美食大广场（拱北岭南路店）」。零提及店家一律取消重点标记，不新增清单外店家。
- **交通与口岸**：招商蛇口邮轮母港公众号 / 粤港快船蛇口—氹仔班次、横琴口岸与拱北口岸官方通关时间；加入新葡京发财车排队避雷与海鲜称重/服务费提醒。
- **天气**：珠海市气象局与墨迹天气短期预报交叉核对；12/27 晴好偏冷，12/28 多云有阳光，12/29 多云偶有零星小雨，出行前 1–2 天复核。
- **景点历史**：澳门历史城区世遗文本（2005 年列入，8 个广场 + 22 处建筑）、保利美高梅博物馆与珠海景山官方资料、珠海与中山官方文旅资料。
- **美食门牌与营业**：各品牌官网、澳门特区旅游局、腾讯地图 POI 与本地媒体公开资料；未核实的营业时间标注「以现场为准」或「以门店公告为准」，未在网页内列来源备注。
- **住宿**：用户未指定具体酒店，网页按「拱北 / 情侣路」「石岐老城」给出区域建议与价位参考，不编造酒店名与门牌。

## 复现方式

使用用户级 skill `xhs-travel-guide`：

```bash
python3 ~/.workbuddy/skills/xhs-travel-guide/scripts/build_site.py \
  --template ~/.workbuddy/skills/xhs-travel-guide/assets/template.html \
  --meta meta.json --slots slots.json --sights sights.json \
  --out index.html --site-dir .
python3 ~/.workbuddy/skills/xhs-travel-guide/scripts/gen_tts.py \
  --html index.html --out-dir audio
python3 ~/.workbuddy/skills/xhs-travel-guide/scripts/gh_pages_push.py \
  --repo auchiu0627-cloud/GBA-3city-trip --dir . --message "update: ..." --wait-pages
```
