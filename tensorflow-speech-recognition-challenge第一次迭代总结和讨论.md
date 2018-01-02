# 先是总结

最开始我们定的计划可能有点急功近利了,第一个迭代大家时间上不是很充裕,上周的会也取消了,大家分配的任务除了金岩同学外都没能做到.

不过比较可喜的是还是有3个人能提交一份结果的,也算是迈出了一步.

目前的进展有:

+ 郑宇帆完善了预处理的一些工具.现在可以通过简单组合实现预处理,主要是主干提取,去噪,重采样这些,我也把生成最终特征的工具封装了一下,现在可以生成相对整齐的频谱和mfcc特征数据
+ 我在骨架分支上实现了一个自认为比价好用的通用工具箱,可以通过简单指令训练模型,启动模型的tfboard,预测数据,以及生成要提交的csv文件.
+ 金岩在树莓派上已经可以运行其模型了,而且内存使用量,延迟略高些.可喜可贺~

目前的尝试有:

+ 3层cnn的简单模型,我做的,只有58%,过拟合严重
+ rnn+attention,郑宇帆做的,65%左右,具体忘了,也是过拟合严重
+ 金岩的模型,这个得他自己讲讲.....代码略复杂,线上的得分是78%,目前的尝试中最高的

# 然后是一些悬而未决的事

## 确定用什么做输入特征

### 频域数据作为输入(scipy.fftpack)

优点: 已经有现成的实现,信息完整,理论成熟
缺点: 没有考虑人耳的听觉模型

### mfcc(librosa.feature.mfcc/python_speech_features)

[金岩提供的mfcc介绍](https://www.cnblogs.com/BaroC/p/4283380.html)

通过对频域的一些变换,过滤掉一些信息,从而使信息更加符合人耳的听觉模型


## 关于vad

我找了个用webrtcvad实现的,缺点是中间需要拿文件过渡,而且实测去头尾后依然有不小的一段是空的.比如1600会被减到1100.这个脚本在vad-webrtcvad分支上

## 数据增强

可以看[知乎一篇](https://www.zhihu.com/question/35339639)

这边主要考虑的是几个处理:

+ [加高斯白噪音](https://www.zhihu.com/question/67938028)
+ 声波能量强度整体上的拉伸压缩
+ 频移
+ 时域上的拉伸压缩

这个也是我们下一个迭代一定要做的东西.既可以减小过拟合又可以增加数据量

# 关于模型

现在看到的实现有

+ [How to Make a Simple Tensorflow Speech Recognizer](https://www.youtube.com/watch?v=u9FPqkuoEJ8),[代码库](https://github.com/llSourcell/tensorflow_speech_recognition_demo)

    使用的输入为mfcc,使用了3层lstm


## 尝试使用ctc

[ctc](https://www.zhihu.com/question/47642307)这是知乎上的解释

+ <http://blog.csdn.net/left_think/article/details/76370453>更细致一些的一个解释
+ <http://www.jianshu.com/p/4fadf629895b>这是某一个实践,做法就是loss层用ctc
+ <https://zhuanlan.zhihu.com/p/21344595>知乎上一篇用ctc做图像转文字识别的文章


## 更多的使用attention

[attention](https://zhuanlan.zhihu.com/p/28462545)这是一篇综合几篇论文的简介.

+ <https://github.com/philipperemy/keras-attention-mechanism>github上一个keras上加attention的实现

另外是一个google的论文['attention-is-all-you-need'](https://arxiv.org/pdf/1706.03762.pdf),这个模型是嵌入在encoder-decoder模式中的.有一个用[pytorch的实现](https://github.com/jadore801120/attention-is-all-you-need-pytorch)和[用tensorflow的实现](https://github.com/Kyubyong/transformer).可以参考了用进来


## 引入概率图模型

似乎概率图模型已经比较成熟

+ [条件随机场](https://zhuanlan.zhihu.com/p/26696451)郝老师比较熟悉,似乎是可以减小计算量
+ hmm隐马尔科夫模型