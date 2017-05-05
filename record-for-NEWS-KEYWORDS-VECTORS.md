_I do not remember what this record is for_  
_Perhaps useful for NEWS-KEYWORDS-VECTORS_  
_Perhaps need the Language Model(my.model) first, which I upload in word2vec_zh rep_  
_https://github.com/navallo/word2vec_zh_  

## TODO  
### Find you News and imgs  

### TO move selected News and imgs in to a folder (Optional)  
**NEED modify PATH，RAND，‘10’**  
`(tensorflow2) navallo@navallo-P65xRP:~/Documents/CODE/20170314sohu$ python select_10000.py`  
which requires you to create the folder used in code first  
remember Use the RAND to select randomly， use ‘10’ to control the number of pictures you need  

### TO get the keyword  
**NEED modify PATH**  
`(tensorflow2) navallo@navallo-P65xRP:~/Documents/CODE/20170314sohu$ python getkeywords.py /home/navallo/Documents/DATA/1000sohudata/News_info_train/`  
GET all_keywords_1000.txt  

### TO keyword2vector  
**NEED modify PATH**  
`navallo@navallo-P65xRP:~/Documents/word2vec_zh-master$ python keyword2vector.py`  
GET all_vectors_1000.txt  