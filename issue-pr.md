# issue/pr的处理流程

## issue处理流程

先判断issue属于哪个范围

- 如果是翻译有错误或表达不清,贴bug标签和needs pr标签
  - 如果维护者想解决这个问题,将issue的负责人设为自己,并将needs pr改为ready for pr
  - 提交pr之后,将issue的ready for pr改为pr exists,并将pr和issue关联
  - pr的checklist通过后,给pr贴上pelase take a look的标签,请求review
  - 当pr被合并之后,issue的状态自动变为closed
- 如果是缺少文档,或文档需要改进,贴documentation标签
  - 剩下的和bug的处理流程类似
- 如果issue重复了,贴duplicate标签
  - 并将相同的issue进行关联
  - 关闭issue
- 如果是新功能的讨论,贴enhancement
  - 如果讨论结果确定了,小型功能走pr
  - 如果是大型功能,分多个issue单来跟踪每一步
    - 解决一个小issue,更新当前issue的task list
    - 当task list全部做完后,关闭issue
- 如果是无效的问题单,贴invalid标签
  - 说明原因,关闭issue
- 如果是关于问答,或缺少信息的bug,或问题单焦点不明确的,贴question
  - 如果是缺少信息的bug,待补充信息后,将question改为bug
  - 如果是问答,回复之后关闭issue,如果可通过提高文档来解决,question改为document
  - 如果暂时无法确定的,先贴question,可在team中讨论后,再换其他标签
- 如果问题单的焦点不在项目推进路线上,贴wontfix
  - 说明原因,关闭issue
- 如果讨论的是spec/rfc周边,贴edge
  - 给出wiki链接,如果wiki没有,可贡献到wiki仓库中

## pr review处理流程

在pr的checklist全部通过后,检查以下几个地方是否一致:

- pr对应的issue,最终的结论和解决方法
- pr中提交日志中的描述

如果两者一致,确定影响范围的大小,是否一次变更太多,
如果太多就建议一次pr只针对一个feat或bug fix,
pr变更文件太多,要么是issue涉及的是大型功能而没有分成多个小问题单来跟踪,
要么是pr超出了issue的范围.

之后review的重点是pr是否和issue的最终确定的方案是一致的,
如果是代码,还需要考虑实现的可读性/可扩展性/可测试性.

正常情况下,pr应至少需要两人进行review,review通过后,直接合并.
