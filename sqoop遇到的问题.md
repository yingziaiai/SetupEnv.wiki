http://blog.csdn.net/liyaohhh/article/details/50678135
 hive入门们学习：orcFile和parquet存储格式简介
http://blog.selfup.cn/1510.html
Sqoop2初步使用感受



java.lang.UnsatisfiedLinkError: no snappyjava in java.library.path Error
http://crunchify.com/how-to-fix-java-lang-unsatisfiedlinkerror-no-snappyjava-in-java-library-path-error/
http://blog.csdn.net/stark_summer/article/details/47361603
http://www.th7.cn/system/lin/201508/128600.shtml

按照测试方法：
 依赖：
        <dependency>
            <groupId>org.xerial.snappy</groupId>
            <artifactId>snappy-java</artifactId>
            <version>1.1.1.4</version>
            <type>jar</type>
            <scope>compile</scope>
        </dependency>
   源码：
        public class TestSnappy {
    public static void main(String[] args) throws Exception{

        String input = "Hello snappy-java! Snappy-java is a JNI-based wrapper of "
                + "Snappy, a fast compresser/decompresser.";
        byte[] compressed = Snappy.compress(input.getBytes("UTF-8"));
        byte[] uncompressed = Snappy.uncompress(compressed);

        String result = new String(uncompressed, "UTF-8");
        System.out.println(result);
    }
}
结果测试没有错误，于是换成以下版本，结果报错了，于是将版本snappy-java-1.0.0.4替换成1.1.1.4，然后重新启动hadoop,再使用sqoop的--as-paquet就不报错了。

CDH5.3.6下的hadoop2.5.0中的/HADOOP_HOME/share/hadoop/common/lib下的snappy版本是snappy-java-1.0.0.4