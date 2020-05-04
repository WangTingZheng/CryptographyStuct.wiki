## 编写自己的加密算法

为了使代码同一，我编写了一个模板类`Algorithm`，你只需要继承它，然后实现里面的抽象函数就行了。此外，你还需要首先错误系统中的抽象函数，如果你需要的话，不需要的话就不用，具体的可以看这里[Error](./Error) 。

你继承了之后，应该是这么个情况：

```java
public class App extends Algorithm {

    public App(Matrix messageSpace, Matrix cipherSpace, Matrix keySpace) {
        super(messageSpace, cipherSpace, keySpace);
    }

    public App(String message, String cipher, int[][] key) {
        super(message, cipher, key);
    }

    public App(String space, int[][] key) {
        super(space, key);
    }

    @Override
    public void decoding() {
        
    }

    @Override
    public void encoding() {

    }

    @Override
    public boolean checkMessageSpace() {
        return false;
    }

    @Override
    public boolean checkCipherSpace() {
        return false;
    }

    @Override
    public boolean checkKeySpace() {
        return false;
    }

    @Override
    public void errorInit() {

    }
}
```

其中构造函数至少要选择一个，至于选择哪些，就看你的需要了。你接下来的工作就是重写上面的所有函数，每个函数的具体任务的说明，我已经写在了代码的注释上了，你可以点击[此处](https://github.com/WangTingZheng/CryptographyStuct/blob/master/src/main/java/com/wangtingzheng/cryptographystuct/algorithm/Algorithm.java)查看。当然你可以离线查看，前提是你要安装了我的框架包，如果安装了，你只需要在按住Ctrl键的同时点击代码中的`Algorithm`字段，就可以看到源代码了，这里就不再赘述。