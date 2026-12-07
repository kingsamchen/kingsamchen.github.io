---
title: 一周杂记 in Week 1 Dec 2026
categories: CODE-LIFE
date: 2026-12-07 21:07:17
tags: [杂记]
---
本周（11.30 ~ 12.4）是12月份的第一周，这周天气有点异常。

## Life

\#1

这个月开始丈母娘来换班了。

周一中午吃完饭之后就回到家 WFH，傍晚等丈母娘来交接了一下秋宝最新的变化之后，吃过晚饭就送我妈去车站了。

不过因为傍晚的车次只有东站有，所以这次还是开到了杭州东站。

另外今天不知道啥原因，秋宝中午异常兴奋，完全无法哄睡，一直折腾到下午快四点才睡着 😅

\#2

因为假期有点多，所以周三休了一天育儿假。

下午直接和包子约了一节拳击训练营。

这节打的有点久了，不算热身时间都打了超过两个小时了。

这就导致后面几天一只没恢复好，HRV 持续处于低位徘徊，每天睡了很久但是感觉和没睡一样 🤣

不过还好周六天气晴朗，包子要去爬山，所以主动帮我把周六的课鸽了 🤡

\#3

这周周末因为超强厄尔尼诺，气温直冲30摄氏度，我都直接穿上了短裤短袖，实在太热了。

因为不需要上拳击课，所以突然多了一些时间打游戏，这周打了好久的 潜行者：切尔诺贝利的阴影。

这次找到了比较靠谱的游戏视频，跟着学；之前靠自己探索的时候踩了好多坑，无形中给自己上了各种难度 buff 😅

\#4

这周日下午去西溪博纳看了最新的 悲惨世界

- **悲惨世界 Les Misérables (2026)** 4/5 结尾部分感觉后继无力有点潦草 把革命运动改得有点小丑了

## Work

\#1

**CppCon 2023 | Plug-in Based Software Architecture for Robotics - Abishalini Sivaraman & Anthony Baker** https://www.youtube.com/watch?v=Os6PoxvJfIQ&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=98

- 和机器人没有太大关系，核心还是展示一个插件系统能提供什么能力

**CppNow 2025 | Lightning Talk: Printf in 1ns Using the Lightweight Logging Library - Greg Law** https://www.youtube.com/watch?v=nH1YT1mrPt0&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=15

- 不做格式化只传递字符串指针
- 感觉有点投机取巧，只能打 string literal…

**CppNow 2025 | Lightning Talk: C++ Rvalue Ranges Aren’t Always Yours - Robert Leahy** https://www.youtube.com/watch?v=_WiP71KPnU8&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=15

- 没太看懂，和 s&r 的连接使用有关，但是 ranges/views 也有类似的问题
- 一个点是 *An rvalue range does not imply rvalue elements*
- 我感觉这套东西还是过于没有必要的复杂了

**CppNow 2025 | Lightning Talk: Implementing an Observable with Friend Injection in C++ - Patrick Roberts** https://www.youtube.com/watch?v=APtmRDBem20&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=13

- 一开始没看懂，问的G老师
- 这里核心的是 stateful tmp 的 friend injection 技法；和 hidden friend 不同，这里需要结合模板和 hidden friend 做一个编译器单方面的类型映射

    ```cpp
    #include <type_traits>

    template<class Key>
    struct reader {
        friend auto read(reader<Key>);
    };

    template<class Key, class T>
    struct writer {
        friend auto read(reader<Key>) {
            return std::type_identity<T>{};
        }
    };

    // usage

    struct my_key {};

    // force instantiation
    static_assert(sizeof(writer<my_key, int>) > 0);

    using result = decltype(read(reader<my_key>{}))::type;

    static_assert(std::is_same_v<result, int>);
    ```

- 另外注意标准委员会认为这种做法应该被禁止，但是目前还没有统一定论如何禁止（限制在那）。。。

**C++ Weekly - Ep 559 - Computing Template Parameters** https://www.youtube.com/watch?v=vfPybHl82r4

- 模板参数里可以做计算/求值 😅

**C++ Weekly - Ep 560 - Implicit vs Explicit Lambda Captures... Performance Difference?** https://www.youtube.com/watch?v=Qha7pDv9FUQ

- lambda capture 方式对 lambda members 布局有影响，进而影响体积
- 不同编译器对于一些比较 trick 的 lambda capture 会有一些奇怪的优化，视频里是

    ```cpp
    template<bool use_capture>
    auto use_lambda(int x, int y, char a, char b, char c) {
        return  [=]{
            if constexpr (use_capture) {
                return a + x + b + y + c;
            } else {
                return 47;
            }
        };
    }
    ```

    clang 对于 `use_capture == false` 的case 创建的 lambda 会直接优化掉 member，`sizeof(lambda) == 1`


**Don’t Look UB: Exposing Sanitizer-Eliding Compiler Optimizations** https://gleissen.github.io/papers/dontlookub.pdf

- 这个论文有点长，让 G 老师跑了一遍 key take aways：编译器优化会导致 sanitizer 的一些检查收不到应有的效果
- 例如，假设源代码中存在一个错误的内存访问，但优化器发现该内存操作对正常程序的可观察行为没有贡献，因此将其删除。当 ASan 随后进行插桩时，这个内存访问已经不存在了，自然也就无法检测到它。作者将这种优化称为 Sanitizer-Eliding Optimization（消除 Sanitizer 检测的优化）
- 作者们搞了一个 LookUB 框架，特意用带有UB的程序去检测编译器的优化和 santizers 配合，看看有哪些错误被忽略了
- 指导意义：实践的编译器优化选项和 santizers 搭配


    | 测试任务 | 编译选项 | 目的 |
    | --- | --- | --- |
    | 常规 Sanitizer 测试 | `-O1 -g -fsanitize=address,undefined` | 兼顾检测能力和速度 |
    | 补充 Sanitizer 测试 | `-O0 -g -fsanitize=address,undefined` | 减少优化造成的漏报 |
    | Release 测试 | `-O2` 或实际生产编译选项 | 验证生产构建的行为 |
    | 静态分析 | clang-tidy、Clang Static Analyzer 等 | 补充动态检测的不足 |

    另外，论文还发现，在其测试版本中，**ASan + UBSan 的组合有时比单独使用 ASan 更可靠**，因为 UBSan 提前插入的检查可能阻止某些不利于错误检测的优化。

\#2

这周因为业务需要，花了点时间在 G 老师帮助下给 fawkes 加了一个 multipart view

之前写的有几个问题：

- 接口还是不太好用，尤其不能和 stl algorithms 搭配
- 总的 parseMultipartForm() 会产生一个结构，里面分了 values / files，但是用户使用时候还是需要迭代一遍；本质上还是接口设计的一般
- 实现本身的问题，强度做不到 RFC 工业级别，很多 optional whitespaces 都没有考虑进去；另外之前甚至没了解过 prologue/epilogue 以及兼容 zero part closing boundary 这种 case

所以这次完全重新写了：multipart_view 可以产生一对 begin/end 迭代器，这样就可以适配到算法了

代码暂时还没推到 github，等下次吧。🤣

---

