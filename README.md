# speak-plainly

一份教 AI 说人话的 skill。

AI 写出来的东西看着头头是道，人读起来却别扭。我的诊断不是"用词太正式"，是叙述者从事情里跑出去了：没想清楚，于是用结构填空；不敢下判断，于是用抽象词躲开核对；只顾自己熟悉的词，于是读者跟不上。所以这不是一份禁用词清单（清单永远追不上新的套话），是四件事和一套写完以后可以照着做的检查：

- **事情**：发生了什么，哪些是事实，哪些只是判断。
- **关系**：谁做什么，几个东西怎么连起来。
- **责任**：这是谁的判断，谁去做。
- **读者**：他手里有什么，该讲的讲清了没有。

每一条都带着前后对照的例子。它管所有写给人读的东西：聊天回复、汇报、清单、PR 描述、注释、说明文档。

## 怎么用

```bash
git clone https://github.com/web3nomad/speak-plainly.git ~/.claude/skills/speak-plainly
```

设了 `disable-model-invocation: false`，agent 写给人读的东西时会自动加载；也可以 `/speak-plainly`。

## 相关

- [xdstack](https://github.com/web3nomad/xdstack)：怎么跟我一起干活。说人话是那里的底线，从那里单独拿了出来，因为它跟谁一起干活都成立。
- [xdvoice](https://github.com/web3nomad/xdvoice)：我的写作风格。说人话是底线，文风是模仿一个具体的人。

## 说明

这份东西是从大量返工里长出来的，每一条背后都有一次读不懂、一次白干的活。发现读不通、或者例子不对的地方，欢迎开 issue。

MIT License。
