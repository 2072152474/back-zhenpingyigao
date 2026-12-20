# 第三方组件声明

本仓库的 `index.html` 是单文件构建产物，其中内联了以下第三方代码。

## Three.js 0.170.0

- 来源：https://github.com/mrdoob/three.js
- 许可：MIT
- 使用范围：`three.module.min.js` 核心库，以及 `examples/jsm` 中的 `GLTFLoader`、`BufferGeometryUtils`、`Reflector`、`RoundedBoxGeometry`
- 完整 MIT 许可原文已作为注释附在 `index.html` 文件末尾（`<!-- Three.js ... -->`）

```
The MIT License

Copyright © 2010-2024 three.js authors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 其它素材

- 校园网格、贴图、角色 GLB、机甲 GLB、轨道炮音效均为本项目自制，未使用第三方模型或音频素材。
- glTF 格式规范、压缩与纹理扩展的说明链接出现在内联的 `GLTFLoader` 源码注释里，仅为文档引用，运行时不访问网络。
