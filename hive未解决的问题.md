1. 在使用hive时，临时设置了Snappy压缩方法，虽然日志显示了启动了compression,但是和不压缩的大小都一样，map,reduce阶段的字节大小全一样。不知如何辩别是否进行了压缩；

2. 在hive进行自定义ＵＤＦ时要书写evaluate()方法，但这个方法不属于ＵＤＦ， 想知道原理上hive执行时如何调用这个evaluate方法的；

