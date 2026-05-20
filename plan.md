# 增量游戏制作计划(Plan)

> 类型:经典点击挂机(Cookie Clicker 式) · 风格:3D 简约 · 平台:PC(Steam / itch.io) · 引擎:Unity 6.3 LTS

---

## 0. 项目定位与原型决策

### 0.1 核心循环(Core Loop)
1. **点击主体** → 获得基础货币(暂命名 `Spark`)
2. 用 Spark **购买生产者**(Generator),生产者每秒自动产出 Spark
3. Spark 积累到阈值 → **购买升级**(Upgrade),倍率提升点击/生产者效率
4. 达到里程碑 → 解锁新生产者 / 新机制(如临时 Buff、小游戏)
5. 进入瓶颈 → **转生(Prestige)**,清空进度换取永久加成货币 `Ember`,加速下一轮

### 0.2 数值骨架(开工前定下)
- 生产者数量:**8~12 个**(参考 Cookie Clicker 后期再扩)
- 单个生产者成本递增系数:`1.15`(行业默认)
- 生产者基础产出:第 n 个 = `0.1 * 1.15^n * scaling`,可在 Excel 试算
- 转生公式:`Ember = floor(sqrt(totalSpark / 1e12))`(Cookie Clicker 风格)
- 目标节奏:第一次转生 ≈ 2~4 小时(短时游戏),完整通关 ≈ 30~50 小时

### 0.3 关键差异化(必须想清楚一项)
> 纯 Cookie Clicker 复刻没人玩。从下面挑 1 个作为卖点:
- **主题独特**:例如"宇宙锻造炉"、"塞博朋克数据流"、"中世纪炼金术"
- **可视化反馈**:3D 场景随进度生长(空地 → 工厂 → 巨型机械)
- **小游戏穿插**:每 N 次点击触发 30 秒 mini 玩法
- **叙事碎片**:每个里程碑解锁一段剧情文本

**行动**:在 `docs/concept.md` 写 1 页 pitch,定主题、卖点、参考截图。

---

## 1. 前期准备(Day 1~2)

### 1.1 工具安装
- [ ] Unity Hub + Unity **6.3 LTS**(URP 模板)
- [ ] Rider 或 VS Code + Unity 扩展
- [ ] Git(已完成)+ Git LFS(用于 3D 模型/音频)
  ```bash
  git lfs install
  git lfs track "*.fbx" "*.png" "*.wav" "*.mp3"
  ```
- [ ] Excel / Google Sheets / [AnyDice](https://anydice.com/) 做数值表

### 1.2 项目骨架
- [ ] Unity 新建 3D(URP)项目至 `D:\game\IdleSpark`(暂名)
- [ ] 安装包(Package Manager):
  - Input System
  - TextMeshPro(默认)
  - Cinemachine(镜头)
  - Addressables(资源管理)
  - UI Toolkit(已内置)
- [ ] 文件夹规范:
  ```
  Assets/
    _Project/
      Art/ Audio/ Data/ Prefabs/ Scenes/ Scripts/ UI/
    ThirdParty/
  ```

### 1.3 参考调研(花半天)
- 玩 1~2 小时 **Cookie Clicker**(网页免费)记录:何时无聊、何时上头
- 玩 30 分钟 **Antimatter Dimensions**(免费)看转生设计
- 玩 30 分钟 **Realm Grinder** 看分支选择
- 看 [GDC: Designing Cookie Clicker](https://www.youtube.com/results?search_query=cookie+clicker+gdc)
- 浏览 [r/incremental_games](https://www.reddit.com/r/incremental_games/) 周榜

---

## 2. 资源获取地图(知道每样东西去哪找)

### 2.1 3D 模型(简约/低多边)
| 来源 | 协议 | 适合 |
|---|---|---|
| [Kenney.nl](https://kenney.nl/assets) | CC0 免费 | **首选**,几百套低多边可商用 |
| [Quaternius](https://quaternius.com/) | CC0 | 风格统一的低多边集合 |
| [Poly Pizza](https://poly.pizza/) | CC-BY/CC0 | Google Poly 继承者,搜索方便 |
| [Sketchfab](https://sketchfab.com/) 过滤 Downloadable + CC0 | 各种 | 高质量但需筛选 |
| Unity Asset Store(过滤 Free) | EULA | 整套美术包 |
| [Synty Studios](https://syntystore.com/) POLYGON Starter | 付费(常 $0~30) | 风格化全套首选 |
| **Blender 自建** | 自有 | 学一周 Blender 能产出基础几何体足够 |

### 2.2 UI 资源
- [Kenney UI Pack](https://kenney.nl/assets/ui-pack)(CC0)
- [Game-icons.net](https://game-icons.net/)(CC-BY 3.0)4000+ 单色图标,正好用于升级图标
- 字体:[Google Fonts](https://fonts.google.com/) 选 SIL OFL 协议,推荐 `Inter`、`Rubik`、`Press Start 2P`(像素感)
- 调色板:[Coolors.co](https://coolors.co/) 或 [Lospec](https://lospec.com/palette-list)

### 2.3 音效与音乐
| 来源 | 协议 |
|---|---|
| [Freesound.org](https://freesound.org/) | CC0/CC-BY 混合,需筛选 |
| [Kenney Audio](https://kenney.nl/assets/category:Audio) | CC0 |
| [Pixabay Music](https://pixabay.com/music/) | 免费可商用 |
| [Incompetech](https://incompetech.com/) (Kevin MacLeod) | CC-BY,需署名 |
| [Sonniss GDC bundles](https://sonniss.com/gameaudiogdc) | 每年免费几十 GB 可商用音效库 |
| 自制点击音 | [sfxr / jsfxr](https://sfxr.me/) 在线生成 |

### 2.4 Shader / VFX
- URP 自带 ShaderGraph
- [Unity VFX Graph](https://unity.com/visual-effect-graph) 做粒子(适合转生爆炸)
- [Kenney Particle Pack](https://kenney.nl/assets/particle-pack)
- 风格参考:Low-poly + 平面着色(关掉法线插值)

### 2.5 法律安全垫
- 资源全部记到 `docs/CREDITS.md`,列来源 URL + 协议
- 发布时附带 `THIRD_PARTY_LICENSES.txt`

---

## 3. 数值与配置设计(Day 3,先于编码)

### 3.1 用 Excel/Sheets 建表
开 4 个 sheet:
- **Generators**: id, name, baseCost, baseProduction, costGrowth(1.15), unlockAt
- **Upgrades**: id, name, cost, effectType(click_mult / gen_mult / global_mult), effectValue, requires
- **Milestones**: 触发条件(总产出 / 持有数量),奖励
- **Prestige**: Ember 获取曲线,Ember 加成项

### 3.2 验证节奏
- 写公式模拟前 1 小时游玩(每秒推演),画出"累计 Spark"曲线
- 目标:**前 10 分钟解锁前 3 个生产者**,**前 1 小时不出现 30 秒以上无操作**
- 导出为 CSV → 后续做成 Unity ScriptableObject

### 3.3 配置落地(Unity 端)
- `GeneratorConfig : ScriptableObject` 字段对应 Excel 列
- 写 Editor 工具:CSV → 批量生成 SO 资产(`AssetDatabase.CreateAsset`)
- 参考 skill: `unity:unity-data-driven`

---

## 4. 编码阶段(Day 4~14,纯逻辑可玩 demo)

> 严格遵守:**先无美术跑通核心循环,再美化**。

### 4.1 系统拆解
```
GameCore (plain C#)
├── CurrencyService (Spark, Ember)
├── GeneratorService (持有数量、产出 tick)
├── UpgradeService (购买、效果聚合)
├── ClickService (点击产出计算)
├── PrestigeService (转生公式)
└── SaveService (JSON 序列化到 PlayerPrefs / 文件)

UnityLayer (MonoBehaviour)
├── GameBootstrapper (启动顺序)
├── TickDriver (1 秒主循环 + 离线追赶)
├── UIController (UI Toolkit 绑定)
└── VFXController (购买/转生特效)
```

### 4.2 实施顺序(TDD)
1. **CurrencyService** + 单元测试(EditMode)
2. **GeneratorService**:加载 SO,持有计数,购买价格 = `baseCost * growth^owned`
3. **TickDriver**:固定 1s 周期,累加产出
4. **ClickService**:单击 = `1 * clickMultiplier`
5. **UpgradeService**:效果叠加(乘法栈)
6. **SaveService**:序列化整个 GameState,启动时反序列化
7. **离线收益**:保存退出时间戳,启动时按秒数补发(封顶 8 小时,体验更佳)
8. **PrestigeService**:计算 Ember,清空,应用永久加成

### 4.3 UI(UI Toolkit)
- **HUD**:Spark 数字(带千进位 K/M/B/T/aa/ab...)、每秒产出、点击按钮
- **生产者列表**:ListView,每行显示数量、产出、买 1/10/100/Max 按钮
- **升级商店**:网格,图标灰显未解锁
- **转生界面**:确认弹窗 + Ember 预览
- **设置**:音量、保存/重置、credits
- 参考 skill: `unity:unity-ui-patterns`

### 4.4 大数处理
- C# `double` 撑到 1e308,够用前期
- 超过后引入 [BreakInfinity.cs](https://github.com/Razenpok/BreakInfinity.cs)(MIT)
- 显示工具:写 `BigNumberFormatter`,自动 K/M/B/T、aa~zz、科学计数

---

## 5. 3D 场景与视觉反馈(Day 15~20)

> 简约 3D 的诀窍:**形体简单 + 颜色克制 + 一束好光**。

### 5.1 场景设计
- 中心放主点击对象(例如"能量核心"球体),Cinemachine 围绕慢转
- 周围环形布置生产者(每解锁一个,从地下"升起"动画)
- 远景:渐变天空盒(URP Skybox)、几何山脉剪影
- 转生触发:相机拉远 → 全屏粒子白光 → 场景重建

### 5.2 资源决策(按优先级)
1. **首选 Kenney + Quaternius**:免费 CC0,无授权风险
2. **不够再去 Synty Starter** 单买
3. 自建只做"核心球"这种独特物体

### 5.3 灯光与后处理
- URP + Forward+ 渲染
- 1 个方向光 + 环境光 + 主体上方点光(打点击物体)
- Volume:Bloom(适度)、Color Grading(轻微)、Vignette
- 参考 skill: `unity:unity-lighting-vfx`

### 5.4 反馈"汁水"(Juice)
- 点击:数字飘字 + 物体轻微缩放(0.95→1.05,0.1s)+ 微粒子
- 购买:物体落地震动(DOTween 或自写 tween)+ 音效
- 里程碑:全屏闪光 + 烟花 VFX
- 转生:慢动作 + 屏幕扭曲 shader + 强混响音效
- 参考 skill: `unity:unity-ui-patterns`(juice 章节)

---

## 6. 存档与离线收益(Day 21)

- JSON + Base64(防小白改档,不防大佬,够用)
- 路径:`Application.persistentDataPath/save.dat`
- **每 30 秒**自动存 + **OnApplicationQuit / Pause** 存 + 转生前强制存
- 版本号字段,迁移函数 `Migrate(v1→v2)`
- 离线:`offlineSeconds = min(now - lastSave, 8h)`,弹窗"你离开期间获得 X"
- 参考 skill: `unity:unity-save-system`

---

## 7. 打磨阶段(Day 22~30)

- [ ] 成就系统(30+ 条,提供长期目标)
- [ ] 统计面板(总点击、总产出、转生次数)
- [ ] 设置:数字格式切换(科学/缩写)、动画开关(低端机)
- [ ] 教程:首次进入弹 3 步引导
- [ ] 平衡性二轮:邀请 3~5 个朋友各玩 1 小时,记录卡点
- [ ] 性能:Profiler 检查 GC,UI 字符串用 StringBuilder
- [ ] 本地化:至少中英,文本走 `LocalizationPackage`

---

## 8. 发布准备

### 8.1 平台
- **itch.io 先行**:无审核,获取反馈
- **Steam 后跟**:$100 Steam Direct 费用,准备
  - 商店页:截图 5+、GIF 3+、Trailer 30~60s
  - Capsule 图(三种尺寸)
  - 标签:Idle, Clicker, Casual, Singleplayer

### 8.2 构建
- Win64 IL2CPP Release
- 测试纯净系统首次启动
- 安装包用 [Inno Setup](https://jrsoftware.org/isinfo.php)(免费)

### 8.3 营销低成本路线
- 发 [r/incremental_games](https://www.reddit.com/r/incremental_games/) 的 Feedback Friday
- TikTok / B 站短视频:"我做了个 X 主题挂机游戏"
- IndieDB / itch.io devlog 周更

---

## 9. 里程碑节点(自检 Checklist)

| 节点 | 标志 | 截止 |
|---|---|---|
| M1 | 命令行能跑核心循环(无 UI) | Day 7 |
| M2 | UI 可玩,1 小时不无聊 | Day 14 |
| M3 | 3D 场景接入,有 juice | Day 20 |
| M4 | 转生 + 离线 + 存档完整 | Day 25 |
| M5 | 内部测试通过,可发 itch.io | Day 30 |
| M6 | Steam 上架 | Day 60 |

---

## 10. 风险与对策

| 风险 | 对策 |
|---|---|
| 数值崩盘(后期一秒过万亿,前期 1 小时不动) | 用 Excel 先验证,留 magic number 在 SO 里调 |
| 一个人做 3D 太慢 | 严格只用现成 CC0 资源,自建仅限"核心球" |
| 内容枯竭 | 借鉴 Realm Grinder 分支系统,转生后选派系 |
| 玩家流失 | 强反馈 + 离线收益 + 成就提示 |
| 抄袭嫌疑 | 主题原创、UI 自绘、数值曲线自调 |

---

## 附:第一周每日动作

| Day | 任务 |
|---|---|
| 1 | 写 concept.md;装环境;git/lfs |
| 2 | 玩参考游戏 2h;Excel 建生产者表 |
| 3 | 数值模拟前 1 小时曲线;ScriptableObject 定义 |
| 4 | CurrencyService + 测试 |
| 5 | GeneratorService + TickDriver |
| 6 | ClickService + 简陋 IMGUI 调试 UI |
| 7 | UpgradeService + 第一版存档 → **M1** |

---

**开工口诀**:**先逻辑,后美术;先 CSV,后 SO;先 itch,后 Steam。**
