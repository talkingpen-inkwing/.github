# Inkwing

Inkwing 是一个面向多种点读笔平台的开发与学习项目。

## SN95302 / SN95303（S9KE）

目前的在线课程和指令参考覆盖 SN95302 / SN95303（S9KE）。你可以在浏览器里编写 TypeScript、查看编译结果，并在 CPU 模拟器中运行示例。

- [在线学习站](https://talkingpen-inkwing.github.io/inkwing-core/)
- [S9KE 指令参考](https://github.com/talkingpen-inkwing/inkwing-core/blob/main/docs/board-test/s9ke-instruction-reference.md)

### 项目仓库

- [inkwing-core](https://github.com/talkingpen-inkwing/inkwing-core) 提供在线课程、指令参考和可运行的示例。
- [inkwing-compiler](https://github.com/talkingpen-inkwing/inkwing-compiler) 将 Inkwing 支持的 TypeScript 子集编译成 S9KE 程序，并生成链接和调试信息。
- [inkwing-engine](https://github.com/talkingpen-inkwing/inkwing-engine) 提供 S9KE 指令编码器、CPU 模拟器（含 WebAssembly 版本）和可复用的 SN95303 ROM 服务代码。
