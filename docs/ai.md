# AI 功能索引

MatPlot 的四个编辑器共用一个入口 `index.html`。打开地址末尾的 `#steps`、`#barrier`、`#dos` 或 `#cohp` 可直接进入对应工具。NEB 和火山图是规划项。

## 网页操作与代码入口

点击首页工具卡片会新建独立标签。操作编辑器时先进入 `#frames iframe:not([hidden])`，再按界面名称查找控件。同一工具可打开多次。标签支持拖动排序、双击或右键改名、中键关闭。四种工具均支持导出 PNG、SVG 和 CSV。

读取单文件网页时，可展开首页的“AI 教程”，通过“AI 功能索引”链接（`a#guide-ai`）读取本文件。开发目录的 `src/catalog.json` 定义工具名、地址片段和 Pier 文件匹配规则。`tools/home.js` 将各编辑器嵌入带有 `tool-documents` 标识的 JSON，`src/tabs.js` 按需将其装入 iframe 的 srcdoc。以下源码路径相对于开发目录。

## 台阶图

通过“体系与状态 → 粘贴”导入状态名、E、Gcorr，支持横表、纵表与省略 E、Gcorr 行名的三行表。在“小分子参考”录入能量。已有工程可以打开或拖入 JSON。要保留状态、连接和排版，保存为 JSON；CSV 用于导出数值。

状态自由能由 E、Gcorr、额外修正以及各小分子自由能乘以对应系数相加，再减去体系归零参照的同类总能。默认首态归零。自动配平另有起点，默认首个可识别的吸附态，沿反应连接传递参考项。H 按 ½H₂、O 按 H₂O − H₂ 配平。例如 *NH₃ → *NH₂ 时，后态加 ½H₂。缺少净参考项能量时应补全对应小分子。

可叠加多个体系、分支、占位态与过渡态。卡片模式编辑连接，反应路径面板检查分支。外加电势以 V vs RHE 输入，在“电子转移”中核对各步的带符号电子数。体系可拖动排序并同步图例，台阶和文字可多选移动，文字支持角标、局部样式和显示开关。工程有撤销、重做及恢复缓存。

计算与数据模型在 `src/core.js`。查表格导入用 `parsePaste`，查参考项用 `inferSystemTerms`，查能量和电势用 `energy` 与 `electronNetwork`。卡片交互在 `src/cards.js`，编辑和绘图在 `src/app.js`。

## Slow Growth

“读取本地目录”识别 `REPORT`、编号分段和 gzip 压缩文件，按段匹配 `ICONST`、`POSCAR`、`INCAR`。每段列表同时展示已读步数与可用的 NSW。追加、排序或刷新后重新积分。CSV 至少需要坐标列 `xi` 和原始导数 `dA_dxi_raw` 或自由能 `A_eV`。

REPORT 的 `cc>` 给出受驱动坐标，`b_m>` 提供约束力数据。程序沿采样顺序对原始导数做梯形积分。导入已有自由能时沿用相邻表值之差。“导数曲线平滑（步）”设置相邻采样步的移动平均窗口，1 表示原始导数。积分始终使用原始导数或导入的自由能表值。可选择首步、末步或指定坐标为零点，横轴升降序独立控制。势垒标注是曲线最高点相对所选零点的值，可查看对应帧。

目录与 CSV 读取见 `src/slow-growth/input.js`，元数据、REPORT 解析、积分和拼段规则见 `src/slow-growth/core.js` 的 `metadata`、`parse`、`profile`，绘图与导出见同目录的 `app.js`。遇到重叠或缺口，可让用户选择裁剪或跨缺口连接。

## DOS

`DOSCAR` 读取总 DOS 段并减去文件中的费米能。PDOS 来自带 Energy 表头、能量严格递增的空白分隔 `.dat` 表。例如 `Energy p_UP p_DW` 可生成一条带双自旋的 p 投影。POSCAR 可辅助将原子编号映射到元素。已知原子数的项目支持每原子归一化。

用户可选择投影、合计或分开自旋、镜像向下自旋、逐线设置实线或虚线。对于 .dat，能量平移和原始向下自旋列的符号约定在“数据约定”中设置。解析和曲线构造见 `src/dos/core.js` 的 `dataset`、`curves`，文件筛选与读取见同目录的 `app.js`。

## COHP

`COHPCAR.lobster` 提供按能量排列的 COHP 和累计 ICOHP 列，支持选键、轨道分解项、自旋合计或分开、符号取反、逐线线型与能量轴朝向。切换类型会更新图标题。

键列表展示 −ICOHP(EF)。优先匹配 `ICOHPLIST.lobster` 的占据态积分；没有匹配项时在 COHPCAR 的零能量处取值或线性插值。双自旋数据合计两通道。查文件解析和列索引用 `src/cohp/core.js`，查键摘要用 `src/cohp/app.js` 的 `bondData`。

## 共用设置与远程目录

DOS 与 COHP 的能量范围、选线、图形样式、撤销和导出共用 `src/spectra.js`。CSV 对相同能量网格按列导出，不同网格按曲线逐行导出。Slow Growth、DOS 和 COHP 的画布尺寸、缩放及文字角标工具见 `src/plot-tools.js`。

Pier 可打开这三个目录型工具。刷新通过 `connectPierSource` 注册的目录读取流程请求新快照，再按需读取所选目录中的数据。台阶图通过 JSON 或表格导入。Pier 接口的请求路径和生命周期见开发目录的 `Pier对接.md`。
