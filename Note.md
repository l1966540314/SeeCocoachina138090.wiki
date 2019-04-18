# See Note
### NSCache简述
* NSCache是一个类似NSDictionary的集合。
* 提供了可设置缓存的数目与内存大小限制的方式。
* 保证了处理的数据的线程安全性，在进行多线程操作时，不需要进行加锁。
* 缓存使用的key不需要是实现NSCopying的类。
* 当内存警告时内部自动清理部分缓存数据。
* NSCache的Key只是对对象进行了Strong引用，而非拷贝。

### 创建NSCache对象
`NSCache *cache = [[NSCache alloc] init];`
### 保存数据
`[cache setObject:obj forKey:key];`
### 读取数据
`id obj = [self.cache objectForKey:key];`
### 删除数据
`[cache removeObjectForKey:key];`
### 删除所有数据
`[cache removeAllObjects];`

设置自动回收，设置最大开销，设置最大消耗的同时，需要在保存数据时设置相应的消耗值。
```objc
cache.totalCostLimit = 8

[cache setObject:obj forKey:key cost:1];
```

设置最大开销为8，每存一条数据的开销为1，所以最大可以存8条数据；当存到第9条时，会先删除第一条（最早存的）数据，再保存新的数据。

### 设置最大数量
```objc
cache.countLimit = 7;
```

设置最大存储数量为7，则保存到第8条数据时，会先删除第一条（最早存的）数据，再保存新的数据。

### 监听内存释放过程
让NSCache对象遵循NSCacheDelegate代理，通过代理方法，可以监听超过最大限制时，数据的释放过程。

```objc
- (void)cache:(NSCache *)cache willEvictObject:(id)obj {
    // 有数据被删除时调用
}
```
[iOS缓存策略——NSCache的简单使用](http://www.cocoachina.com/ios/20170901/20444.html)

### Protocol关键字
* @required:这个方法必须实现，默认就是required（若不实现，编译会报错）
* @optional：这个方法不一定要实现

`@protocol(JBMoudleProtocol) -> Protocol *`

```objc
Class *objc_copyClassList(unsigned int *outCount)
```
该函数的作用是获取所有已注册的类

`class_getName`返回class的名字，如果class是Nil则返回空值

`objc_getClass`参数是类名的字符串，返回的就是这个类的类对象；`object_getClass`参数是id类型，它返回的是这个id的isa指针所指向的Class，如果传参是Class，则返回该Class的metaClass。

`conformsToProtocol:@protocol()`是用来检查对象是否实现了指定协议类的方法  

`class_conformsToProtocol`是只检查当前类符不符合协议，和其父类无关

```objc
Protocol * __unsafe_unretained *class_copyProtocolList(Class cls, unsigned int *outCount)
```

获取类 cls 遵守的所有协议，而 cls 的父类所遵守的协议不会获取到。第二个参数需要传一个 unsigned int 类型变量的地址，用于获取类 cls 所遵守的所有协议的数量。

[runtime使用篇: Protocol相关](https://www.jianshu.com/p/cf3237859032)

[iOS组件化开发实践](https://www.jianshu.com/p/f472fa9f0616)

[IOS-组件化架构漫谈](https://www.cnblogs.com/oc-bowen/p/5885476.html)

[iOS组件化方案的几种实现](https://www.cnblogs.com/fishbay/p/7216084.html)