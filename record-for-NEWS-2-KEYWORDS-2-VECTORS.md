_I do not remember what this record is for_  
_Perhaps useful for NEWS -> KEYWORDS -> VECTORS_  


### TO get the keyword  
_Prerequisite: News & Images data_  
**NEED modify PATH**  
`(tensorflow2) navallo@navallo-P65xRP:~/Documents/CODE/20170314sohu$ python getkeywords.py /home/navallo/Documents/DATA/1000sohudata/News_info_train/`  
GET all_keywords_1000.txt  

### TO keyword2vector  
_Prerequisite: Language Model(my.model), which I have upload one in [word2vec_zh](https://github.com/navallo/word2vec_zh) rep; 
 Keywords.txt_  
**NEED modify PATH**  
`navallo@navallo-P65xRP:~/Documents/word2vec_zh-master$ python keyword2vector.py`  
GET all_vectors_1000.txt  