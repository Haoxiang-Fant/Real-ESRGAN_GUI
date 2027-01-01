# 第三方组件声明（THIRD-PARTY NOTICES）

本程序包含、使用或分发以下第三方组件。在此保留其版权声明与许可文本（BSD 3-Clause 与 MIT 协议均要求随分发复制这些声明）。

---

## 1. realesrgan-ncnn-vulkan（推理引擎，含于 `RealESRGAN_GUI.exe` 旁的 `Real ESRGAN\` 文件夹及 FULL 版内嵌包）

- 上游项目：https://github.com/xinntao/realesrgan-ncnn-vulkan
- 许可证：MIT License
- 版权：Copyright (c) 2021 Xintao Wang；其派生自 nihui 的 realsr-ncnn-vulkan（Copyright (c) 2019 nihui，MIT License）

```
The MIT License (MIT)

Copyright (c) 2021 Xintao Wang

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

------------------------
The following is the License of realsr-ncnn-vulkan

The MIT License (MIT)

Copyright (c) 2019 nihui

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

## 2. Real-ESRGAN（模型与算法，本项目捆绑 `realesrgan-x4plus`、`realesrgan-x4plus-anime`、`realesr-animevideov3` 三组模型）

- 上游项目：https://github.com/xinntao/Real-ESRGAN
- 许可证：BSD 3-Clause License
- 版权：Copyright (c) 2021, Xintao Wang

```
BSD 3-Clause License

Copyright (c) 2021, Xintao Wang
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
   list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
   this list of conditions and the following disclaimer in the documentation
   and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its
   contributors may be used to endorse or promote products derived from
   this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDERS AND CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

## 3. ncnn（腾讯 TNN/ncnn 推理框架，静态链接于引擎）

- 上游项目：https://github.com/Tencent/ncnn
- 许可证：MIT License（Copyright (c) 2020 Tencent, Inc.，完整文本见上游仓库）

## 4. Microsoft Visual C++ 运行库（`vcomp140.dll`，随官方引擎包分发）

- 版权：Copyright (c) Microsoft Corporation。按微软可再分发组件条款随官方引擎包分发。

## 5. OPPO Sans 字体（`Source code\fonts\OPPOSans-B/H/R.ttf`，界面默认字体）

- 版权：OPPO广东移动通信有限公司。
- 授权：OPPO 通过官方开放平台提供 OPPO Sans 下载，并宣布**免费授权给全社会使用（含商用）**（OPPO Sans 4.0，随 ColorOS 15 发布，2024-10；来源：OPPO 开放平台 open.oppomobile.com 及公开报道）。请确认本仓库内字体文件取自 OPPO 官方渠道。

---

### 关于本程序

本程序（Real-ESRGAN GUI 图形界面）为独立开发的软件，上述第三方组件按其各自许可证分发。本程序与上游项目的关系仅为调用其推理引擎与模型，上游项目的版权持有人不以任何方式为本程序背书或担保。
