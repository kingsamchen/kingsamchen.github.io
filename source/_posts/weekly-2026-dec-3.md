---
title: 一周杂记 in Week 3 Dec 2026
categories: CODE-LIFE
date: 2026-12-21 23:23:27
tags: [杂记]
---
本周（12.14 ~ 12.20）是12月的第三周，寒风凛冽啊，又见到大雪了。

## Life

\#1

上周因为裁员和项目要暂停的事情搞得非常没有精神，毫无上班的动力。

后来 chao 各种打气之后想了一下也确实得打起精神来继续战斗。

所以后面不管咋样，反正按照我们的既定路线，干就完事了，求个问心无愧。

\#2

周五休了一天假，因为下雨，开车带着秋宝和丈母娘到城西银泰，刚好那会儿媳妇儿已经提前结束实验也到银泰了。

所以丈母娘带着秋宝玩，我和媳妇儿逛了一下 Nitori，又吃了一个牛腩饭；这个牛腩饭说是米其林，不过味道确实不错，除了价格确实不便宜。。。

我们吃完逛了一会儿之后，秋宝也玩的差不多了，就开车回家了

\#3

周六开始下雪了，到了中午开始变成了鹅毛大雪。

午睡睡醒包子说这么大雪，今天训练营就暂停吧？我想了想，也行吧。

不过我确实有点低估了这雪，到了傍晚5-6点的时候，地上已经堆积了白白的一层，小区里也有不少小朋友堆了雪人 😅

周日早上醒来的时候就感觉好冷啊，然后 Hogan 问我要不要去包子的BC团课，我想了一下也行吧，刚好周六没上训练营。

不过这个团课上的太凶了，导致中午就结束了但是余下一整天我人都处于高压力状态。

晚上媳妇儿还说吃大渔，硬是给我吃撑了 😅

## Work

\#1

12.14 ~ 12.20

## Life

- 还是得打起精神继续战斗

## Work

**CppNow 2025 | Lightning Talk: Who Was William Shakespeare - Jon Kalb** https://www.youtube.com/watch?v=9SRPQWJlV0U&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=8

- 不确定是否想通过“莎士比亚是否有其人”来推论出一些经典的 C++ 实践也需要在新的演化中重新审视这个观点

**CppNow 2025 | Lightning Talk: Ship Comms - How do They Work? - Matt Kulukundis** https://www.youtube.com/watch?v=RFvnXCHS57M&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=7

- 讲船舶航运是怎么通信的，以及船舶通讯的格式当时设计的不够好，但是必须要兼容所以保留了下来
- 几个可能的延申
    - Backward Compatibility：向后兼容如何影响技术演进。
    - Legacy Systems：历史遗留设计为什么难以淘汰。
    - Protocol Layering：不同年代、不同抽象层次的技术如何组合工作。
    - Technical Debt：一个正常运作的系统不一定拥有优雅的整体设计。

**CppCon 2023 | Continuous Regression Testing for Safer and Faster Refactoring in C++ - Pejman Ghorbanzade** https://www.youtube.com/watch?v=c8Z3iSL9vYs&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=109

- 感觉一般，大部分是讲他之前创业做的 touca 这个东西
- 不过最后总结的时候说 ci culture 很重要倒是真的

**CppNow 2025 | Lightning Talk: Immovable C++ Objects? In My Vector? - Likelier Than You Think - Robert Leahy** https://www.youtube.com/watch?v=Si2OGDvI4aI&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=6

- `std::vector<T>` 并不要求 T 是 movable的，只要后续操作不引起 re-allocation，即确定大小，一次性创建完毕
- 通过 `std::from_range` 构造是一个比较合适的方法，但是注意 emplace_back 要求对象是 move-insertable

**CppCon 2023 | Building Consensus on a Set of Rules for Our Massive C++ Codebase - Sherry Sontag** https://www.youtube.com/watch?v=-Bth3PFsrsw&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=108

- 命名的一致性是有价值的，但是不要让少数专家闭门制定规则
- 用真实数据而不是个人偏好
- 落地最好能有工具 enforcement

**CppNow 2025 | Lightning Talk: Hilbert's Hotel - Counting to Infinity and Beyond - Tobias Loew** https://www.youtube.com/watch?v=XUJ65o8N0hs&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=5

- 趣味数学，之前的希尔伯特旅馆问题3

**Why is std::hardware_destructive_interference_size a compile-time constant instead of a run-time value?** https://devblogs.microsoft.com/oldnewthing/20230424-00/?p=108085/

- 答案有点出人意料：编译器选了一个大多数时候比较合理的值
- 如果你真的需要针对特定不同 cacheline size 的架构优化，应该实现写好不同大小的版本代码（用模板比如），然后运行时根据拿到的cache line size 选择对应版本

**CppNow 2025 | Lightning Talk: Laws of Software - Richard Powell** https://www.youtube.com/watch?v=csqfGJxx2TE&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=5

- 类似那种编程之道
- 有点搞，听着一乐就行

**CppNow 2025 | Lightning Talk: Taking C++ Benchmarking Seriously - Malte Skarupke** https://www.youtube.com/watch?v=C0NepTzGN9Q&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=3

- 分享的是作者自己做的 https://github.com/skarupke/benchmark-gui
- 特点包括：
    - **图形化比较结果**：选择不同测试组合，用折线图查看结果和误差。
    - **保存历史数据**：将结果写入 SQLite，通过 tag 区分测试条件，方便对比不同版本。
    - **逐步提高精度**：先快速跑出初步结果，再重复运行以观察噪声。
    - **Profiler 模式**：选定某个测试后让它循环运行，方便附加 profiler 分析

**CppNow 2025 | Lightning Talk: Strongly Typed `using` C++ Declarations - Ali Almutawa Jr.** https://www.youtube.com/watch?v=DPgO_VbV4Bc&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=2

- 一个 strong type alias 的提案
- 不过评论提到的可以用 `using explicit t = xx` 的 explicit 替换 strong，我觉得这个点子不错

**CppCon 2023 | C++ Regular, Revisited - Victor Ciura** https://www.youtube.com/watch?v=PFI_rpboj8U&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=105

- 探讨 C++ regular types，以及在这个框架下 value / copying / equality 等行为/性质的意义

\#2

拖了两周，这周终于把之前说要做的 fawkes 的大改动填上了。

首先是 [Add multipart/form-data support- #56⁠](https://github.com/kingsamchen/fawkes/pull/56) 这个PR，核心就是添加 multipart 的 increment parsing，而且提供的接口可以做到兼容 STL algorithms。

不过依然要保证 body 已经读完了，主要 streaming 的方式还需要改下层的 tcp read，想了一下暂时用不到就不做复杂度扩大了。

这个比之前做的那个要精甚细腻的多

另外还提供了从 `Content-Type` 里读取 boundary，这个其实也不是一个 trivial 的事情。

另一个是 [Introduce error response writer to allow customization- #57⁠](https://github.com/kingsamchen/fawkes/pull/57)

需要这个的初衷是，fawkes 的内部错误 response 应该和业务规定的 schema 对齐，但是框架自身不应定义这个 schema；不过我研究了一圈，好像很少有框架能做到这点...

然后做着做着发现可以直接把之前的 not found handler response 和 rejection response 都直接用这个 writer 托管，也算是意外之喜了。

这个做上去之后，整体都干净多了。

---

这周就这样，下周见~
