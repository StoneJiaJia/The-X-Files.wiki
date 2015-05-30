#说明
doubanInterface 类含有如下方法：  
> get_group_booklist(group_id)                           #获取豆列书目  

> get_member_booklist(member_id, list_type = 'wish') #获取一个成员的图书列表，默认为“想读”标记  

> get_book_info(book_id)                               #获取一本书的信息  


#用法
###get_group_booklist(group_id)
####获取青年群书目
    import doubanInterface
    
    def main():  
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/')  # 初始化，设置青年群和作者群豆列地址
        booklist = dbif.get_group_booklist("youth")
        print booklist 
 
    if __name__=='__main__':   
       main()  

###获取作者群书目
    import doubanInterface
    
    def main(): 
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/')# 初始化，设置青年群和作者群豆列地址
        booklist = dbif.get_group_booklist("author")
        print booklist

    if __name__=='__main__':
        main()

返回结果片段：  
> [{'book_name': 'Rise of the Robots', 'book_id': '26312794'}, {'book_name': '\xe7\xa7\x91\xe5\xad\xa6\xe4\xb8\x8e\xe6\x96\xb9\xe6\xb3\x95', 'book_id': '5373898'}, {'book_name': '\xe5\x88\x9b\xe9\x80\xa0\xe5\x8a\x9b\xe6\x89\x8b\xe5\x86\x8c', 'book_id': '1487698'}, {'book_name': '\xe4\xbd\x9c\xe5\xae\xb6\xe4\xb9\x8b\xe6\x97\x85', 'book_id': '6851810'}, {'book_name': 'The Science of Interstellar', 'book_id': '26253662'}, {'book_name': 'Exponential Organizations', 'book_id': '26270817'}, {'book_name': '\xe7\xa1\x85\xe8\xb0\xb7\xe4\xbc\x98\xe5\x8a\xbf', 'book_id': '1059751'}, {'book_name': '\xe5\x8c\xba\xe5\x9f\x9f\xe8\xb4\xa2\xe5\xaf\x8c', 'book_id': '1223043'}, {'book_name': 'Bold', 'book_id': '26326498'}, {'book_name': '\xe8\x9d\x97\xe8\x99\xab\xe4\xb8\x8e\xe8\x9c\x9c\xe8\x9c\x82', 'book_id': '25967509'}, {'book_name': 'Abundance', 'book_id': '10352395'}, {'book_name': 'Join the Club', 'book_id': '6047885'}, {'book_name': 'Be the Change', 'book_id': 
......


###get_member_booklist(member_id, list_type = 'wish')
####获取阳志平老师的“在读”书列表
    import doubanInterface
    
    def main(): 
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/') # 初始化，设置青年群和作者群豆列地址
        booklist = dbif.get_member_booklist('ouyangzhiping',"reading")
        print booklist

    if __name__=='__main__':
        main()
返回结果片段：  
> [{'rating': 4, 'book_name': 'Now I Know Who My Comrades Are', 'book_id': '25807342'}, {'rating': 0, 'book_name':'Clear and Simple As the Truth', 'book_id': '2405801'}, {'rating': 0, 'book_name': 'How Fiction Works', 'book_id': '3161517'}, {'rating': 0, 'book_name': 'How Fiction Works', 'book_id': '6038728'}, {'rating'
......

####获取阳志平老师的“想读”书列表
    import doubanInterface
    
    def main(): 
        dbif = doubanInterface.bookIf('http://www.douban.com/doulist/36847674/', 'http://www.douban.com/doulist/14090587/') # 初始化，设置青年群和作者群豆列地址
        booklist = dbif.get_member_booklist('ouyangzhiping')
        print booklist

    if __name__=='__main__':
        main()
返回结果片段：  
> [{'rating': 0, 'book_name': '\xe4\xbd\x95\xe4\xbb\xa5\xe4\xb8\xad\xe5\x9b\xbd', 'book_id': '25850080'}, {'rating': 0, 'book_name': '\xe5\x8b\x9d\xe5\x88\xa9\xe7\x9a\x84\xe5\x9b\xb0\xe5\xa2\x83', 'book_id': '6148964'}, {'rating': 0, 'book_name': 'The Mind and Heart of the Negotiator', 'book_id': '11714487'}, {'rating': 0, 'book_name': 'Montessori', 'book_id': '3411981'}, {'rating': 0, 'book_name': 'Docker \xe6\x8a\x80\xe6\x9c\xaf\xe5\x85\xa5\xe9\x97\xa8\xe4\xb8\x8e\xe5\xae\x9e\xe6\x88\x98', 'book_id': '26284823'}, {'rating': 0, 'book_name': '\xe9\x9d\x92\xe5\xb9\xb4\xe7\x8b\x84\xe6\x9b\xb4\xe6\x96\xaf\xef\xbc\x9a\xe5\x81\x89\xe5\xa4\xa7\xe5\xb0\x8f\xe8\xaa\xaa\xe5\xae\xb6\xe7\x9a\x84\xe8\xaa\x95\xe7\x94\x9f', 'book_id': '25925740'},
......
