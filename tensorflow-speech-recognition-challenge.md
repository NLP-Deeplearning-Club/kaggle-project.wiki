# 项目主题--tensorflow-speech-recognition-challenge

本主题是语音识别.额外的要求是训练好后可以在树莓派3上运行,因此对计算复杂度还是有一定要求.


## 迭代模式

项目每周迭代,固定在周日晚上7点使用skype开个迭代会议,用于:

+ 回顾本次迭代,各自讲下自己的进展
+ 讨论所得
+ 计划下个迭代,分配任务

+ 数据存储位置

数据集可以去kaggle项目上下载.解压后都统一存在项目目录的dataset/文件夹下,注意看下.gitignore有没有把这个文件夹放里面,防止push的时候出问题.

+ `dataset/train/`训练集
+ `dataset/test/`测试集
+ `dataset/sample_submission.csv`示例的标注文件用于上传

## 衍生项目

[keras的attention层](https://github.com/NLP-Deeplearning-Club/keras_attention_block)