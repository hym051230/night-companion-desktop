# 自定义桌面角色 · Custom characters

[English instructions](#english)

## 中文

1. 打开「角色素材与配置」，选择四个位置之一。已有的好感度、称号进度、相伴天数和提醒偏好会保留在原位置。
2. 点「导入 PNG」选择立绘，或点「导入 JSON」选择配置。两个文件可单独导入，也可以一起预览。使用允许你使用的图片和文字。
3. 点「换一句」预览见面、分时、点击、听歌和休息台词。点「应用并切换」保存并启用。点「撤销修改」可放弃此次预览并重新选位置。
4. 若要清除这个位置的自定义立绘和配置，点「恢复默认」再点「应用并切换」。原始文件和好感度记录不受影响。未内置插画的版本会恢复成月亮图标。

### 立绘

推荐透明背景的竖版 PNG，最长边 4096 像素，最大 16 MiB。程序会裁掉外围透明空白，保留透明通道，并将最长边限制在 960 像素以内。实色背景会保留，请提前准备好透明底图。

### 配置

从 [character.json](character.json) 开始，也可以直接点「导出配置示例」。用文本编辑器改好后保存为 UTF-8 JSON，最大 32 KiB。字段名区分大小写，至少填写一项。每次导入 JSON 都会替换此位置的旧配置，未填写的字段使用该位置的默认值。每句台词最多 32 个字符，可用一次 `\n` 换行。

| 字段 | 规则 |
| --- | --- |
| `name` | 角色名，最多 5 个字符 |
| `accent`、`alternate` | 主强调色和辅助色。使用适合深色背景的明亮 `#RRGGBB` 值 |
| `levels` | 4 个称号，分别对应 0、8、30、100 点。每个最多 8 个字符 |
| `arrive`、`promotion` | 切换到此角色、互动提升称号时的台词 |
| `greetings` | 数组。填 1 条通用问候，或按清晨、上午、午后、傍晚、夜晚、深夜顺序填 6 条 |
| `taps`、`music` | 分别为 1 至 32 条点击、听歌回应，按次轮换 |
| `gaming`、`playBreak` | 游戏中、长时间游戏后的台词 |
| `welcome`、`rest`、`lateEditor`、`busyGpu` | 回来、休息、深夜编程和显卡繁忙提醒 |
| `sleep`、`snoozed`、`goodNight` | 睡眠提醒、稍后再提醒、晚安 |
| `occasion` | 节日、相识周年和相伴里程碑 |

除表中说明的数组外，各字段均为普通字符串。配置中不能指定图片路径、网址、脚本或窗口布局。程序仅将处理后的图片和配置保存在本机数据目录下的 `characters` 文件夹，导入后可以移动原文件。

## English

1. Open **角色素材与配置** (character manager). Select one of the four slots. The slot keeps its existing affection score, shared days, rank progress and care preferences.
2. Choose **导入 PNG** for a portrait, **导入 JSON** for a profile, or both. Use art and text that you have permission to use.
3. Choose **换一句** to cycle through sample reactions. **应用并切换** saves and activates the preview. **撤销修改** discards pending edits and lets you choose a different slot.
4. To clear both customizations, choose **恢复默认**, then **应用并切换**. This preserves the originals and your journal. Builds without bundled art return to a moon icon.

### Portraits

A portrait-oriented PNG with a transparent background works best. The input limit is 4096 pixels on either axis and 16 MiB. The app trims transparent margins, preserves alpha and limits the longest edge of the stored copy to 960 pixels. Opaque backgrounds remain visible.

### Profiles

Start with [character.json](character.json) or use **导出配置示例** to save a copy. Edit it in a text editor and save as UTF-8 JSON, up to 32 KiB. Keys are case-sensitive. Include at least one field. Importing a profile replaces the previous profile for this slot. Omitted fields use the slot’s defaults. Each dialogue line allows up to 32 characters and one optional `\n` line break.

| Key | Value |
| --- | --- |
| `name` | Display name, up to 5 characters |
| `accent`, `alternate` | Primary and secondary highlights. Choose bright `#RRGGBB` colors for a dark panel |
| `levels` | Array of 4 rank titles for 0, 8, 30 and 100 points, up to 8 characters each |
| `arrive`, `promotion` | Lines for switching to this slot and ranking up through interaction |
| `greetings` | Array with one greeting for all times or six in order of dawn, morning, afternoon, dusk, night and late night |
| `taps`, `music` | Arrays of 1 to 32 lines each, cycled on clicks or music reactions |
| `gaming`, `playBreak` | In-game greeting and break after a long session |
| `welcome`, `rest`, `lateEditor`, `busyGpu` | Return, rest, late coding and sustained GPU load |
| `sleep`, `snoozed`, `goodNight` | Bedtime reminder, postponement and good night |
| `occasion` | Holidays, anniversaries and milestones |

All fields are plain strings unless specified as arrays. Profiles cannot reference files, load remote resources, run scripts or supply UI markup. The app stores processed copies under `characters` in its local data folder. The source files can move after import.
