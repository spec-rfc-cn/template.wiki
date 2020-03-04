# 为新spec/rfc贡献的流程说明

如果我想为ice协议做"翻译",但没有ice仓库,怎么办

## 贡献者

在[这里](https://github.com/spec-rfc-cn/come.with.me)提个问题单(issues),
问题单的格式如下: `[ice](ice rfc的url) 我想成为维护者`,
只想成为贡献者而不想成为维护者的,格式如下:`[ice](ice rfc的url)`.

接下来等待spec-rfc-cn的组织维护者创建相关资源即可

如果想称为维护者,请留意邮箱或github页面中的邀请信息,加入我们.

## 组织维护者

在处理issue时,做如下检查:

- 相关仓库是否已经存在
  - 如果已经存在,贴上project exits的标签
  - 如果不存在,贴上needs project标签, 准备创建相关的项目
- 是否有意成为维护者
  - 如果有意,贴上want jion team标签,并在组织人员界面,通过账户邀请人员

创建:

- 按`项目名.spec/rfc.cn`的格式创建项目(仓库),项目模版用spec-rfc-cn/template
  - eg: ice.rfc.cn
- 检查仓库的自定义设置
  - 徽章链接
  - code owner
  - wiki
  - readme
- 创建仓库对应的project看板
- 在spec-cn下创建一个子team,取名是`项目名-cn`
  - eg:ice-cn
  - 如果贡献者已经加入组织,将贡献者spec-cn和`项目名-cn`两个team
    - 并将want jion team标签改为we are one, 并检查`最后步骤`
- 创建完之后,在spec-cn中创建一个讨论,告之其他人进展
- 在issue的needs project标签改为please take a look的标签'
  - 让其他人来检查checklist(也是一个review的过程)
- 在review完成后,由reviewer将issue的please take a look改为project exites
  - 并检查`最后步骤`

最后步骤:如果project exits或project exists标签存在,
检查贡献者是否想称为维护者,如果是,检查是否有we are one标签,
如果有,就关闭这个issue.
