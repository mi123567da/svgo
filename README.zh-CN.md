# SVGO 简体中文使用指南

[English](./README.md)

SVGO 可以清理 SVG 中多余的标记，减小图标和插图的文件体积。你可以用命令行处理单个文件或整个文件夹，也可以在 Node.js 项目中调用它。

本仓库修复了一个会让椭圆变形的问题。在 200 × 100 的画布上，`rx="25%"` 按宽度计算，`ry="25%"` 按高度计算。图形实际宽 100、高 50。原先把它转成 `<circle r="25%">` 后，宽高都会变成约 79。现在默认设置会保留这个椭圆，半径同为 `25px` 的椭圆仍可转为圆。

## 运行本仓库的版本

请安装 Git 和自带 npm、npx 的 Node.js。下面的安装命令使用 pnpm 10.34.5，要求 Node.js 18.12 或更高版本。示例已在 Windows 上用 PowerShell 7 和 Node.js 24 验证。命令行的帮助和报错仍为英文。

`npm install svgo` 安装的是上游发布的包。要使用本仓库的修复，请先下载这里的源码。

```sh
git clone --depth 1 --branch main https://github.com/mi123567da/svgo.git svgo-cn
```

在新建的 `svgo-cn` 文件夹里打开终端，安装运行所需的依赖。后续命令都在这个目录执行，无需全局安装 SVGO 或 pnpm。

```sh
npx --yes pnpm@10.34.5 install --prod --frozen-lockfile --ignore-scripts
node ./bin/svgo.js --version
```

当前源码显示 `4.1.0`，和对应的上游版本号相同。请用 `node ./bin/svgo.js` 调用刚下载的代码，避免运行电脑上已安装的其他版本。

## 用一张椭圆图验证效果

新建文件夹 `图标 原图`，把下面的内容按 UTF-8 编码保存为 `图标 原图/蓝色椭圆.svg`。文件夹名里的空格要保留。

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="100">
  <title>蓝色椭圆</title>
  <ellipse cx="100" cy="50" rx="25%" ry="25%" fill="#2563eb"/>
</svg>
```

**用 `-o` 指定另一个输出文件，保留原图。** 省略 `-o` 时，SVGO 默认会直接改写输入文件。

```sh
node ./bin/svgo.js "图标 原图/蓝色椭圆.svg" -o "图标 输出/蓝色椭圆.min.svg"
```

用浏览器打开 `图标 输出/蓝色椭圆.min.svg`，应能看到横向的蓝色椭圆。用文本编辑器打开同一文件，应能看到 `<title>蓝色椭圆</title>` 和带有 `rx="25%"`、`ry="25%"` 的 `<ellipse>`。属性顺序可能变化。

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

- 如果 **PowerShell 禁止运行 `npx.ps1`**，把安装命令开头的 `npx` 换成 `npx.cmd` 即可，无需更改系统执行策略。
- 如果出现 **`ERR_MODULE_NOT_FOUND`**，确认当前目录有 `package.json` 和 `bin/svgo.js`，再重新运行上面的依赖安装命令。
- 如果提示 **`no such file or directory`**，检查文件名是否多了 `.txt` 后缀。路径含空格时，用英文双引号括住整个路径。
- 如果**中文显示为乱码**，先用支持 UTF-8 的编辑器打开输出文件。若文件内容正常，请检查终端的显示编码。若原图里的中文已损坏，请从原始文件重新导出 UTF-8 版本。

更多示例见[英文说明](./README.md)。可查看[椭圆转换插件](./plugins/convertEllipseToCircle.js)、[百分比半径测试用例](./test/plugins/convertEllipseToCircle.02.svg.txt)和 [MIT 许可证](./LICENSE)。
