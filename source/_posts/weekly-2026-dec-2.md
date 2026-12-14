---
title: 一周杂记 in Week 2 Dec 2026
categories: CODE-LIFE
date: 2026-12-14 21:04:21
tags: [杂记]
---
本周（12.7 ~ 12.13）是十二月份的第二周，已经体会到寒风凛冽，万物肃杀了。

## Life

\#1

周末的时候蔡司令和杨大伯就提醒了这周周三就会公布这次裁员的事情，到了周一下午，又有更确切的信源说中国区的裁员结果周二就会公布。

于是周二早上起来就看到确实裁员了，但是和一开始设想的大头拿 US 的人冲抵的事情并没有发生，我们组直接被裁掉了4个，占比都接近40%（4/11，算上 mgr）了。。。问题是我们每年还有 $5m ~ $6m 的营收啊，而且我们的成本特别低。。。

周三的时候更得到了两个噩耗：

- 我工作这么多年遇到的最强 PM 也被裁了，不止我，相关合作 team 的人都傻了
- mgr 和 head 1-on-1 这次裁员后被告知我们项目组马上要 suspend，只留下1-2个人维护和做客户支持，剩下的人都要投入支援 mail....

想了一下就是这个产品没有朝中大人护着，直接在公司战略调整中被拿下了呗

后面我们去支援无非是当个血包而已，mail 基本做不起来的，不是看不起崔割，他寄生吸血糊弄能力超一流，但是真让他 build sth 还是算了

所以这就意味着我们基本会在下一轮裁员中领礼包走人。

我本来打算要直接开摆了，但是 mgr 给我打气说不能放弃，还是有机会的 🫠

\#2

因为上面那个事情的冲击，这周基本没啥心气了，上班就想下班，下班就想休息打游戏

严格来说其实我现在完全可以直接退休了，手里的现金足够舒服的过完这辈子了，除了心里有点点不甘心；刚转到新组半年，而且本来很有希望保持业务迭代的情况下把整个架构完成改造。

现在看感觉都没有意义了

\#3

这周晚上大部分时间都在哐哐打游戏了（stalker: shadow of the chernobly）

周五带小羽去社区打五联，这针打完下次打针就是半年后了。

周五休假一天，也是基本跑了个步做一下恢复性训练，然后打游戏

周日媳妇儿要去实验室接着忙，虽然下雨，但是开车带秋宝去银泰玩

现在只有每天看到秋宝的时候心情会好点

## Work

\#1

**CppCon 2023 | Exploration of Strongly-typed Units in C++: A Case Study from Digital Audio - Roth Michaels** https://www.youtube.com/watch?v=oxnCdIfC4Z4&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=96

- 用 digial audio 为例子分享 strong-typed units 的优势
- 用到的库是 mp-units

**CppCon 2023 | New in Visual Studio: CMake Debugger, Better Diagnostics, and Video Games - David Li & Mryam Girmay** https://www.youtube.com/watch?v=0UbkMysE7OM&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=96

- 非常 amazing 啊，可惜2026年快结束了，IDE no longer matters

**CppCon 2023 | Behavioral Modeling in HW/SW Co-design Using C++ Coroutines - Jeffrey Erickson, Sebastian Schoenberg** https://www.youtube.com/watch?v=KmLunUoBcQk&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=97

- 在嵌入式中应用 coroutine
- 用的库是 concurrentpp

**CppNow 2025 | Lightning Talk: When C++ Integers Are Not Integers - Shachar Shemesh** https://www.youtube.com/watch?v=74Mv3_iwa0w&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=12

- 作者的库提供的一个 integer opaque wrapper https://github.com/Shachar/fiberz/blob/main/include/fiberz/typed.h
- 这个 wrapper 保留了大部分的 triviality（construction / equality / hash .etc）

**CppNow 2025 | Lightning Talk: Your Very Own Godbolt - Andy Soffer** https://www.youtube.com/watch?v=cIK-UEbHvtA&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=11

- 展示如何给 compiler explorer 加一个自定义的语言功能
- 例子里是 c++ trans-compile to Rust

**CppNow 2025 | Lightning Talk: Lambda None of the Things - Braden Ganetsky** https://www.youtube.com/watch?v=jyQLDIdiMPc&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=9

- 又一个整活系列，有点搞笑就是

**CppNow 2025 | Lightning Talk: Reproducible C++ Floating-Point Reductions in CUB - Shreyas Atre** https://www.youtube.com/watch?v=wUiBh646hEI&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=10

- 搞了一套浮点数计算不用考虑结合性的东西
- 不明觉厉

**C++ Weekly - Ep 561 - emplace_back, initializer_lists, and reserve** https://www.youtube.com/watch?v=aRsgcgGW-BY

- 因为 initializer_list 需要underlying storage contiguous，所以本质会有一个 backing array，对于 std::string 这种相比起来反而更没效率
- 但是如果不是热点倒还好

**The View of The String** https://cppsenioreas.wordpress.com/2023/04/24/the-view-of-the-string/

- 2023年了开始介绍 std::string_view …

**How to check if a pointer is in a range of memory** https://devblogs.microsoft.com/oldnewthing/20170927-00/?p=97095/

- 在远古非 flat/linear 内存模型上，指针高低 16-bit 是不同寻址作用的，所以没法
- 就算在现代平面地址架构上，因为指针**大小比较**如果不是指向 array 或者 aggragate 那就是UB所以也是不行的
- 正确做法：转换为 `uintptr_t` 后才能安全的进行纯数值的大小比较

\#2

这周实在是没有太大心情和动力做一些闲暇的自我提升了

等下周看看情况再说吧。

---

这周就这样了，下周见吧
