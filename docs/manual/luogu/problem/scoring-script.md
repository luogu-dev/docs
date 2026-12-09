# 自定义计分脚本功能说明

有的时候出了一道题想要自定义比较复杂的计分策略，但是单靠子任务（subtask）的组合无法满足，这时候可以使用计分脚本。

洛谷计分脚本使用 JavaScript 解释，语法支持与 ECMAScript 2025 版本对齐，因此本文不给语法说明留篇幅了，你可以看任意的 JavaScript 教程来学习。

:::tip[我记得之前不长这样？]

没错，洛谷之前的自定义计分脚本是自己设计的 DSL，由于扩展性和语法问题（如不支持循环等）饱受诟病。曾经有用户批评，说他像是开发组“刚学完编译原理，就开始卖弄自己的才艺”而做出来的。我在这声明一下，开发组从未有过这样的想法，因为设计那个 DSL 的时候，开发组还没人学过编译原理。

之前的 DSL，是由于当时架构的限制，不得已而产生的。我们彻底升级了评测系统以后，带来了以 JavaScript 为基础的计分脚本。线上老的计分脚本已经批量转换成了本文描述的版本运行。

:::  

如果计分脚本执行失败，所有修改都会作废，但是会在评测结果里告诉你问题所在。

## 全局变量

### 测试状态

在计分脚本中，我们提供了以下几个变量来表示测试点/子任务/题目的结果状态。

对于测试点：
- `Statuses.AC` 表示通过。
- `Statuses.WA` 表示答案不正确。
- `Statuses.TLE` 表示超过运行时间限制。
- `Statuses.MLE` 表示超过运行内存限制。

对于子任务：
- `Statuses.AC` 表示通过。
- `Statuses.UNAC` 表示不通过。
- `Statuses.SK` 表示该任务被条件跳过。（仅用作说明，不可以设置。）

对于题目：
- `Statuses.AC` 表示通过。
- `Statuses.UNAC` 表示不通过。

请注意，你只能将状态设置为如上对应的值，如设置为其他值会导致 `UKE`。

### 测试结果

在计分脚本中，我们提供了 `Result` 作为测试结果的上下文，他有着这样的定义：

```typescript
type ScoringResult = ScoringResultFinal|ScoringResultSubtask;
interface ScoringResultFinal {
    phase: 'final';
    children: TaskScore[];
    current: TaskScore;
}
interface ScoringResultSubtask {
    phase: 'subtask';
    subtaskId: number;
    children: TaskScore[];
    current: TaskScore;
}

interface TaskScore {
	id: number; // 测试点/子任务的编号，不可修改
	score: number; // 得分，整数，可以修改
	status: StatusCode; // 状态，取值为 `Statuses` 中的值，可以修改
	time: number; // 运行时间，整数，可以修改
	memory: number; // 运行内存，整数，可以修改
}
```

`Result.phase` 说明了当前计分脚本执行的阶段，`final` 表示当前评测的总结果，`subtask` 表示其中一个子任务的结果。另外在子任务阶段还有 `Result.subtaskId` 说明了当前计分脚本所执行阶段的子任务编号。这样的设计可以做到整道题目的所有阶段可以复用一个计分脚本。

`Result.current` 是当前阶段的测试结果，例如在子任务阶段设置 `current` 中的参数，会修改当前子任务的评测结果。注意，如果你不设置任何值，所有字段均为 0。

`Result.children` 是当前阶段的子结果（在 `subtask` 阶段是所有测试点的结果，在 `final` 阶段是所有子任务的结果），修改他们会改变具体的评测结果。

你的脚本可以随意修改 `current` 和 `children` 中标识“可以修改”的内容，这些修改会反映到最终的评测结果里。

### 别名

为了方便使用，我们另外定义了：

- `CHILDREN = Result.children`
- `CURRENT = Result.current`
- `AC/UNAC/... = Statuses.AC/UNAC/...`

## 举个例子

下面是洛谷中某道题目计分脚本，它展示了一种可能的计分脚本写法。但这不是唯一一种风格，JavaScript 的自由度很高，你只需要设置正确的值，其他地方可以随你心情编写。

```javascript
// 不同子任务得分不同，我们提前定义一下方便后面查表
const SubtaskScores = {
	1: 3, 2: 3, 3: 3,
	4: 5, 5: 4, 6: 6,
	7: 19, 8: 28, 9: 29
};

if(Result.phase === 'subtask') { // 子任务计分阶段
	let unac = false;
	for(const res of Result.children) { // 遍历所有测试点
		CURRENT.time = Math.max(CURRENT.time, res.time); // 将子任务的运行时间设置成测试点中运行最长的时间
		CURRENT.memory = Math.max(CURRENT.memory, res.memory); // 将子任务的运行内存设置成测试点中占用最多的内存量
		if(res.time > 1050) {
            // 如果运行时间大于 1050ms 就把这个测试点设置成 TLE（这里的需求比较少见，是为了解决洛谷此前的一个限制，此处作为能力展示而保留）
			res.status = TLE;
			res.score = 0;
		}
		unac ||= res.status !== AC; // 只要有一个点没有 AC 就标记成 unac
	}
	if(unac) {
        // unac 时强制 0 分，并设置 UNAC 状态
		CURRENT.score = 0;
		CURRENT.status = UNAC;
	} else {
        // ac 时设置成上面定义的子任务分数，并设置 AC 状态
		CURRENT.score = SubtaskScores[Result.subtaskId] || 0;
		CURRENT.status = AC;
	}
} else if(Result.phase === 'final') { // 总分计分阶段
	CURRENT.status = CHILDREN.every(x => x.status === AC) ? AC : UNAC; // 所有子任务 AC 才算 AC
	CURRENT.score = CHILDREN.reduce((a, x) => a + x.score, 0); // 总分为子任务分数相加
	CURRENT.time = Math.max(...CHILDREN.map(x => x.time)); // 运行时间取最大
	CURRENT.memory = Math.max(...CHILDREN.map(x => x.memory)); // 运行内存取最大
}
```