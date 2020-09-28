## Java 基础
- [Object 类下的几个方法](https://github.com/selfassu/java-all/wiki/Object%E7%B1%BB%E4%B8%8B%E9%9D%A2%E7%9A%84%E5%87%A0%E7%A7%8D%E6%96%B9%E6%B3%95)
- [面向对象的特征](https://github.com/selfassu/java-all/wiki/%E9%9D%A2%E5%90%91%E5%AF%B9%E8%B1%A1%E7%9A%84%E7%89%B9%E5%BE%81)


## Java 虚拟机
- [JVM 内存管理](https://github.com/selfassu/java-all/wiki/JVM-%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86)
- [GC 的三种收集方法：标记清除、标记整理、复制算法的原理与特点？](https://github.com/selfassu/java-all/wiki/GC-%E7%9A%84%E4%B8%89%E7%A7%8D%E6%94%B6%E9%9B%86%E6%96%B9%E6%B3%95%EF%BC%9A%E6%A0%87%E8%AE%B0%E6%B8%85%E9%99%A4%E3%80%81%E6%A0%87%E8%AE%B0%E6%95%B4%E7%90%86%E3%80%81%E5%A4%8D%E5%88%B6%E7%AE%97%E6%B3%95%E7%9A%84%E5%8E%9F%E7%90%86%E4%B8%8E%E7%89%B9%E7%82%B9%EF%BC%9F)
- [GC 收集器有哪些？ CMS 收集器与 G1 收集器的特点](https://github.com/selfassu/java-all/wiki/GC-%E6%94%B6%E9%9B%86%E5%99%A8%E6%9C%89%E5%93%AA%E4%BA%9B%EF%BC%9F-CMS-%E6%94%B6%E9%9B%86%E5%99%A8%E4%B8%8E-G1-%E6%94%B6%E9%9B%86%E5%99%A8%E7%9A%84%E7%89%B9%E7%82%B9)

**虚拟机启动参数配置**

| 选项                             | 释义                                                         |
| -------------------------------- | ------------------------------------------------------------ |
| -XX:+/-UseTLAB                   | 本地线程分配缓冲（Thread Local Allocation Buffer）           |
| -XX:FieldsAllocationStyle        | 虚拟机分配策略参数                                           |
| **-Xms20M**                      | **堆的最小值**为 20M                                         |
| **-Xmx20M**                      | **堆的最大值**为 20M                                         |
| -XX:+HeapDumpOnOutOf-MemoryError | 内存溢出时自动 dump 出内存堆转储快照                         |
| -XX:PermSize                     | 永久代大小（jdk1.8 之前）                                    |
| -XX:MaxPermSize                  | 永久代最大范围（jdk1.8 之前）                                |
| -XX:MaxMetaspaceSize             | 设置元空间最大值，默认是  -1，即不限制，或者说只受限制于本地内存大小 |
| -XX:MetaspaceSize                | 指定元空间的初始空间大小。以字节为单位，达到该值就会触发垃圾收集进行类型卸载，同时收集器会对该值进行调整 |
| -XX:MinMetaspaceFreeRatio        | 作用是在垃圾收集之后控制最小的元空间剩余容量的百分比，可减少因为元空间不足导致的垃圾收集的频率 |
| -XX:Max-MetaspaceFreeRatio       | 用于控制最大的元空间剩余容量的百分比。                       |




## 面试题
- [准备使用 HashMap 存储 1w 条数据，构造方法传入 1w 会触发扩容吗？传入 1k 呢?](https://github.com/selfassu/java-all/wiki/HashMap-%E9%9D%A2%E8%AF%95%E9%A2%98%EF%BC%9A%22%E5%87%86%E5%A4%87%E7%94%A8-HashMap-%E5%AD%98%E5%82%A8-1w-%E6%9D%A1%E6%95%B0%E6%8D%AE%EF%BC%8C%E6%9E%84%E9%80%A0%E6%96%B9%E6%B3%95%E4%BC%A0%E5%85%A5-1w-%E8%BF%9B%E5%8E%BB%E4%BC%9A%E8%A7%A6%E5%8F%91%E6%89%A9%E5%AE%B9%E5%90%97%EF%BC%9F%22)

## JDK8
