# 深澳珠中 12.27–12.29 旅行指南 · 瑞士风交互网页

深圳 → 中国澳门（搭船）→ 珠海 → 中山 → 深圳，3 天 2 晚。

## 交付内容

- `index.html`：单页瑞士风交互网页（SWISS EDITION V5，纯白底 / 黑色骨架线 / 国际橙 `#FF4D00`）
- `images/`：35 张 3:2 900×600 WebP 景点轮播图（约 1.9MB）
- `audio/`：12 段微软晓晓神经语音景点讲解 MP3（`zh-CN-XiaoxiaoNeural`，网页优先播放，失败回退浏览器语音）
- `sights.json`、`meta.json`、`slots.json`：结构化数据源，供 `xhs-travel-guide` skill 重建

## 交互功能

- 景点详情抽屉：历史文化 3 段 + 1–3 张图片轮播（箭头 / 小方块 / 触摸滑动 / 键盘方向键）+ 醒目语音播报按钮 + 语速切换
- 美食筛选：全部 / 重点 / 正餐 / 晚餐 / 小吃 / 甜品 / 伴手礼
- 景点、美食均支持按距离排序（坐标系 GCJ-02）
- 所有导航按钮统一唤起地图 App 选择器（Apple 地图 / 高德 / 百度 / 复制地址）

## 内容说明与核对边界

- 小红书语料：本轮采集到 64 帖 / 1331 条评论后触发平台安全限制，已停止采集并严格串行低速化；离线汇总高频提及（发财车 23、过关 16、大三巴 12、蛋挞 9、牛杂 9、官也街 5、猪扒包 5、日月贝 5、安德鲁 4、威尼斯人 4 等）用于确定景点与美食清单。
- 交通与口岸：招商蛇口邮轮母港公众号 / 粤港快船蛇口—氹仔班次、横琴口岸与拱北口岸官方通关时间。
- 天气：中国天气网与墨迹天气交叉核对；8–15 天客观预报与短期预报存在明显偏差，网页采用短期预报口径并提示出行前复核。
- 景点历史：澳门历史城区世遗文本（2005 年列入，8 个广场 + 22 处建筑）、珠海与中山官方文旅资料。
- 美食门牌与营业：各品牌官网、澳门黄页、腾讯地图 POI 与本地媒体公开资料；未核实的营业时间标注「以现场为准」，未在网页内列来源备注。
- 住宿：用户未指定具体酒店，网页按「拱北 / 情侣路」「石岐老城」给出区域建议与价位参考，不编造酒店名与门牌。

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
