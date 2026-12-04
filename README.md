# 鹈鹕骑行记 · Pelican on a Bike

一只戴头盔的白鹈鹕，骑着复古单车穿越北美的三十七个地方：从海岸、平原、霓虹都市到红杉林、纪念碑谷的银河夜空。画面、音效与配乐全部在浏览器里实时生成。

- 在线体验：https://huiyu08589366-gif.github.io/huiyu-pelican/
- 技术：Three.js（WebGL）、Web Audio，无外部图片与音频素材

## 操作
- ↑ / ↓ 加减速，← / → 转向，J 跳跃，1–9、0 切换场景
- 飞行时 W / S 爬升俯冲，← / → 左右平移
- T 切换时段（清晨 / 正午 / 黄昏 / 夜晚 / 昼夜循环）
- N 世界地图，K 截图，C 切换镜头，? 查看全部按键
- 游戏模式：A / D 换道，W / 空格 跳跃，Shift 冲刺

## 本地运行
需要通过网址访问（直接双击 index.html 会是空白）：

```bash
python3 -m http.server 8000
# 然后打开 http://localhost:8000
```

## 时段、光感与座驾特效
- 时段切换：设置面板「时段」或按 T —— 随场景 / 清晨 / 正午 / 黄昏 / 夜晚 / 昼夜循环（约 4 分钟一轮）；太阳沿弧线升落，夜里换成月光、星空和银河，车灯自动打开
- 自动光感：每 0.35 秒取一次画面亮度，先记下场景本来的明暗，再往最佳曝光微调，镜头转向太阳等变化时实时跟随；可在面板里关闭
- 座驾特效：自行车彩虹光带、滑板车青色光带、汽车和摩托的红色尾灯拖影与尾烟（夜里更亮）、皮划艇 V 形航迹、飞机翼尖凝结尾迹；面板里可开关
- 路线新增「平坦路面」（保留弯道、去掉起伏）和「水平直道」（完全平直）
- 天空动态：太阳周围缓慢转动的光芒、太阳在身后时偶尔出现的彩虹、夜里的流星；地平线加入雾霭过渡，天空与远景衔接更自然

## 飞行、跳跃与动态天空
- 低空飞行 / 高空俯瞰改用广角跟拍，鹈鹕始终在画面中部，镜头缓慢绕飞
- 飞机可三维调位：W / S（或屏幕上的 ▲▼）爬升俯冲 3–90 米，← / →（或 ◀▶）在 ±26 米范围内左右平移
- 所有座驾都能跳跃：J（地面座驾也可按 W）或屏幕上的「跳」；皮划艇跳起会溅水花，飞机改为横滚一周
- 天空加入随时间流动的彩色色调和缓慢飘移的卷云，银河里的星星会闪烁；设备较慢时自适应画质会先关掉卷云

## 新场景与天空（2026 年 12 月 · 第二批）
- 新增 6 个场景，城市与自然各半，共 37 个：
  - 🗼 **西雅图**（暮色）：隔艾略特湾看天际线、太空针塔、摩天轮与港口吊机；粉色雷尼尔雪山旁升起满月，湾里有虎鲸、海豹、渡轮
  - 🌸 **华盛顿樱花**（日出）：潮汐湖畔的染井吉野樱、花瓣飘落，杰斐逊纪念堂、华盛顿纪念碑与国会大厦穹顶，脚踏船、野鸭和加拿大雁
  - 🌴 **迈阿密南滩**（蓝调时刻）：粉、薄荷、柠檬色装饰艺术酒店与霓虹招牌、复古敞篷车、椰子树、彩色救生员塔，晚霞上一弯新月
  - 🌌 **纪念碑谷**（天文暮光）：红砂岩"手套"孤峰剪影、银河拱起、流星、纳瓦霍泥盖木屋与营火、马群和郊狼
  - 🌲 **红杉海岸**（晨雾）：百米红杉、林冠光束、剑蕨与苔藓倒木、罗斯福马鹿、香蕉蛞蝓
  - ⛰️ **大提顿**（日出）：被朝阳染成粉金色的锯齿群峰与西沉的残月、摩门街老谷仓、金色白杨林、野牛、驼鹿、叉角羚
- 天空升级：带圆缺和月海纹理的月亮、银河、地平线余晖、彩色星星；原有夜景（霓虹夜城、雪原极光）也自动换上月亮
- 流畅度：新场景合并材质与远处树林以减少绘制调用；画质自适应新增"阴影 4096→2048"和"阴影隔帧更新"两档，先降阴影再降分辨率

## What's new (Dec 2026)
- 6 more scenes (37 in total): Seattle at dusk, Washington cherry blossoms at sunrise, Miami South Beach at blue hour, Monument Valley under the Milky Way, the Redwood Coast in morning fog, and Grand Teton alpenglow
- Sky upgrade: a moon with phases and maria, the Milky Way, horizon afterglow and coloured stars
- Smoother HD: shared materials and merged distant groves in the new scenes; adaptive quality now lowers shadow resolution and shadow update rate before dropping resolution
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
