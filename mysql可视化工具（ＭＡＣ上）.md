就这次测试的机会，找到了一个比较好的在ＭＡＣ上的免费mysql可视化工具：
http://blog.csdn.net/nextstudio/article/details/10152189

mac上，dmg格式应用软件会安装在：Volumes/Sequel Pro 1.1.2

不过这次也遇到了问题：
1.关于mysql的一些基本使用语法以及在终端与在可视化界面上执行的方式的不同；
2.常见mysql数据类型及其运算，尤其是date, datetime类型的插入运算等，如给出出生年月，计算年龄。
3.创建表之间的各种关系，如外键，主键，自增长，默认值等。
mysql添加外键

http://c.biancheng.net/cpp/html/1449.html
http://blog.csdn.net/kakane/article/details/7401111
http://blog.csdn.net/zengraoli/article/details/16857835
http://www.cnblogs.com/xiangxiaodong/archive/2013/05/05/3061049.html

插入时间
http://blog.sina.com.cn/s/blog_672b419f0101bg77.html


给定出生年月查询年龄最大
http://zhidao.baidu.com/link?url=c_b5wWzzdDP1u3xYnaLXE50aJvrta7IWVZ8UarkX867qRmb6m9S7EWCYTO8js0gjLf_IoX38bxZdVgRsXz58ta
select a.姓名, a.出生年月日
from UserT a
where not exists (select 1 from userT b where b.出生年月日 < a.出生年月日)
---------不存在比本行出生年月日小的记录，那么得到的就是出生年月日最小的值，也就是说，年龄最大的。
或者select * from UserT a where a.出生年月日 = (select min(出生年月日) from userT)
查询生日等于最小出生年月日的记录

http://blog.csdn.net/a673341766/article/details/32321881
select  
    id,  
    DATE_FORMAT(birthday,"%Y-%m-%d") birthday,  
    CURDATE() ,  
    (year(now())-year(birthday)-1) + ( DATE_FORMAT(birthday, '%m%d') <= DATE_FORMAT(NOW(), '%m%d') ) as age  
from  
    t_user where id in (1,55000,55001);  