#说明
doubanInterface 类含有如下方法：  
> get_youth_group_booklist()                           #获取青年群书库  

> get_author_group_booklist()                          #获取作者群书库  

> get_member_booklist(member_id, list_type = 'desire') #获取一个成员的图书列表，默认为“想读”标记  

> get_book_info(book_id)                               #获取一本书的信息  


#用法
    import doubanInterface
    
    def main():  
       dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', None)  
       booklist = dbif.get_youth_group_booklist()  
       print booklist  
 
    if __name__=='__main__':   
       main()  