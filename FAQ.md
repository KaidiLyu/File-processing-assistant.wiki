# ❓ 常见问题（FAQ）

以下是使用 File Processing Assistant 时可能遇到的问题及其解决方案。

---

## 🚫 应用无法启动

**问题：** 运行 `npm run dev` 时应用没有响应或报错。

**解决方案：**
- 确保 Node.js 和 npm 已正确安装，并且版本符合要求
- 删除并重新安装依赖：

```bash
rm -rf node_modules package-lock.json
npm install
npm run dev
```

---

## 🔄 替换功能未生效

**问题：** 点击“应用”后文件内容没有变化。

**解决方案：**
- 确认文件是否正确加载
- 检查查找内容和替换内容是否填写正确
- 如果使用了正则表达式，请检查语法是否正确
- 确认是否点击了“应用”按钮来执行操作

---

## 📝 编辑后的文件保存在哪里？

**答：** 替换操作会直接修改原始文件内容，请提前做好备份（未来版本将支持自动备份）。

---

## 🧪 正则表达式支持什么语法？

本项目支持 JavaScript 原生正则表达式语法，语法说明可参考：
[MDN RegExp 文档](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/RegExp)
