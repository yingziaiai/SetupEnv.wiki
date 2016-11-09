集合不仅是用来存储数据，关注其顺序，重复性，线程安全性都有着各自的应用场景：


针对线程安全性，
Map中，HashTable是线程安全的
Set中，
List中，Vector是线程安全的
http://blog.csdn.net/gldemo/article/details/44653787

针对有序性上：
只有list有序

针对重复性上：
set不允许重复
map不允许key重复，并且hashmap但可以有null key,null value, 而hashTable 则不允许null key, null value;

http://www.cnblogs.com/ijavanese/p/3778688.html