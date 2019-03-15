开头先试着回答几个问题：

1. 为什么要用inotify-java？

   需要监控文件打开事件。JDK中自带的WatchService不支持，个人怀疑是出于需要跨平台的原因。

2. inotify-java如何构成？

   使用C++对Linux提供的inotify进行封装，成为可供Java调用的JNI库。
