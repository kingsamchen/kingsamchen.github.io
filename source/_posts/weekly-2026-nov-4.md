---
title: 一周杂记 in Week 4 Nov 2026
categories: CODE-LIFE
date: 2026-12-01 00:01:58
tags: [杂记]
---
本周（11.23 ~ 11.29）是11月份第四周，也是最后一周。

## Life

\#1

因为秋宝一岁半了，所以和媳妇儿给秋宝约了周二社区医院的疫苗和体检，依旧是离家比较近并且就在现在公司边上的蒋村街道卫生院

体检这块，过去半年维A/D补充的比较及时，秋宝的身高又回到了平均值上方，不过体重还是均值低一点点，感觉可能还是平时秋宝运动量太大了，导致吃的很多，结果运动消耗了一大半。

但是骨密度检查下来比均值低不少，所以怀疑有点缺钙，所以现在每天还会辅助喂钙剂，以及让老人多注意在户外让秋宝晒晒太阳

不过打疫苗就惨了，因为要打两针，直接给秋宝打哭了；而且现在大了之后，对抗能力上去了，打针比之前老折腾了。

\#2

这周终于下定决心买了佳明官方的尼龙编织表带

不过这 965 居然没有快拆设计，换其表带费了一番功夫。

不过这新表带确实不错，戴了几天手腕终于不过敏发红了。而且对于大强度运动出汗，也只需要用湿巾擦一下表带，然后放个十几分钟晾干就行。

这次460花的我觉得值

\#3

这周自己掏钱在山姆上花了999买了一个哈士奇的冰吧，作为组里的共享资产

然后就可以把自己的无糖可乐放到冰吧里了，现在每次中午出去吃饭都是直接带一瓶冰阔落 🤣

## Work

\#1

## Life

**CppCon 2023 | Six Ways for Implementing Math Expressions Calculator in C++ - Amir Kirsh** https://www.youtube.com/watch?v=6b5fc10heM0&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=88

- 这个 talk 有点意思，从实现一个 expression tree 入手，一点点的讲从最传统的 oop/runtime polymorphism 到结合 template把用户接口整漂亮点

**CppCon 2023 | Powered by AI: A Cambrian Explosion for C++ Software Development Tools - Emery Berger** https://www.youtube.com/watch?v=w7tYe-xTrPw&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=92

- 这个 talk 真的太有前瞻性了，直接把 AI比作陨石
- 23年年末的时候 openai 还没有释出 codex，claude code 还没有什么名气，GPT-4 刚出来，只能作为聊天型助手
- 这变化实在太快了

**CppCon 2023 | Customization Methods: Connecting User and C++ Library Code - Inbal Levi** https://www.youtube.com/watch?v=mdh9GLWXWyY&list=PLHTh1InhhwT7gQEuYznhhvAYTel0qzl72&index=91

- 回顾了一下当前 C++ 中可以用来实现库的定制化的方案，从传统的 inheritance + virtual functions 到 template specialization 再到经典的非侵入式的 ADL，CPO，甚至几乎不再被提起的 tag invoke
- 最后两个比较令人意外的是 reflection 和一个语言级别的支持：利用 virtual / override 直接提供定制化点，但是不通过虚函数

**CppNow 2025 | Lambda All the Things - Braden Ganetsky** https://www.youtube.com/watch?v=riYle7nt6ZM&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=21

- 属于那种疯狂的想法实验，用 lambda 实现所有的东西，不过有些 constructs 还是得依赖非 lambda 的东西，但是整体完成度还是挺高的
- 只能说年轻人激情无限

**CppNow 2025 | Lightning Talk: Replace Git With JJ - Your New Version Control & DevOps Solution - Matt Kulukundis** https://www.youtube.com/watch?v=mbK8szLJ-2w&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=16

- 有点难绷的一个分享，一套新的不过可以兼容 git 的 vcs
- 在我看来没啥前途，因为没有解决什么新的问题

**CppNow 2025 | Lightning Talk: constexpr Copyright - Ben Deane** https://www.youtube.com/watch?v=WHgZIC-lsiU&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=17

- 笑死了，核心问题是用了库 constexpr 的能力，但是没有 ship any bit of the library 在 copyright legal 里怎么界定呢

**CppNow 2025 | Lightning Talk: I Now Maybe Understand C++ Hazard Pointers - Denis Yaroshevskiy** https://www.youtube.com/watch?v=VKbfinz6D04&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=18

- 依旧是拿经典的配置动态加载/更新的例子来解释
- 第一个方案是非常经典的 shared_mutex + shared_ptr，读的时候上读锁，返回 shared_ptr 副本（引用计数加一），注意返回的是 `shared_ptr<const config>`；更新的时候上写锁，然后把 shared_ptr 指向新的 config
- 第二个方案是换成了 atomic_shared_ptr，不过例子里用的是 folly 提供的版本，C++20标准库也有 atomic<shared_ptr> 了，不过大多数实现应该内部还是用的 lock
- 第三个方案用的 folly 的 hazard_ptr，不知道标准库的实现和这个差多少；首先 config 继承自 folly::hazard_ptr_base<config> (经典 CRTP），然后只需要使用标准的 atomic<config> 搭配 folly::hazard_ptr 就行

    不过听分享 folly 的这个实现会依赖 TLS 🤔


**CppNow 2025 | Lightning Talk: Taking Exception to Exceptional C++ Exceptions - Shachar Shemesh** https://www.youtube.com/watch?v=48MmnQ59AHM&list=PL_AKIMJc4roW7umwjjd9Td-rtoqkiyqFl&index=19

- 代码在 https://github.com/Shachar/fiberz/blob/main/include/fiberz/utility/excontext.h
- 思路也是利用 tls 存是一个实际的 trace list，ExContext 析构的时候利用 std::uncaught_exceptions() 发现当前处于活跃的异常中时就会往 trace list 塞对应的 trace messasge；最终这些 trace messages 会在 catch block 中被手动 dump trace 出来

**The obvious final step** https://akrzemi1.wordpress.com/2023/04/23/the-obvious-final-step/

- 文章里的场景用 boost.scope.scope_success 就可以完成，但是恰好文章最后提到了 coroutine 和 `std::uncaught_exceptions()` 不兼容的问题，所以如果不能把错误判断换成 error code 或者其他 custom predicates，boost.scope.scope_succeess 也没法用
- 作者自己给的方案是 IoC：把 begin/end 提前定死，然后提供一个 lambda 给用户提供客户代码，这个思路我觉得也非常不错

    ```cpp
    // Your code:

    template <typename Callback>
    void XML::with_element(std::string_view name, Callback userLogic)
    {
      begin_element(name);
      userLogic();
      end_element(name);
    }

    // User code:

    xml.with_element("port", [&] {
      xml.attribute("name", name);
      xml.attribute("location", loc);
    });
    ```


**Token Bucket: or how to throttle** https://vorbrodt.blog/2023/03/19/token-bucket-or-how-to-throttle/

- 前半部分是一个解释，为什么令牌桶只需要一个时间存储就可以
- 后半部分是实现，这个实现直接用了 atomic，感觉可以参考一下。之前我自己的实现是用的锁 🤔

\#2

花了不少功夫，终于给 fawkes 的 request context 做了一点 detail neutral，并且可以适配具体业务上层+底层 context 的设计

参见 https://github.com/kingsamchen/fawkes/pull/54

核心是利用 std::any + emplace 时候固定具体类型并且 cast 到 function ptr 上

---

另一个进展是终于想到方案，给 fawkes response 做了一个（半）自动的结构 -> JSON string 序列化的设计，利用的刚好是上面 CppCon 2023 提到的 CPO

https://github.com/kingsamchen/fawkes/pull/55

---

好了这周就这样，下周见~
