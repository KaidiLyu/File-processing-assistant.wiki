# 📁 File Processing Assistant Wiki

欢迎来到 **File Processing Assistant** 项目 Wiki！

该项目是一个基于 **Next.js + Electron** 的跨平台桌面应用，具备 macOS 风格的界面，旨在帮助用户高效处理多文件文本的查找与替换功能。

---

## 🚀 功能概览

### 🔍 查找与替换（Find & Replace）

- ✅ **多文件支持**：支持 `.txt`、`.csv`、`.md` 等常见文本文件的批量处理  
- ✅ **区分大小写**：用户可选择开启/关闭大小写敏感  
- ✅ **正则表达式**：使用高级匹配模式搜索内容  
- ✅ **批量替换**：一键替换多个文件中的内容  
- ✅ **实时预览**：替换前预览更改效果，避免误操作  

---

## ⚙️ 安装指南

### 🖥 系统要求

- 操作系统：Windows / macOS / Linux
- Node.js：版本 14.x 或以上
- npm：版本 6.x 或以上

### 🛠 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/KaidiLyu/File-processing-assistant.git

# 2. 进入项目目录
cd File-processing-assistant

# 3. 安装依赖
npm install

# 4. 启动项目
npm run dev
```

---

## 📖 使用指南

### 🚪 启动应用

```bash
npm run dev
```

启动后将打开应用界面。

### 📂 加载文件

1. 点击主界面中的“打开文件”按钮
2. 在弹出的文件选择器中选择要处理的文本文件

### ✏️ 查找和替换操作

1. 输入查找内容（支持正则表达式）
2. 输入替换内容
3. 可选项：启用大小写匹配或正则模式
4. 点击“预览”查看将要修改的部分
5. 点击“应用”执行替换

---

## ❓ 常见问题（FAQ）

### ❗ 应用无法启动怎么办？

- 检查 Node.js 和 npm 是否安装正确版本
- 删除 `node_modules` 和 `package-lock.json`，重新安装依赖并启动：

```bash
npm install
npm run dev
```

### ❗ 替换功能未生效？

- 确认文件是否正确加载
- 检查查找内容和替换内容是否填写正确
- 如果使用正则表达式，请检查语法是否正确
- 确认是否点击了“应用”按钮来执行操作

---

## 🤝 如何贡献

欢迎贡献代码或提出建议！

贡献步骤：

1. Fork 本仓库
2. 创建新分支并进行更改
3. 提交并 push 到你的分支
4. 发起 Pull Request

---

## 📬 联系方式

如有问题或建议，请在 [Issue 页面](https://github.com/KaidiLyu/File-processing-assistant/issues) 提出。

---

感谢使用 File Processing Assistant！🎉
