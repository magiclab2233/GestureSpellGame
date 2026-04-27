# GestureSpellGame — 手势拼词游戏 + 手语识别助手

> **ASL 字母手势识别 → 拼写英文单词 → 趣味学习游戏**
>
> 为听障/视障人士与普通人搭建无障碍沟通桥梁，同时为手语学习者提供寓教于乐的训练工具。

---

## 1. 项目理念

本项目是一个**离线运行**的手势识别系统，基于普通摄像头捕捉手部动作，通过机器学习识别 ASL（美国手语）字母表，进而实现两个核心场景：

- **场景一：手语识别助手** —— 识别手语词汇并即时语音播报，帮助听障人士"被听见"，视障人士通过语音引导独立使用。
- **场景二：手势拼词游戏** —— 将字母识别转化为单词拼写挑战，提供学习模式和计时游戏模式，让手语学习变得有趣。

整个系统无需联网，完全本地运行，保护隐私。

---

## 2. 功能特性

### 2.1 学习模式 (Learning Mode)
- **A-Z 字母循序渐进**：按字母表顺序逐个学习，每字母需连续成功识别 2 次才算掌握
- **参考手势图**：右侧显示当前字母的标准手势图片，并叠加 MediaPipe 手部关键点骨架
- **放置区引导**：画面中央划定识别区域，手在区域内才有效，帮助用户养成标准姿势
- **跳过与冷却**：支持按 `S` 跳过当前字母；成功后进入 1 秒冷却，防止重复误触发
- **语音反馈**：全程 TTS 播报当前字母和进度

### 2.2 游戏模式 (Game Mode)
- **纯计时挑战**：无生命值惩罚，拼错可无限重试，只在倒计时内尽可能多拼对单词
- **四级难度**：Easy / Medium / Hard / Expert，单词长度从 3 字母到 10 字母递增
- **时间评分**：拼得越快得分越高（`Perfect / Great / Slow` 三级评价）
- **连击倍率**：连续正确完成单词可累积连击，最高 ×2 倍分数加成
- **参考图辅助**：左上角实时显示当前目标字母的手势参考图
- **del 删除**：比出 `del` 手势可回退当前单词进度

### 2.3 实时识别 (Recognition)
- **滑动窗口平滑**：连续 10 帧投票 + 置信度阈值，避免语音抖动
- **冷却帧机制**：同一词汇不会重复播报
- **离线语音合成**：pyttsx3 即时朗读识别结果

---

## 3. 技术架构

| 模块 | 技术 | 说明 |
|------|------|------|
| 手部检测 | **MediaPipe HandLandmarker** | 实时提取 21 个手部关键点 (Tasks API 0.10.31+) |
| 特征工程 | **双重归一化** | 手腕为原点 + 手掌大小缩放，消除距离/位置影响 |
| 机器学习 | **Scikit-learn** | Random Forest (自动交叉验证选优)，当前准确率 **~98.4%** |
| 语音合成 | **pyttsx3** | 离线 TTS，线程安全队列设计 |
| 数据增强 | **镜像 + 高斯噪声 + 旋转** | 左右手兼容，小样本条件下提升鲁棒性 |
| 游戏引擎 | **Python 原生** | 状态管理、计分、倒计时、连击倍率 |

### 核心优化点

1. **双重归一化**：不仅平移到手腕原点，还用手腕-中指根部距离做缩放，彻底解决"手离摄像头远近导致坐标 scale 不同"的问题。
2. **镜像增强**：对 x 坐标取反，让模型同时兼容左手和右手用户。
3. **放置区域约束**：游戏/学习时要求手必须在画面中央区域内，减少边缘畸变干扰。
4. **训练集自动回退**：参考图片若检测不到手，自动从 ASL Alphabet Dataset 训练集中寻找替代图。
5. **线程安全 TTS**：`pyttsx3` 的 `runAndWait()` 非线程安全，所有播报通过队列 + `threading.Event` 串行化。

---

## 4. 项目结构

```
sign_language_assistant/
├── README.md                           # 本文件
├── requirements.txt                    # Python 依赖
├── src/
│   ├── game.py                         # 主入口：菜单 + 学习模式 + 游戏模式
│   ├── game_engine.py                  # 游戏引擎（得分/倒计时/连击/进度）
│   ├── word_bank.py                    # 四级难度单词库
│   ├── recognize.py                    # 实时识别 + 语音播报
│   ├── collect_data.py                 # 数据采集（带语音引导）
│   ├── train_model.py                  # KNN/RF 自动训练并保存最优模型
│   ├── process_kaggle_asl.py           # 批量处理 Kaggle ASL 图片数据集
│   ├── config.py                       # 全局配置参数
│   └── utils/
│       ├── feature_extraction.py       # MediaPipe 特征提取 + 关键点绘制
│       └── audio_feedback.py           # 语音播报 + 滑动窗口平滑器
├── data/
│   └── raw/                            # 训练用 CSV 特征数据 (A.csv ~ Z.csv, del.csv, space.csv)
├── models/
│   ├── hand_landmarker.task            # MediaPipe 手部检测模型
│   └── sign_language_model.pkl         # 训练好的分类模型
└── demo_data/
    ├── reference_images/               # A_test.jpg ~ Z_test.jpg（学习/游戏参考图）
    └── generate_demo_data.py           # 生成演示数据
```

---

## 5. 快速开始

### 5.1 环境准备

```bash
# 创建虚拟环境并安装依赖
python -m venv venv
# Windows
.\venv\Scripts\pip install -r requirements.txt
# macOS/Linux
source venv/bin/pip install -r requirements.txt
```

> **依赖**：OpenCV、MediaPipe、scikit-learn、pyttsx3、numpy、pandas、joblib、tqdm

### 5.2 方式一：使用 Kaggle ASL Alphabet 数据集（推荐）

本项目已内置批量处理脚本，可直接将 Kaggle 上的 **ASL Alphabet Dataset**（约 8.7 万张图片，29 类：A-Z + SPACE + DELETE + NOTHING）转换为训练所需的 CSV 格式。

#### ① 下载数据集

访问 [Kaggle - ASL Alphabet Dataset](https://www.kaggle.com/datasets/debashishsau/aslamerican-sign-language-aplhabet-dataset) 下载并解压到项目同级目录：

```
ASL_Alphabet_Dataset/
└── asl_alphabet_train/
    ├── A/
    ├── B/
    ├── ...
    ├── Z/
    ├── SPACE/
    ├── DELETE/
    └── NOTHING/
```

#### ② 批量提取特征

```powershell
$env:PYTHONIOENCODING="utf-8"

# 处理全部图片（约 8.7 万张，需 30~90 分钟）
python src/process_kaggle_asl.py `
    --input-dir "../ASL_Alphabet_Dataset/asl_alphabet_train" `
    --output-dir data/raw

# 或只处理每类前 300 张，快速验证（约 5~10 分钟）
python src/process_kaggle_asl.py `
    --input-dir "../ASL_Alphabet_Dataset/asl_alphabet_train" `
    --output-dir data/raw `
    --max-per-class 300
```

#### ③ 训练并运行

```powershell
# 训练模型（KNN vs RF 自动选优）
python src/train_model.py

# 启动主程序（菜单界面）
python src/game.py
```

### 5.3 方式二：采集自己的手势数据

如果你想扩展自定义词汇（如中文手语词）：

```powershell
# 交互式采集（依次采集 config.py 中定义的标签）
python src/collect_data.py --mode interactive

# 单标签采集
python src/collect_data.py --label 你好 --samples 30

# 训练
python src/train_model.py

# 实时识别
python src/recognize.py
```

---

## 6. 使用指南

### 6.1 主菜单

运行 `python src/game.py` 后进入菜单界面：

| 操作 | 说明 |
|------|------|
| 按 `L` / 点击 **Learning** | 进入学习模式 |
| 按 `G` / 点击 **Game** | 进入游戏模式（选择难度后开始） |
| 按 `Q` / 点击 **Quit** | 退出程序 |

### 6.2 学习模式操作

- 将手放入画面**中央识别区域**（绿色方框）
- 对着右侧 **Reference** 参考图做出对应手势
- 连续成功识别 **2 次** 后该字母标记为已掌握，自动进入下一字母
- 按 `S` 跳过当前字母
- 按 `Q` 返回菜单

### 6.3 游戏模式操作

- 选择难度（Easy → Expert）后进入倒计时
- 根据画面顶部单词和中央高亮字母，逐个拼出手势
- 左上角 **Ref** 显示当前目标字母的参考图
- 比出 `del` 手势可删除上一个已输入的字母
- 倒计时结束或全部单词完成时显示总分
- 按 `空格键` 重新开始，按 `Q` 返回菜单

### 6.4 实时识别（recognize.py）

独立运行识别模块，适合纯手语翻译场景：

```powershell
python src/recognize.py
```

- 举起手做出已学习的手势
- 系统识别后会语音播报结果
- 按 `Q` 退出

---

## 7. 配置与定制

### 7.1 调整识别灵敏度

编辑 `src/config.py`：

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `CONFIDENCE_THRESHOLD` | `0.5` | 置信度阈值，越高越严格 |
| `PREDICTION_SMOOTHING_WINDOW` | `10` | 滑动窗口帧数，越大越稳定 |
| `COOLDOWN_FRAMES` | `30` | 冷却帧数，防止重复播报 |
| `HAND_MIN_DETECTION_CONFIDENCE` | `0.5` | MediaPipe 手部检测置信度 |

### 7.2 自定义单词库

编辑 `src/word_bank.py` 中的 `WORD_BANK` 字典，按难度添加新单词（仅支持 A-Z 字母）：

```python
WORD_BANK = {
    "easy": ["CAT", "DOG", ...],
    "medium": ["APPLE", "WATER", ...],
    # ...
}
```

### 7.3 调整游戏参数

编辑 `src/game.py` 中游戏初始化部分：

```python
# 难度配置：时间限制、单词数量等
game = GameEngine(WORD_BANK, time_limit=60, mode="easy")
```

---

## 8. 注意事项

1. **光线**：请在光线充足、背景简洁的环境下使用，MediaPipe 对光线较敏感。
2. **单手手势**：当前版本基于单手 21 关键点特征，最适合静态字母手势（A-Z）。动态手势需要进一步扩展为时序模型。
3. **左右手兼容**：模型已做镜像增强，左右手均可识别。
4. **Windows 中文路径**：图片加载使用 `np.fromfile + cv2.imdecode`，已适配含中文的路径。
5. **参考图片**：`demo_data/reference_images/` 中的图片若 MediaPipe 检测不到手，启动时会自动从 `ASL_Alphabet_Dataset/asl_alphabet_train/` 中找替代图。

---

## 9. 未来优化方向

- **双手手势支持**：扩展特征维度，支持需要双手配合的复杂手语。
- **时序建模**：引入 LSTM / GRU，识别动态手语和连续句子。
- **移动部署**：通过 TensorFlow Lite 将模型部署到 Android / iOS 设备。
- **社区词库**：开放共建不同地区、不同语种的手语数据集。
- **游戏化扩展**：增加关卡系统、成就徽章、排行榜等。

---

## 10. 开源协议

本项目仅供学习与交流使用，欢迎在教育、公益场景中自由使用和改进。
