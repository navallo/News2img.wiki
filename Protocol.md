## Protocols  
这里是没有先后顺序，每个部分独立完成某个功能，一般Prerequisite都是脚本里有路径的东西，所以，运行之前，先看程序里面的路径  
另外如果报错最可能是python2/3问题，一般前面写了tensorflow2都用python2运行，其他用python3  
经验表明大多都是python2  

### get the keyword  
_Prerequisite: News data_  
`(tensorflow2) navallo@navallo-P65xRP:~/Documents/CODE/20170314sohu$ python getkeywords.py /home/navallo/Documents/DATA/1000sohudata/News_info_train/`  
GET all_keywords_1000.txt  


### get Language Model (my.model)
_Prerequisite: News data_  
read the README.md in [word2vec_zh](https://github.com/navallo/word2vec_zh), `run model.py`  
GET my.model  


### keyword -> vector  
_Prerequisite: Language Model (my.model), which I have upload one in [word2vec_zh](https://github.com/navallo/word2vec_zh) rep; 
 Keywords.txt_  
`navallo@navallo-P65xRP:~/Documents/word2vec_zh-master$ python keyword2vector.py`  
GET all_vectors_1000.txt  

### img -> vector  
_Prerequisite: Img data; minimal_graph.proto_  
`(tensorflow2) navallo@navallo-P65xRP:~/Documents/CODE/20170327so$ python ~/Documents/CODE/20170327so/img2vector.py`  
GET img_vectors_1000.txt  

### to trian  
见slim中的script文件夹  
GET checkpoints  

### get Inception Model (minimal_graph.proto)
_Prerequisite: checkpoints_  
`run convert_checkpoint_to_pb.py`  
GET minimal_graph.proto  

### Final Prediction  
_Prerequisite: img_vectors.txt; text_vectors.txt_  
`run final_prediction.py`  
GET final_prediction.txt  