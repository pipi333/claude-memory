---
name: Midjourney提示词库
description: MJ角色/道具/三视图提示词模板，含3D卡通风格、废土风格、参数规范，基于实际踩坑经验整理
type: reference
---

# Midjourney 提示词库

## 一、核心风格公式

### 3D卡通皮克斯风（最稳定）
```
Pixar-style 3D character design, exaggerated proportions, big expressive eyes,
smooth textures, warm soft lighting, whimsical atmosphere, ultra-clean 3D illustration
```
- `Pixar-style` 是唯一最可靠的风格词，单独使用就能压住写实倾向
- 搭配 `--s 200~400 --style raw` 效果最稳定

### 游戏CG风（Fortnite/Overwatch类）
```
3D cartoon game art style, cel shading, Borderlands aesthetic, stylized game character design
```
- `Borderlands cel-shaded aesthetic` = 废土题材卡通风格的最佳参考点
- `Overwatch style` = 英雄比例，装备细节丰富

### 废土题材专用色调词
```
dusty orange and brown palette, muted earth tones, weathered textures,
high contrast warm highlights on dark armor, rusted and scratched surfaces
```

---

## 二、关键参数规范

| 参数 | 推荐值 | 说明 |
|------|--------|------|
| `--v 6.1` | 默认首选 | 角色细节好，支持--cref |
| `--v 7` | 需要--oref时用 | 更好的装备/道具一致性 |
| `--s` | **200~400** | 推卡通风格；750太夸张会丢细节 |
| `--style raw` | 配合精确风格词时加 | 关闭MJ自动美化，让关键词更有效 |
| `--ar 16:9` | 三视图/多角度图 | 横版，三个角色并排 |
| `--ar 2:3` | 单角色全身图 | 竖版，防止腿部截断 |
| `--ar 9:16` | 全身+环境 | 最高，最不截断 |
| `--cw 100` | 配合--cref | 复制脸+服装轮廓（不含道具） |
| `--cw 0` | 配合--cref | 只复制脸 |
| `--ow 200~400` | 配合--oref（V7） | 保留装备/道具外观 |

---

## 三、角色全身图模板

### 标准全身单图
```
full body, [角色描述], [服装装备细节], [风格词],
full length portrait, feet visible, standing on ground,
white background --ar 2:3 --v 6.1 --s 300
```

**防截断关键词（选一个放提示词前10个词内）：**
- `full body head to toe`
- `full-length character`
- `feet included, shoes visible`
- `full body, white floor, feet on ground`

---

## 四、三视图模板（核心）

### 通用三视图（已验证）
```
character turnaround sheet, [角色描述],
[所有装备逐一点名], [风格词],
front view, side view, back view, 3 figures side by side,
full body from head to toe, same scale, white background,
game character concept art --ar 16:9 --s 300 --v 6.1
```

### ⚠️ --cref三视图注意
- `--cref` **只保留脸和发色，不保留装备**
- 步骤2提示词里必须把装备重新写一遍
- 推荐升级到 `--v 7 + --oref [装备图URL] --ow 300` 效果更好

### V7版（装备保留更好）
```
character turnaround sheet, [角色描述],
[所有装备描述], [风格词],
front view, side view, back view, full body, white background
--ar 16:9 --s 300 --v 7 --oref [步骤1图片链接] --ow 300
```

---

## 五、废土短剧角色模板

### 凯恩（废土幸存者男主）
```
Pixar-style 3D character design, full body, post-apocalyptic male survivor,
mid-30s, strong jaw with beard stubble, weathered face,
large round aviator goggles pushed up on forehead,
chunky worn leather jacket with armored shoulder pads,
fingerless gloves, cargo pants, heavy lace-up boots, tactical backpack,
Borderlands cel-shaded aesthetic, dusty warm color palette,
white background --ar 2:3 --s 300 --v 6.1 --style raw
```

### 凯恩三视图
```
character turnaround sheet, post-apocalyptic male survivor, Pixar-style 3D cartoon,
Borderlands cel-shaded aesthetic, large round aviator goggles on forehead,
chunky leather jacket with armored pads, fingerless gloves, cargo pants, heavy boots, tactical backpack,
front view + side view + back view, 3 figures side by side,
full body from head to toe, same scale, white background,
game character concept art --ar 16:9 --s 300 --v 6.1
```

### 露西（可爱机器人）
```
Pixar-style 3D character design, full body, super cute female android robot,
child-sized proportions, round soft face, white synthetic hair with pink ribbon bow,
large glowing teal eyes, pink and white outfit with chunky mechanical joints,
glowing roller skate boots, cheerful arms-spread pose,
smooth plastic texture, warm soft studio lighting,
white background --ar 2:3 --s 300 --v 6.1
```

### 掠夺者（废土劫匪）
```
Pixar-style 3D character design, full body, post-apocalyptic wasteland raider,
punk mohawk hair, skull face mask, chunky spiked leather armor with chains,
tribal tattoos, aggressive expression, holding large spiked bat,
Borderlands cel-shaded aesthetic, dark color palette,
exaggerated villain proportions, dark grey background --ar 2:3 --s 300 --v 6.1
```

### 头目（反派首领）
```
Pixar-style 3D character design, full body, post-apocalyptic wasteland boss,
large imposing figure, full skull helmet with glowing red eye slits,
heavy stylized armor with skull motifs, giant mechanical hydraulic claw arm,
long tattered cape, dramatic rim lighting,
Borderlands cel-shaded aesthetic, deep dark background --ar 2:3 --s 300 --v 6.1
```

---

## 六、道具三视图模板

```
product turnaround sheet, [道具名], [外观描述],
post-apocalyptic aesthetic, [风格词], weathered textures,
front view + side view + back view, 3 views side by side,
full object visible, same scale, neutral grey background,
game prop concept art --ar 16:9 --s 250 --v 6.1
```

---

## 七、常见失败原因 & 修复

| 问题 | 原因 | 修复 |
|------|------|------|
| 出来是写实风格 | 写实描述词压过风格词 | 风格词放最前；用`--style raw`；装备描述卡通化 |
| 三视图身体截断 | 比例不对 | 改`--ar 16:9`；加`full body from head to toe` |
| 三视图护目镜/装备消失 | --cref只锁脸 | 步骤2重新描述全部装备；或换V7用--oref |
| 比例变成矮胖侏儒 | `exaggerated proportions`过度 | 改为`normal athletic proportions, 6 heads tall` |
| 背景干扰构图 | 白背景有时反而乱 | 改用有色固体背景（沙米色/深灰等） |
| 同一提示词风格不稳定 | --s值影响 | 用`--s 300`作为基准；不要用750 |
