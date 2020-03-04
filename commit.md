# commit格式

所有的仓库都是采用pr模式,在提交日志中请用以下格式:

`feat(label): [#issue号] 做了什么事`

## angular的commit提交格式

每个提交日志都应该包含 header/body/footer,下面是一个包含3者的例子:

    <type>(<scope>): <subject>
    <BLANK LINE>
    <body>
    <BLANK LINE>
    <footer>

header 是必选的,header中的scope是可选的.

每行不要超过72个字符,为了美观,也为了和主流开源项目保持一致.

如果这次提交是要关闭某个issue,footer中应该包含issue号.

如果本次提交是为了还原前次提交, header应该是 revert:,
body应该是 这次还原的提交是 提交hash.

type包括以下几种:

- ___build___:本次提交会影响构建和额外依赖(scopes例子:c++,go,makefile)
- ___ci___:本次提交会影响ci配置和脚本(scopes例子:circle,github action)
- ___docs___:修改了文档
- ___feat___:新增功能
- ___fix___:buf修复
- ___perf___:性能提升
- ___refactor___:重构,不修复bug也不新增功能
- ___sytel___:不影响代码逻辑,可能仅仅是修改空白字符,格式化等
- ___test___:新增测试或修复已有测试的错误

scope,表明影响范围,对于具体的项目,可以提出很多,
下面是以webrtc.spec.cn项目为例:

ci下:

- ___github-action___,表示本次修改了github action ci的配置

docs下:

- ___wiki___,表示本次修改只包含了指向wiki的链接

feat下:

- ___术语___,本次提交只包含了术语
- ___RTCPeerConnection___,本次提交值包含了连接接口部分

这只是一个例子,具体项目具体设置.

subject,包含了一个简短的修改描述

- 使用change,现在进行时
- 第一个字母不大写
- 结尾不要加.

body,包含了修改的意图,和之前行为的对比.
body的几个要求和subject的要求一致.

footer, 包含两点:破坏性变更(就是破坏了向后兼容)和关闭github issue.
破坏性更新写法是`___Breaking Changes: ___` + 说明
