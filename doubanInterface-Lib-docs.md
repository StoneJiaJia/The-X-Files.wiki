#说明
doubanInterface 类含有如下方法：  
> get_group_booklist(group_id)                           #获取豆列书目  

> get_member_booklist(member_id, list_type = 'desire') #获取一个成员的图书列表，默认为“想读”标记  

> get_book_info(book_id)                               #获取一本书的信息  


#用法

##获取青年群书目
    import doubanInterface
    
    def main():  
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/')
        booklist = dbif.get_group_booklist("youth")
        print booklist 
 
    if __name__=='__main__':   
       main()  

##获取作者群书目
    import doubanInterface
    
    def main(): 
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/')
        booklist = dbif.get_group_booklist("author")
        print booklist

    if __name__=='__main__':
        main()