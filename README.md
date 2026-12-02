# 鹈鹕骑行记 · Pelican on a Bike

一只戴头盔的白鹈鹕，骑着复古单车穿越北美的十个地方：海岸、平原、霓虹、极光、江南水乡、秋日山路、沙漠、雨林、海底隧道和曼哈顿。画面、音效与配乐全部在浏览器里实时生成。

- 在线体验：https://huiyu08589366-gif.github.io/huiyu-pelican/
- 技术：Three.js（WebGL）、Web Audio，无外部图片与音频素材

## 操作
- ↑ / ↓ 加减速，← / → 转向，1–9、0 切换场景
- N 世界地图，K 截图，C 切换镜头，? 查看全部按键
- 游戏模式：A / D 换道，W / 空格 跳跃，Shift 冲刺

## 本地运行
需要通过网址访问（直接双击 index.html 会是空白）：

```bash
python3 -m http.server 8000
# 然后打开 http://localhost:8000
```

## What's new (Dec 2026)
- 31 ride scenes: Golden Gate, Yosemite, Grand Canyon, White Sands, Kansas wheat, Badlands, Yellowstone, Lake Louise, Denali, Arctic Circle, Great Lakes, Niagara, Old Québec, Great Smoky Mountains, Mississippi River, Everglades, Cape Canaveral, Hawaiʻi Volcanoes, Teotihuacan, Chichén Itzá, Panama Canal and more
- English / 中文 toggle (top-right toolbar); defaults to the browser language
- The map now covers South America as a developer-mode sandbox you can design yourself
- The tour follows a geographic route; boost tops out at 80 km/h
- Adaptive quality: resolution and effects drop automatically on slower devices

## 最近更新（2026 年 12 月）
- 场景增至 31 个：金门大桥、优胜美地、大峡谷、白沙、堪萨斯麦田、恶地、黄石、路易斯湖、迪纳利、北极圈、五大湖、尼亚加拉、魁北克古城、大雾山、密西西比河、大沼泽地、卡纳维拉尔角、夏威夷火山、特奥蒂瓦坎、奇琴伊察、巴拿马运河等
- 右上角可切换中文 / English，默认跟随浏览器语言
- 地图加入南美洲，作为开发者模式的沙盒供用户自行设计
- 旅程按地理顺序串联；游戏冲刺最高 80 km/h
- 自适应画质：设备较慢时自动降低分辨率与特效
