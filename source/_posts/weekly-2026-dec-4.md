---
title: 一周杂记 in Week 4 Dec 2026
categories: CODE-LIFE
date: 2026-12-29 21:36:30
tags: [杂记]
---
本周（12.21 ~ 12.25）是12月第四周，这周过的感觉有点懵。

## Life

\#1

因为上周日 BC 强度有点大，这周还是得多休息，本来想周四休一天假补一节拳击训练营，最后还是放到下周了，所以这周还是只有惯例的周六的一节课

结果啊，万万没想到，隔了两周周六下午又开始上拳击课了，但是这周感觉状态不太对，很多技术动作都退步了，囧😳

而且这次打完，感觉身体肌肉反应比较大，比心率反应都大。

哎，只能慢慢把状态调回来了。

\#2

这周平安夜+圣诞

不过在国内一点都没感受到氛围，而且因为一些政治因素，有些商场提前布置的圣诞树装饰都给拆了...

感觉越来越前景不妙了。

## Work

\#1

**CppCon 2023 | Lightning Talk: Thread Safety With synchronized_value in C++ - Jørgen Fogh** https://www.youtube.com/watch?v=F0jaGcCUpOo&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=93

- 作者写的库 https://github.com/jrgfogh/synchronized_value
- 这个库现在的用法已经和视频里很不一样了。。。

**CppCon 2023 | Leveraging a Functional Approach for More Testable & Maintainable ROS 2 Code - Bilal Gill** https://www.youtube.com/watch?v=rQe7h-ccXpE&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=103

- 其实本质是把 state 抽离核心逻辑，刚好这部分和 fp style 是match得
- 而标准库提供的 monadic operation 让新逻辑写起来可以更自然

**CppCon 2023 | Lightning Talk: Implementing Coroutines Using C++17 - Alon Wolf** https://www.youtube.com/watch?v=ULJcnSTwg9g&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=94

- 手搓无栈协程，用宏和TMP搞栈帧存储关联变量，然后用汇编做挂起和恢复
- 只能说单纯 just for fun，几乎没法 prod 中使用的，还不如考虑直接用 boost.coroutine2/boost.fiber 得了

**CppCon 2023 | Lightning Talk: Enhancing C++ exceptions with Context - Shachar Shemesh** https://www.youtube.com/watch?v=LvzmAJ9_rDk&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=101

- 其实就是在 一周杂记 in Week 4 Nov 2026 里提到的 **CppNow 2025 | Lightning Talk: Taking Exception to Exceptional C++ Exceptions - Shachar Shemesh**

**CppCon 2023 | Lightning Talk: Spanny: Abusing C++ mdspan Is Within Arm’s Reach - Griswald Brooks** https://www.youtube.com/watch?v=FZZ3CDnBEx4&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=99

- std::mdspan 是个好抽象
- 效仿一下做一个机器人手拿 beer 的策略机实现

**CppCon 2023 | Lightning Talk: The Responsibility of C++ - Neil Henderson** https://www.youtube.com/watch?v=UokUnXfxjow&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=100

- 鸡血演讲

**CppCon 2023 | BehaviorTree.CPP: Task Planning for Robots and Virtual Agents - Davide Faconti** https://www.youtube.com/watch?v=7MZDBihsR_U&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=64

- 学习了一下 behavior tree，这个专门用于游戏的AI设计，状态机在这个复杂度下很难 scale
- 作者自己做了一个库 behaviortree.cpp

**CppCon 2023 | Lightning Talk: Filling the Bucket: Reading Code, C++ Code Interviews & Exams - Amir Kirsh** https://www.youtube.com/watch?v=ju189bWGNmY&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=102

- 亮点应该是AI分析代码
- 2026年年底看这个视频会觉得已经过了十几年了的错觉

**Fold Expressions for Metaprogramming or "The Wrong Reason to Rightfully Want Extension Methods in C++”** https://gregthemadmonk.github.io/posts/fold-expressions-to-extension-methods/

- 作者需要反复的把一个值 insert 到一个 tuple 里，然后头脑风暴搞了一堆东西….还延伸出有UFCS多好
- 和G老师确认了一下，把那个值塞进一个新 tuple 然后用标准库的 `std::tuple_cat` 就完了。。。
- G老师还说更复杂的情况用 boost::mp11 更好

**Rust Enums in Modern C++** https://thatonegamedev.com/cpp/rust-enums-in-modern-cpp/

**Rust enums in Modern C++ – Match Pattern** https://thatonegamedev.com/cpp/rust-enums-in-modern-cpp-match-pattern/

- Rust 的 enum 可以有额外携带的数据，文章用 std::variant<> + structs 类比
- match pattern 是用 std::visit + 宏糊的，不过可以等一个 pattern matching 的提案

\#2

这周把项目的 conan packages 做了一波半年的常规升级，也是为了顺带解决一些依赖的 CVE tickets

现在有了 AI 加持之后，这个升级其实还是很平顺的，breaking change update 少的话，基本一天下来就能搞定

不过这次还是踩了一个大坑。

我把 boost 升级到 1.93 之后，fawkes server 的 e2e tests 直接抛异常挂了，而且很奇怪的是异常是本应被捕捉处理的超时。

简化一下就是：

```
asio::co_spawn(ioc, fn, ex_handler)
```

里 `fn` 抛的异常没有进入 `ex_handler` 而是直接上抛了。

并且，本地 Debug 版本不能重现，Release/O3 可以，而写的第一个非常简单的 sample 也不能重现。

我第一反应是 asio 升级后的 bug，但是翻了半天 issue list 也没发现类似的。

因为实在不想看反汇编，所以我直接让 GPT 6.2 Sol Max 去分析，结果G老师跑了十几分钟后告诉我他找到了 root cause：我们用的 mold 遇到 gcc + O3 + large binary 的时候，会把 gcc 生成的 size=0 的 eh 给跳过，导致 catch clause 直接没了。

G老师说他换了 gnu ld + 新版本 mold 验证了。。。

这问题要让我自己查，估计每个三五天真找不到原因；现在查问题真没人类什么事情了。

关联的 PR https://github.com/rui314/mold/commit/5f71cbf98864b306f9e6ccb815ec778a6ade3675

\#3

另外这周给项目加上了 post-quantum cryptographics 的支持，一开始以为会很麻烦，后来发现就是给 openssl 的配置改写一下，增加一个 PQC 级别的 suites 在开头参加握手就行。。。

再次感叹一下，有AI学东西都快了不少。。。

\#4

这周顺带给 api v2 server 做了一个中间件的 api metric，这样就不需要每个路径手动写 metric report 了。

而且对于那种触发异常进入到 eh 的也能正确地兜底 report

---

好了这周就这样，下周见。

下周再见就是2027年了吧。
