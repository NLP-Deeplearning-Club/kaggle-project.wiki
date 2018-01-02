# 第二个迭代的中期进展

临近圣诞和过年,大家都比较忙,这周大家没有太多的进展.

## 数据增强

这个迭代目前的最大进展是小帆帆通过数据增强将原来的一层lstm+attention模型结果从68%提高到了75%,然而我将其改成使用骨架分支的结构后性能却下降严重,只有30+%,这个很迷,今天的一个任务就是debug下这个数据增强

## 注意力机制

这个是我看的部分,才疏学浅,在写attention层但还没写好,小帆帆那个attention应该只是一种实现,也就是把key转置了过softmax,后再取个均值乘自己.

+ [讲常见的注意力算法类型](http://blog.csdn.net/mpk_no1/article/details/72862348)
+ [讲self-attention的](http://pwnote.paperweekly.site/papers/notes/148)
+ [一个google那篇的解析,感觉似乎可以看得懂](http://skyhigh233.com/blog/2017/07/21/transformer/)
+ [最常间rnn+attention的原理](https://zhuanlan.zhihu.com/p/28054589)
+ [attention本质](http://www.dataguru.cn/article-12415-1.html)