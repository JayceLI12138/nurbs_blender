# Nurbs Blender

> **当前版本：1.00R1（Alpha / Beta 早期测试版）**
>
> 本插件目前仍处于早期测试阶段，功能尚未完全定型，可能存在各类 Bug 或特定操作下的异常。请勿直接用于未备份的重要生产工程，操作前请随时 `Ctrl+S` 保存。

**Nurbs Blender** 是面向 Blender 4.2 ~ 5.4（Windows x64）的参数化 NURBS 曲面与工业 B-Rep 实体建模工作台插件，内置完整原生工业几何内核（OCCT 8.0.1），支持历史特征树回溯修改与多 CAD 软件交互习惯。

---

## 核心特性

- **独立专业大面工作台（Ctrl + Alt + N）**：集成左侧参数化模型特征树、顶部工具功能区、底部对象捕捉栏与右键快捷菜单。
- **非破坏性历史特征树**：随时按 D（编辑定义）回溯修改早期草绘、圆锥曲线 Rho、边界约束（自由 / 90° 垂直基准面 / 相切 / 曲率）与厚度参数，下游关联特征自动联动重算。
- **工业曲面与实体内核**：支持边界混合、XNurbs 多边补面、曲面修剪、无缝合并面组、对称镜像、曲面加厚、多半径实体倒圆角、薄壁抽壳、加强筋、工程孔、实体布尔与 SubD ⇄ NURBS 互转。
- **审面与分析工具**：支持 Creo 风格多模式显示、多物体斑马纹分析、动态剖切，以及拔模/壁厚/热传导/应力/曲率可视化热力图。
- **多 CAD 交互习惯自由切换**：内置 Blender 原生、Rhino、Creo/SolidWorks、Maya 四套鼠标导航与中键/右键一键确认方案。
- **开箱即用，零外部 DLL 配置**：所需原生运行时已完整内置于发行包内，**无需往 Blender 根目录手动拷贝任何 DLL**，也无需 pip install 第三方库。

---

## 下载与安装

请前往右侧 **[Releases 页面](https://github.com/JayceLI12138/nurbs_blender/releases)** 下载最新版本的 `Nurbs_Blender_1.00R1.zip`。

### 环境要求
- **操作系统**：Windows 10 / 11（64 位 windows-x64）
- **Blender 版本**：Blender 4.2.0 ~ 5.4（正式版与便携版均支持）
- **系统运行库**：常见 Microsoft Visual C++ 2015–2022 Redistributable (x64)（绝大多数系统已自带）

### 方式一：Blender 内置一键安装（推荐）
1. **不要解压**下载的 `Nurbs_Blender_1.00R1.zip`。
2. 打开 Blender → 顶部菜单 **编辑 (Edit)** → **偏好设置 (Preferences)**。
3. 左侧选择 **插件 (Add-ons)**（或 **获取扩展 Get Extensions**）→ 点击右上角下拉箭头 ⌄ → **从磁盘安装... (Install from Disk...)**。
4. 选中 `Nurbs_Blender_1.00R1.zip` → 点击安装并勾选启用 **Nurbs Blender 1.00R1**。
5. 重启一次 Blender 即可生效。

### 方式二：手动解压安装
1. 将 `Nurbs_Blender_1.00R1.zip` 解压得到 `nurbs_blender` 文件夹（确保内部直接可见 `__init__.py`、`blender_manifest.toml`、`icons`、`native`，切勿套两层同名文件夹）。
2. 复制到以下**任一**目录（切勿重复安装多份）：
   - `%APPDATA%\Blender Foundation\Blender\<版本号>\scripts\addons\nurbs_blender`
   - 或 `<Blender安装目录>\<版本号>\scripts\addons_core\nurbs_blender`
3. 重启 Blender 并在偏好设置中搜索 `Nurbs` 勾选启用。

---

## 快速入口

- **3D 视图侧边栏**：按 N 打开右侧栏 → **Nurbs** 标签页。
- **独立大面工作台**：点击面板顶部按钮或按 Ctrl + Alt + N。
- **全局命令搜索**：工作台内按 Ctrl + K（主视图按 Ctrl + Shift + K）。
- **鼠标与确认习惯设置**：工作台右上角 **⚙ 首选项**。

---

## 测试版使用注意与避坑提示

- **倒圆角（Fillet）**：请先 Ctrl+S 保存；尽量避开对称中缝边与极短碎边，圆角半径建议从小往大测试，避免过大半径触发内核长时间计算。
- **加厚 / 抽壳 / 布尔**：建议确保曲面干净无自相交后再执行，避免在破面或极窄退化面上使用过大厚度值。
- **卸载或升级**：Windows 下运行插件后动态库会被当前进程占用，卸载或覆盖新版前请先取消勾选并**完全关闭 Blender**。
- 欢迎在 [Issues](https://github.com/JayceLI12138/nurbs_blender/issues) 反馈测试中遇到的 Bug 与复现步骤！