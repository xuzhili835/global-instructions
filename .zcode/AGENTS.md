# 全局规则(从 ~/.claude/CLAUDE.md 迁移,适用所有 workspace)

## 环境与依赖
- 本机 Java:毕设 design 项目定 JDK 17(D:/jdk-17.0.11,2026-11-04 用户定案,pom=17/运行/上线产物三者同口径);其余项目仍 JDK 22(C:/Users/legion/.jdks/openjdk-22.0.2);25 EA、24、26 等过新 JDK 会让 Lombok 编译挂(TypeTag UNKNOWN);Maven `-s settings.xml`(aliyun 镜像),需联网。
- 密钥:不提交(gitignore),走本地配置文件/环境变量。
- 本机 npm/pip 下载缓存已全局重定向到 `E:\dev-cache\`(npm config 与 PIP_CACHE_DIR 环境变量生效),装依赖不写 C 盘,无需再手动加 `--cache-dir`。
- **Python 包管理用 uv(替代 pip)**:`E:/Anaconda/Scripts/uv.exe`;UV_CACHE_DIR→`E:\dev-cache\uv`、UV_DEFAULT_INDEX=aliyun(pypi.org 直连不通)等已 setx,旧终端先 export 再跑;解释器固定 `E:/Anaconda/python.exe`,不让 uv 下 Python。
- 本机代理 `http://127.0.0.1:7897`(2026-12-13 实测可用):直连 GitHub/astral 等失败时,curl 加 `-x http://127.0.0.1:7897`、git 配 `http.proxy` 走它,用完记得取消配置。

## Windows 中文编码(防乱码)
- bat/cmd 按 GBK 解码:含中文的 .bat 必须 GBK+CRLF 写、头部加 `chcp 936 >nul`(.ps1 用 UTF-8-BOM,其余文件一律 UTF-8,读 csv 优先 utf-8-sig);生成后回读验证,内联脚本中 Windows 路径的反斜杠用 chr(92) 拼。

## 服务器操作
- nginx 先 `-t` 再 `reload`;长命令(sed/curl)写一行,改完 `grep` 验证;每条命令逐段解释。

## 浏览器自动化(playwright-cli)
- 有头/无头按目标现象自行分析决定:依赖真实窗口外壳就开有头,否则无头。
- 开有头必须显式带 `--headed` 参数:`playwright-cli open --browser=msedge --headed <url>`。

## Git
- commit:不加 Co-Authored-By;message 或将提交的文件里出现真实姓名等个人隐私时,提交前先提醒一声。
- 公开仓库(github.com/xuzhili835/*) commit message 只写变更本身,不写动机与敏感背景(脱敏、隐私、贡献归属类措辞);拿不准的先给用户过目。

## 文档
- 详细设计文档:每完成一个模块,更新 backend 根目录的详细设计文档(无则创建);小功能不单独更新,等模块做完一起改。

## 回复结构
- 对提问的答复放在**最后**那条消息里(中间工具调用会刷掉前面的字),结尾别只 recap 代码、要重述答复,免得用户往上翻才找得到。

## 临时文件与目录卫生
- 缓存、临时/探针脚本、调试输出、截图等不要散落在项目根目录;优先复用项目既有临时目录(如 `_tmp/`、`tmp/`、`.tmp/`、`recordings/`),没有则在项目根目录建 `_tmp/`,并按类别分子目录(如 `probe/`、`logs/`、`shots/`、`cache/`、`scratch/`)。
- `_tmp/` 等临时目录要写进项目 `.gitignore`;常驻测试/工具放项目既有 `tests/`、`tools/` 等目录,一次性文件用完即清,不提交、不留在根目录。
- 若脚本必须从根目录运行,文件仍放子目录,用相对路径/参数指向项目根;不要把根目录当草稿纸。

## C 盘保护(重点)
- **C 盘文件严禁删除;写入、下载等操作必须先经用户明确授权;工作过程的间接占用(如装依赖、跑工具带出的包缓存、临时文件、组件等)视同 C 盘操作,发生即告知用户(是什么、占了哪、多大);能配置到其他盘的,一并说明该选项、由用户决定是否改。**

## 配置同步(重点)
- 当修改 SKILL.md 或类似于 CLAUDE.md 的全局指令文件时,若当前 AI 工具不是 Claude Code,则同步将修改内容写入用户目录 `~/.claude/` 下的同名对应文件中(当前机器实际维护 `~/.claude`、`~/.zcode`、`~/.agents`、`~/.codex` 四处 skills 镜像:Claude Code 读 .claude,ZCode 读 .zcode 且同时扫描 .agents,Codex 读 .codex),以保持配置一致。同步覆盖所有镜像方向、只增改、一般不删;其余工具自己改写过的镜像不回灌。
- 全局指令或 skill 改动落定后,先提醒用户,再跑 `D:\Desktop\新建文件夹\Github\` 下对应仓库的 sync.sh 备份(skill→skills-backup,指令→global-instructions)。

