## 解像度エビデンス（Quest 3 画面画素 vs ASS Focus タイル）



\### 一次ソースと算出式

\- \*\*Quest 3 パネル仕様（Meta 公式）\*\*：片目 `2064 × 2208 px`、中央公称 \*\*25 PPD\*\*。

\- \*\*Quest 3 実測投影（HMD Geometry Database `hmdq`、`risa2000.github.io/hmdgdb/`、Native + R72 左目 Raw LRBT）\*\*：

&#x20; - `left = -1.376382`（$-54.00^\\circ$）、`right = +0.839100`（$+40.00^\\circ$）→ $\\Delta t\_H = 2.215482$（片目 $94.00^\\circ$ / 両目 $108.00^\\circ$）

&#x20; - `bottom = -1.428148`（$-54.27^\\circ$）、`top = +0.965689`（$+43.98^\\circ$）→ $\\Delta t\_V = 2.393837$（$98.25^\\circ$）

&#x20; - 視線直交面（距離 $d$）での 1 ピクセル幅：

&#x20;   $$s\_x = \\frac{2.215482 \\, d}{W}, \\quad s\_y = \\frac{2.393837 \\, d}{H}$$

&#x20; - 光学パネル中央 25 PPD の 1 物理画素幅：

&#x20;   $$s\_{\\text{25PPD}} = \\frac{\\pi \\, d}{180 \\times 25} = 0.000698 \\, d$$

&#x20; - 参考（デスクトップ、対称 $\\text{VFOV}=60^\\circ$ 近似）：

&#x20;   $$s\_{\\text{px}} = \\frac{2 \\, d \\, \\tan(\\text{VFOV}/2)}{H}$$

\- \*\*ASS Focus タイル（既定 `BodyGazeAtlas`・スケール 1.0）\*\*：

&#x20; - \[AvatarShadowDefaults.cs](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/AvatarShadowDefaults.cs) 14–32 行：`1024 px`、`minHalf = 0.06 m`、`distScale = 0.4`、`maxHalf = 0.50 m`（追従距離域 $d \\in \[0.15\\text{ m}, 1.25\\text{ m}]$）。

&#x20; - \[RenderTargetPlanner.cs](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/RenderTargetPlanner.cs) 305–313, 439–453 行および \[ShadowGenerationSettings.cs](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/ShadowGenerationSettings.cs) 35–36 行：Focus 優先度 20 のため予約行と非干渉の厳密な `1024 × 1024`（`GazeOnly` 単一タイルのみ `1024 × 1023`）。

&#x20; - \[CopyBoneHistory.shader](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/Shader/BonePositionOutput/CopyBoneHistory.shader) 742, 817–828 行：表面距離 $d = \\text{gazeSurfT}$、単一部位正対（`spreadLS = 0`）で `rawHalf = clamp(0.4 d, 0.06, 0.50)`、`stepPos = 2 \* log2(rawHalf / 0.06)`、`snappedStep = round(stepPos)`（ヒステリシス `|stepPos - prevStep| < 0.65`）、$r = 0.06 \\cdot 2^{k/2}$、$s\_{\\text{tx}} = 2r / 1024$。

&#x20; - 一般係数（1024px）：理想 \*\*$0.000781 \\, d$\*\*、`round` 帯（$2^{\\pm 0.25}$）\*\*$0.000657 \\, d \\sim 0.000929 \\, d$\*\*、ヒステリシス全幅（$2^{\\pm 0.325}$）\*\*$0.000624 \\, d \\sim 0.000979 \\, d$\*\*。

&#x20; - 2048px 時は各値 1/2（理想 $0.000391 \\, d$、ヒステリシス上限 $0.000489 \\, d$ → 25 PPD 比 \*\*0.70×\*\* で全域上回る）。



\### 比較表（Quest 3 主表＋デスクトップ参考、`spreadLS = 0`）



| 対象（片目 $W \\times H$） | 係数（水平×垂直） | $d = 50\\text{ cm}$ | $d = 30\\text{ cm}$ | $d = 15\\text{ cm}$ | Focus 1024px 比（理想 / ヒステリシス上限） |

| --- | --- | --- | --- | --- | --- |

| \*\*Focus 1024px（`round` / ヒステリシス）\*\* | $0.000781 d$ 基準 | \*\*0.331\*\*（〜0.469）mm | \*\*0.234 mm\*\* | \*\*0.117 mm\*\* | — |

| Quest 3 パネル等倍 / Link 1.0x（`2064×2208`） | $0.001073 \\times 0.001084 d$ | 0.537×0.542 mm | 0.322×0.325 mm | 0.161×0.163 mm | \*\*0.72× / 0.91×\*\*（常に Focus が細密） |

| Quest 3 `hmdq` 既定 RT（`2064×2240`） | $0.001073 \\times 0.001069 d$ | 0.537×0.534 mm | 0.322×0.321 mm | 0.161×0.160 mm | \*\*0.73× / 0.91×\*\*（常に Focus が細密） |

| Virtual Desktop High（`2496×2592`） | $0.000888 \\times 0.000924 d$ | 0.444×0.462 mm | 0.266×0.277 mm | 0.133×0.139 mm | \*\*0.86× / 1.08×\*\*（同等以上） |

| Virtual Desktop Ultra（`2688×2784`） | $0.000824 \\times 0.000860 d$ | 0.412×0.430 mm | 0.247×0.258 mm | 0.124×0.129 mm | \*\*0.93× / 1.16×\*\*（同等水準） |

| Quest Link Max（`2704×2912`、両目 `5408×2912`） | $0.000819 \\times 0.000822 d$ | 0.410×0.411 mm | 0.246×0.247 mm | 0.123×0.123 mm | \*\*0.95× / 1.19×\*\*（概ね同等） |

| Virtual Desktop Godlike（`3072×3216`） | $0.000721 \\times 0.000744 d$ | 0.361×0.372 mm | 0.216×0.223 mm | 0.108×0.112 mm | \*\*1.07× / 1.34×\*\* |

| Quest 3 光学パネル中央（公称 25 PPD） | $0.000698 d$ | 0.349 mm | 0.209 mm | 0.105 mm | \*\*1.12× / 1.40×\*\*（2048px なら上限 0.70×） |

| 参考: デスクトップ 1080p（`VFOV=60°`） | $0.001069 d$ | 0.535 mm | 0.321 mm | 0.160 mm | 0.73× / 0.92× |

| 参考: デスクトップ 1440p（`VFOV=60°`） | $0.000802 d$ | 0.401 mm | 0.241 mm | 0.120 mm | 0.97× / 1.22× |

| 参考: デスクトップ 4K（`VFOV=60°`） | $0.000535 d$ | 0.267 mm | 0.160 mm | 0.080 mm | 1.46× / 1.83× |



※Focus 1024px の量子化段（$r = 0.06 \\cdot 2^{k/2}$）：$d=15\\text{ cm}$ は `stepPos=0.00` で $k=0$ 固定（$0.117\\text{ mm}$）、$d=30\\text{ cm}$ は `stepPos=2.00` で $k=2$ 固定（$0.234\\text{ mm}$）、$d=50\\text{ cm}$ は `stepPos=3.47` で `round` 時 $k=3$（$0.331\\text{ mm}$）、ヒステリシス保持帯 $k \\in \\{3, 4\\}$（$0.331\\text{〜}0.469\\text{ mm}$）。

※Focus 比の分母は水平・垂直係数の算術平均（25 PPD・デスクトップは単一係数）。1.00× 未満で Focus タイルが画面画素より細密。



\## 4. エビデンス利用時の前提・留保条件



1\. \*\*適用視点\*\*：\[ShadowMapOutput.shader](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/Shader/ShadowMapOutput/ShadowMapOutput.shader) 501–528 行により、`GazeFocus` 追従は \*\*リモート閲覧者視点\*\* および \*\*フォトカメラ撮影時\*\* に限られる。装着者本人の通常視点（`\_ASSIsLocal >= 0.5`・フォトカメラ未使用）は頭部固定フォーカス（半径約 0.20〜0.30 m → 0.39〜0.59 mm/tx 固定）。

2\. \*\*`spreadLS` による広がり\*\*：\[CopyBoneHistory.shader](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/Shader/BonePositionOutput/CopyBoneHistory.shader) 742 行で複数部位を跨ぐ視線では `spreadLS \* 0.85` が加算され、単一部位正対（`spreadLS = 0`）の基準値よりテクセル幅が広がる。

3\. \*\*投影面・入射角\*\*：$s\_{\\text{px}}$ は視線直交面、$s\_{\\text{tx}}$ は光源直交面上の幾何間隔であり、斜め面では各々 $1/\\cos\\theta$ に伸長する。

4\. \*\*フィルタ半径とバイアス\*\*：実効の影鮮明度・密着限界はテクセル間隔に加えて、フィルタ半径（\[ShadowMapFilters.cginc](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/Shader/ShadowMapOutput/ShadowMapFilters.cginc) 274 行の `Soft Filter` 半径 `2.0 tx` / \[AvatarShadowDefaults.cs](../Dev/UnityProject/Assets/AlternativeShadowSystem/Runtime/AvatarShadowDefaults.cs) 86 行の `Smart PCSS v1` 接地 `0.6 tx`）および圧縮誤差バイアス（\[ShadowReceiverSetup.cs](../Dev/UnityProject/Assets/AlternativeShadowSystem/Editor/ShadowReceivers/ShadowReceiverSetup.cs) 159–196 行、0.9〜6.0 mm × `constFloor`）に依存する。

5\. \*\*外部値の典拠\*\*：`2064×2208` / `25 PPD` は Meta 公式、Raw LRBT は HMD Geometry Database（`hmdq`）実測、Virtual Desktop プリセットおよび Quest Link Max（両目 `5408×2912`）はクライアント仕様値であり、アップデートで変動し得る。

