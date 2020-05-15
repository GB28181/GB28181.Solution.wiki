
+ 来一起改warning吧，目前的warnings 主要有以下几类：

1， 变量声明了，但是没用，这一类comment掉，不要删，因为后续基本很多变量会用到。

2，culture 选项缺失，比如字符串比较时候，会警告，可以指定一个，不过我想，应该有一个可以配置全局culture的地方，发现，csproj,assembely，startup，三个地方都不行，看看大家有什么好办法，不然就要一个个改了。

3, getter,setter用法不合规范，这个按照标准的用法该就行了。

4, 大小写用法符合style约束。

5, CLR兼容性，我们只兼容C#不需要支持VB/F#。
 
6, Idispose接口使用不符合规范，没有控制好对于托管和非托管资源的释放关系，要修正过来，具体做法就是声明一个protected virtual Dispose( bool  isDisposeNative){}

7, 有一些引用到非托管资源的类，在出现异常的时候或者在某些逻辑流程里，没有办法正常释放的，会造成泄露，比如file/sem相关的，这种情况下最好使用using，或者捕获异常后手动释放。
