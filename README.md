# duanfu456 的 MioClip 扩展集合

个人维护的 [MioClip](https://github.com/mioclip/mioclip)(开源划词工具条)扩展集合。**持续新增,一个扩展一个文件夹**,全部遵循官方 `.mioclipext` 规范,兼容 Windows & macOS。

> 官方扩展库(137+ 官方扩展):[mioclip/mioclip-extensions](https://github.com/mioclip/mioclip-extensions)

## 📦 扩展列表

| 扩展 | 标识符 | 版本 | 描述 |
|---|---|---|---|
| **[AIAgents](extensions/AIAgents.mioclipext/Config.yaml) — AI 智能体中心** | `com.mioclip.extension.ai-agents` | 1.1.0 | 二级子菜单挂载多个自定义 AI 智能体,每个智能体独立提示词(`${选中的文字}` 引用选中文本),支持任意 OpenAI 兼容厂商(MiniMax / DeepSeek / 智谱 / 本地 Ollama),流式输出,结果处理三选 |

*(更多扩展施工中,欢迎提 Issue 点单)*

## 🔧 安装方式

### 方式一:一键安装链接(推荐)

在装好 MioClip 的电脑上,浏览器打开对应链接即可自动安装(通过链接安装的扩展会自动绑定本仓库为更新源):

**AIAgents — AI 智能体中心**

```
mioclip://install-extension?url=https%3A%2F%2Fraw.githubusercontent.com%2Fduanfu456%2Fmioclip-extensions%2Fmain%2Fextensions%2FAIAgents.mioclipext%2FConfig.yaml&id=com.mioclip.extension.ai-agents&name=AI%20%E6%99%BA%E8%83%BD%E4%BD%93%E4%B8%AD%E5%BF%83
```

### 方式二:手动安装

1. 下载本仓库(Code → Download ZIP,或 `git clone`)
2. 把想要的扩展文件夹(如 `extensions/AIAgents.mioclipext/`)整个拷贝到:
   - **Windows**: `%LOCALAPPDATA%\com.unifan.mioclip\extensions\`
   - **macOS / Linux**: `~/.config/mioclip/extensions/`
3. 重启 MioClip 即生效

### 方式三:打包安装

把扩展文件夹压缩为 ZIP 后改后缀名为 `.mioclipextz`,在 MioClip 扩展中心选择"安装外部插件"导入。

## 🗂️ 仓库结构

```
mioclip-extensions/
├── README.md                       ← 本文件(扩展索引)
├── LICENSE                         ← MIT
└── extensions/
    ├── AIAgents.mioclipext/        ← AI 智能体中心
    │   └── Config.yaml
    └── (下一个扩展…)
```

## 💬 反馈与点单

想要什么扩展、遇到兼容性问题,直接[提 Issue](https://github.com/duanfu456/mioclip-extensions/issues)。

## 📄 许可证

[MIT](LICENSE) — 随意使用、修改、再分发。
