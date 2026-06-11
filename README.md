# Chinese Legal Codex Skills

面向中国律师工作场景的 Codex skills：一个负责法条与案例引用核验，一个负责法律文书起草、审查与风险检查。

## 包含的 skills

### `cn-legal-citation-check`

中国法条引用实时核验工作流。

它的核心纪律是：**凡是输出具体法条条号、司法解释条文、案例编号，都必须当次核验，不凭记忆写。**

适合用于：

- 起诉状、答辩状、上诉状、执行申请等文书中的法条核验
- 既有文书法条引用检查
- 法律研究、法律意见书、律师函中的条号核对
- 高风险修法领域的版本、施行日期、效力状态检查

目录：[`cn-legal-citation-check/`](./cn-legal-citation-check/)

### `cn-legal-doc-drafting-review`

中国律师法律文书起草与审查工作流。

它负责组织事实、请求、证据、程序、结构和风险，不替代法律检索。凡输出具体法条、司法解释或案例编号，均应配合 `cn-legal-citation-check` 进行核验。

适合用于：

- 起诉状、答辩状、上诉状、再审申请书
- 管辖权异议、财产保全申请、强制执行申请、执行异议与复议
- 劳动仲裁申请、代理词、辩护词、质证意见
- 证据目录、争议焦点提纲、律师函、法律意见书
- 己方文书审查与对方文书攻击点分析

目录：[`cn-legal-doc-drafting-review/`](./cn-legal-doc-drafting-review/)

## 推荐使用方式

两个 skill 建议一起安装：

1. `cn-legal-doc-drafting-review` 负责上层文书工作流：事实、证据、请求、结构、风险。
2. `cn-legal-citation-check` 负责引用闸门：法条条号、司法解释、案例编号、版本与效力状态。

简单说：**先把文书写对，再把引用核准。**

## 安装

### 方法一：复制目录安装

```sh
git clone https://github.com/yiw62455-bit/cn-legal-codex-claude-skills.git
cd cn-legal-codex-claude-skills
mkdir -p ~/.codex/skills
cp -R cn-legal-citation-check ~/.codex/skills/
cp -R cn-legal-doc-drafting-review ~/.codex/skills/
```

重启 Codex 后，两个 skill 会在可用 skill 列表中出现。

### 方法二：下载 `.skill` 包

也可以从 [`packages/`](./packages/) 目录下载：

- [`cn-legal-citation-check.skill`](./packages/cn-legal-citation-check.skill)
- [`cn-legal-doc-drafting-review.skill`](./packages/cn-legal-doc-drafting-review.skill)

`.skill` 文件本质上是压缩包，适合分享和导入。

## 使用示例

### 核验法条

```text
请核验这份强制执行申请书中的全部法条引用，重点检查条号、现行版本、施行日期和效力状态。
```

### 起草文书

```text
请根据以下事实，为申请执行人起草一份强制执行申请书。要求先列内部起草说明，再给文书正文；法条条号必须核验后再写。
```

### 审查己方文书

```text
请审查这份起诉状，按 P0/P1/P2/P3 分级指出问题，并给出可直接替换的改写建议。
```

### 分析对方文书

```text
请分析对方上诉状，找出可攻击点，按胜算与成本排序，并给出二审答辩策略。
```

## 重要声明

这些 skills 是律师工作流与质量控制工具，不构成法律意见，也不能替代律师基于完整事实、证据和程序阶段作出的专业判断。

使用时请特别注意：

- 不要向不可信环境输入客户隐私、商业秘密、身份证件、完整案卷或其他敏感材料。
- 法律、司法解释和裁判规则会变化，具体条号、版本、施行日期、效力状态必须实时核验。
- 任何文书定稿前，均应由具备相应资格与经验的法律专业人士复核。

更多说明见 [`DISCLAIMER.md`](./DISCLAIMER.md)。

## License

MIT License. See [`LICENSE`](./LICENSE).
