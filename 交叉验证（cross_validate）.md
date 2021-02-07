## 背景

​	在机器学习模型训练过程中，为了能够评估训练模型的效果好坏，通常做法会根据需要，在数据集上随机切分训练集和测试集，一般分为7:3、8:2等。但这种做法有一个较为明显的缺陷，就是在数据切分后数据就不可改变了。这会带来如下问题：

1、数据切分可能会出现数据偏态；

2、数据获取往往是相对昂贵的，上述做法不能充分使用数据；

## 方法

​	为了解决上述问题，因此提出了交叉验证的方法。其思想就是能够在同一份模型数据中，每次都按比例抽取训练集和测试集，直到所有数据都被参与到模型中，做到充分使用数据的目的。其划分思想主要如下图：来源于sklearn。

![../_images/grid_search_cross_validation.png](https://scikit-learn.org/stable/_images/grid_search_cross_validation.png)

## 交叉验证流程

[交叉验证流程图](https://github.com/tomjohn1102/ML/blob/main/picutre/%E4%BA%A4%E5%8F%89%E9%AA%8C%E8%AF%81%E6%B5%81%E7%A8%8B%E5%9B%BE.svg)

## 代码(Python)

```
https://github.com/tomjohn1102/ML.git --sk_cross_validate
```

