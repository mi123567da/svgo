# SVGO 简体中文使用指南

[English](./README.md)

SVGO 会清理图标和插图中多余的 SVG 标记，减小文件体积。你可以用命令行处理单个文件或整个文件夹，也可以在 Node.js 项目中调用它。

在 200 × 100 像素的画布上，椭圆的 `rx="25%"` 按宽度计算，`ry="25%"` 按高度计算。修复前，它会被转成 `<circle r="25%">`，宽高都变成约 79 像素。**用本仓库的默认设置优化后，椭圆仍然宽 100 像素、高 50 像素。** 两个半径都是 `25px` 时，仍可转为圆。

## 运行本仓库的版本

请准备好 Git 和自带 npm、npx 的 Node.js。下面用 pnpm 10.34.5 安装依赖，需要 Node.js 18.12 或更高版本。

`npm install svgo` 会安装上游发布的包。要运行这里的代码，请先克隆本仓库。

```sh
git clone --depth 1 --branch main https://github.com/mi123567da/svgo.git svgo-cn
```

在新建的 `svgo-cn` 目录中打开终端。以下命令都在这里运行，无需全局安装 SVGO 或 pnpm。

```sh
npx --yes pnpm@10.34.5 install --prod --frozen-lockfile --ignore-scripts
node ./bin/svgo.js --version
```

本仓库沿用上游的版本号 `4.1.0`。请用 `node ./bin/svgo.js` 直接运行刚下载的代码，以免误用其他版本。

## 用一张椭圆图验证效果

新建文件夹 `图标 原图`，把下面的内容按 UTF-8 编码保存为 `图标 原图/蓝色椭圆.svg`。文件夹名里的空格要保留。

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="100">
  <title>蓝色椭圆</title>
  <ellipse cx="100" cy="50" rx="25%" ry="25%" fill="#2563eb"/>
</svg>
```

**要保留原图，请用 `-o` 把结果另存为新文件。** 省略 `-o` 时，SVGO 默认会改写原图。

```sh
node ./bin/svgo.js "图标 原图/蓝色椭圆.svg" -o "图标 输出/蓝色椭圆.min.svg"
```

分两步检查生成的 `图标 输出/蓝色椭圆.min.svg`。

- 用浏览器打开，确认图形仍是横向的蓝色椭圆。
- 用文本编辑器检查文件是否保留了 `<title>蓝色椭圆</title>`。`<ellipse>` 的 `rx="25%"` 和 `ry="25%"` 应保持不变，属性顺序可能变化。

如果只想在终端查看优化结果，可以把输出位置写成 `-`。

```sh
node ./bin/svgo.js "图标 原图/蓝色椭圆.svg" -o -
```

## 批量处理图标

`-f` 指定输入文件夹，`-r` 同时处理子文件夹。下面的命令会在 `批量 输出` 中保留原来的文件名和目录结构。建议把输出目录放在输入目录之外，避免下次把结果再次当成原图处理。

```sh
node ./bin/svgo.js -rf "图标 原图" -o "批量 输出"
```

## 常见问题

这些命令已在 Windows 上用 PowerShell 7 和 Node.js 24 验证。命令行的帮助和报错仍为英文。

- 如果 **PowerShell 禁止运行 `npx.ps1`**，把安装命令开头的 `npx` 换成 `npx.cmd` 即可，无需更改系统执行策略。
- 如果出现 **`ERR_MODULE_NOT_FOUND`**，确认当前目录有 `package.json` 和 `bin/svgo.js`，再重新运行上面的依赖安装命令。
- 如果提示 **`no such file or directory`**，检查文件名是否多了 `.txt` 后缀。路径含空格时，用英文双引号括住整个路径。
- 如果**中文显示为乱码**，先用支持 UTF-8 的编辑器打开输出文件。若文件内容正常，请检查终端的显示编码。若原图里的中文已损坏，请从原始文件重新导出 UTF-8 版本。

更多示例见[英文说明](./README.md)。可查看[椭圆转换插件](./plugins/convertEllipseToCircle.js)、[百分比半径测试用例](./test/plugins/convertEllipseToCircle.02.svg.txt)和 [MIT 许可证](./LICENSE)。
