### About improvement  
按难度排序  
1，扩大训练集，训练神经网络和语言模型：初赛训练集有10w，我只用了1w，据说复赛数据更多  
2，在最终预测前添加OCR  
3，改改参数，我参数都是随便设的没调过，比如关键词提取20个，语言模型设为1000维（还是500维？）  
4，添加其他方法提取关键词，比如tfidf，再比如利用新闻文本本身最前面最关键，再比如直接抓出文本里面的图注...  
5，添加PNG支持，tensorflow里面有解析PNG的函数，和解析JPEG的并列，但我训练和预测的时候直接过滤了PNG，大约损失了10%图片  

6，改架构，一种可能的方式是先分类，比如分成照片/插画/表格等，再拿inception之类的训练


### Protocol

[NEWS -> KEYWORDS -> VECTORS](https://github.com/navallo/News2img/wiki/record-for-NEWS-2-KEYWORDS-2-VECTORS)
