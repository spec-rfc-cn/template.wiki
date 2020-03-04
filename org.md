# spec-rfc-cn组织的结构和工作推荐的方式

下面从3个方面来描述组织结构

## 仓库repo

组织下的仓库分两类:和spec/rfc相关的仓库;和组织相关或辅助模版仓库.

仓库的命名格式: spec/rfc名 + spec/rfc类型 + cn.
webrtc spec的命令是 webrtc.spec.cn,
jsep rfc的命令是 jsep.rfc.cn

template模版仓库是spec/rfc相关仓库创建时的模版.
come.with.me仓库主要用于新spec/rfc仓库的创建信息交流和
加入维护者的交流.

## 看板 project

spec-rfc-cn组织下的project都是未和仓库绑定的看板,
看板上的内容都是具体spec/rfc项目推进的安排.

各个spec/rfc项目各自会有一个project看板,
看板主要负责管理issue/pr,和整个项目的推进细节.

## 维护者 team

spec-rfc-cn下有一个team叫spec-cn,所有的维护者都在里面,
这个team会可以维护和组织相关或辅助模版仓库,
维护不是目的,主要是了解这些辅助仓库的使用,
因为在维护具体的项目时,会用到这些辅助仓库.
spec-cn下会有多个子team,这些team和spec/rfc项目一一对应,
负责维护具体项目的维护者都会加入到对应的子team中.

未来会有一些额外的team加入,会负责其他事务,遇到再说.

## 如果我想给sdp rfc做贡献,或想维护sdp的rfc

请在come.with.me中提issue,具体信息包括sdp rfc的url地址,
是否想成为维护者即可.组织维护者会建立新的仓库,
也就是sdp.rfc.cn,邀请加入组织并加入到指定team(如果您向成为维护者).
这就是整个前期准备工作.
