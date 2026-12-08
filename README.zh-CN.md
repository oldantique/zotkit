# zotkit 中文速览

[English](README.md) | **简体中文**

**无需打开 Zotero 桌面端即可管理文献库。zotkit 面向 AI agent 和脚本设计,附带 [agent skill](skills/zotkit/SKILL.md)。**

zotkit 是一个命令行工具和 Python 库,直接调用 Zotero Web API,可完成搜索、创建条目、
添加标签、归类和上传 PDF 等操作,全程无需 Zotero 桌面端,适用于 Mac、Windows 和 Linux。
完整文档和全部命令见[英文 README](README.md)(以英文版为准);本页仅介绍入门步骤,不列命令。

## 最简便的用法:交由 AI 编程助手完成

如果你使用 Claude Code、Cursor 等 AI 编程助手,只需将本仓库的链接发送给它,例如:

> 读一下 github.com/oldantique/zotkit,帮我配置并管理我的 Zotero 文献库

AI 助手可按[英文 README](README.md) 完成安装并协助你配置;仓库附带的
[skill](skills/zotkit/SKILL.md) 说明各项命令和安全规则(写入前备份、默认演练模式、绝不打印你的密钥)。配置完成后,你可以直接用自然语言提出要求,例如:
"把这篇 arXiv 论文存进库里,归类打标签,PDF 也传上去"。

## 手动安装与配置

```bash
pipx install zotkit        # 或 pip install zotkit / uv tool install zotkit
# 国内网络可用镜像:pip install -i https://pypi.tuna.tsinghua.edu.cn/simple zotkit
```

需要 Python 3.11+。然后将 [`.env.example`](.env.example) 复制为 `.env`(放在当前目录、
`~/.config/zotkit/env` 或 `$ZOTKIT_ENV` 指向的路径),并填写以下三项:

1. **API key**:在 <https://www.zotero.org/settings/keys> 创建(勾选写权限)。
   同一页面显示你的数字 userID,将其填入 `ZOTERO_LIBRARY_ID`。
2. **附件存储(二选一)**:
   - 使用 **Zotero 官方存储**:无需填写,直接删除 `WEBDAV_*` 三行;
   - 使用 **WebDAV**(如坚果云):在任一台电脑上打开 Zotero 桌面端,进入
     设置 → 同步 → 文件同步,将 WebDAV 的地址、用户名和密码原样复制过来,
     并在地址末尾**补上 `/zotero/`**。
3. 配置完成后运行以下检查命令,全部检查通过即可使用:

```bash
zotkit doctor
```

## 命令

配置完成后,`zotkit --help` 列出全部命令,`zotkit <命令> --help` 给出各命令的参数。
各命令的用法和行为说明见[英文 README](README.md#quickstart)。

## 整理已有文献库

一套整理文献库的方法已写成文档,该方法曾在 300 篇文献的整理中实际使用(以分类为主要结构,
以标签作补充标注;由 AI 并行分析,再分批执行写入):[docs/organizing-with-agents.md](docs/organizing-with-agents.md)。
相应的标签规范可以写入 `conventions.toml`([示例](conventions.example.toml)),
此后 zotkit 会在代码层面拒绝所有不符合规范的标签,AI 也无法写入这类标签。zotkit 按以下顺序查找该文件:
`$ZOTKIT_CONVENTIONS`(指向文件的完整路径)→ 与所用 `.env` 同目录 →
`~/.config/zotkit/conventions.toml`。

## 安全设计

批量写操作(create/enrich)默认为演练模式(加 `--apply` 才实际执行),每批不超过 50 条并带版本校验;
`zotkit backup` 可用一条命令生成全库快照。所有写入都会同步到 zotero.org 和你的全部设备,
大规模修改之后应在桌面端抽查。

本项目以 MIT 许可证开源。问题请通过 [GitHub Issue](https://github.com/oldantique/zotkit/issues) 提交
(提交时请附上 `zotkit --version` 的输出,**不要**粘贴你的 API key 或 doctor 输出中的服务器地址)。
