[[简介（包括用法）|简介（包括用法）]] <-上一篇  [[回目录|Home]] 下一篇->[[1.3:函数式编程之闭包（closure）与兰布达（lambda）|函数式编程之闭包（closure）与兰布达（lambda）]]
<pre>在通常面相对象的语言中，“方法”一词暗指“成员方法”，
成员一词是相对主体而言的，是依赖于主体而存在的。静态方法也如此，其主体是类对象。
某个对象的成员方法为了能够访问主体对象的其它成员，
在执行时是需要依赖主体对象，即“this”的，
尽管我们写的代码访问成员是可以省略“this”的，
但那只是编译器能够自动识别我们敲的某个变量是“this”的另个成员，
要访问其它成员必须通过“this”，即使静态成员，实际也是“thisClass”这一主体的成员。
Java原生的Method，即方法函数的包装类，invoke()时不传入主体对象则无法执行，就是这个原因。
我们想要Method实例能传递并且被直接调用，需要他自己持有主体对象的引用，
即“this”（不访问“this”的方法限于篇幅不讨论了）。
所以一开始我自然是想到了扩展方法类的。
而原生的方法类，也就是java.lang.reflect.Method是不携带所属对象引用的。
不仅如此，而且还将整个类加final禁止扩展。
当时写这个工具的夔看到这个情形，先是想看下这个类是不是有接口描述，
我拿接口来实现也是可以的，但是没想到，虽然它实现好几个接口，
但唯独我们需要使用的invoke方法没有被接口描述！
然后试了用javassist扩展Method类都不行，当时一度愁煞夔了。
万幸的是，我在郁闷之用，下意识的打开IDE的“OpenType”窗口，键入“Method”碰运气，
还真在jdk中找到了一个具有与Method::invoke相同签名的方法的接口：
<strong>sun.reflect.MethodAccessor</strong>
所以可以认为没有代码侵入性。
当然，你们看名字也该猜到这个接口本来就是与Method有关系的。
其实Method类执行时就是要通过一个MethodAccessor接口的实现来完成的。
这里有一篇比较完整的讲解：<a href="http://www.cnblogs.com/onlywujun/p/3519037.html">寂静沙滩：深入研究Method::invoke()方法</a>
当然这并不是结束，
我发现如果要写个事件发送器，或者叫可侦听对象、
那么API就要写成addXxxListener( MethodAccessor listener )，
想必还是难以被大众接受。
甚至在将来的工作中都遭到同事抵触、领导的禁用。
好的，我花了大约两个星期的时间尝试不使用最后的大招
AOP by Instrumentation来制造包装Method的方式。
听起来很傻？嗯哼我刚才讲过了，Java中的Method不能携带“this”，
addXxxListener( &#60X&#62 listener )，这个X如果用Method，因为不能直接执行，
所以发送者拿它是无法执行发送任务的。
而如果把接收者用Object变量一起传递，使用时显然也是繁琐到无法令人接受的。
当然，谁都随手写一个同时携带二者的类，但这样产生了代码侵入，
世界上应该已经有很多个Java的事件机制实现，
但是他们彼此不能兼容，要兼容得写封装或适配类。
这时我们就感觉到“规范”的重要性了。
我某夔既然敢在网上公开的秀这个，凭的就是产生的是原生的Method类。
调用起来代码不需要被侵入。

当时虽然知道MethodAccessor的原理机制，但并没有找到给Method替换MethodAccessor的方法，
就在我已经开始动手写Instrumentation的ClassFileTransformer时又想了想……
Method对象都不是现成的，是调用反射才即时生成的，
那个没有代码的ReflectionFactory，
看名字显然是反射机制的关键部件，门面上那个反射类没有制造Method的方法，也许它有呢？
上网搜了一下，果然有一篇利用它不调用构造函数就创建类实例的文章，
心说这个好神，我要的有门了。
然后在Eclipse里面Ctrl+O，看到了它的setMethodAccessor方法，还是public的，
OK，写一个几行的case一试，成功来的太突然。
原来方法是可以直接通过更换MethodAccessor来改变逻辑的，
也就是说ReflectionFactory可以直接给Method做AOP！
任何人可以随手写一个MethodAccessor，
然后替换某个方法原本的MethodAccessor来实现AOP，
优点是不用导入任何第三方库，简易程度极高，
缺点是必须调用改装过的Method的实例，
而不能修改某个类的方法定义。
诸位同学以后面试可以拿这个给自己加分喔！

后来又有个小障碍，就是我发现对于某个给定方法，
反射出的所有实例是共享一个MethodAccessor的，相当于静态的，
（虽然代码写的是没用static，看上去不是静态的），
于是又多写了一个步骤，就是把Method做了复制（还是用ReflectionFactory）。
本来代码挺少，实现这个消除共享MethodAccessor的逻辑多写了大概百十来行的样子。
</pre>
[[简介（包括用法）|简介（包括用法）]] <-上一篇  [[回目录|Home]]  下一篇->[[1.3:函数式编程之闭包（closure）与兰布达（lambda）|函数式编程之闭包（closure）与兰布达（lambda）]]