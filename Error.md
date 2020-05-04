## 错误系统

错误系统是一种代替传统的直接定义错误信息的形式的错误设置、管理、处理的系统。

### 继承错误模板类

如果你想要在一个类中使用错误系统，你必须继承错误模板类`ErrorTemplate`， 对于你编写的算法类，由于已经继承了算法母类`Algorithm`而无法继承错误模板类，但是请不要担心，在算法母类中，我已经继承了`ErrorTemplate`类，你不需要再继承了。

#### 设置错误id内部类

在错误要发生的类中，创建一个叫`ErrorNumber`的公开的内部静态类，里面创建若干个静态的公开整型变量，变量的名称就是你对错误的简短描述，id值在一个类中应该是唯一的，比如说:

```java
public class Matrix
{
    public static class ErrorNumber
    {
        public static int MatrixSizeNotMatch = 1;
        public static int ColumnAndRowNotMatchAtTwo = 2;
        public static int ColumnAndRowNotMatch = 3;
        public static int NotIncrementalSeries = 4;
        public static int NotTwoRow = 5;
    }
}
```

#### 初始化错误

初始化错误要设置三个值，一个值是上面提到的错误id，你可以采用访问内部静态类的形式来选择你想要传入的id，另外一个是错误所属于的类，如果就是本来的话，你可以传入`this.getClass()`，如果是其它类，将this替换即可；再一个是这个错误所要添加的错误列表，由于你继承了错误模板类，所以你类中自带一个全局错误列表类变量`errorList`，直接传入即可，以后这个错误的动作就和这个列表有关了，你可以看作是本类中错误的集合；还有一个不是值，但是也需要自定义，就是错误触发处理函数，这个函数将在你触发错误之后执行。初始化一个错误可以是这样的：

```java
Error error = new Error(ErrorNumber.MatrixSizeNotMatch, this.getClass(), errorList) {
            @Override
            public void errorReport() {
                System.out.println("Have different row number or column number!");
            }
        };
```

可以看到，这个错误的对象名称为error，错误id为`ErrorNumber.MatrixSizeNotMatch`，它属于本类，当它被触发时，打印一句话。

## 触发错误

如果你想要触发一个错误，你可以使用错误列表类中的`enableError(Class thisClass, int id)`来触发，你必须填入错误所属类与id，触发时错误中的`enable`将被设置为`true`，同时，系统将自动运行改错误所对应的处理函数，当然还有更自由的触发方式，具体的请看JavaDoc。你可以这么写触发语句:

```java
errorList.enableError(this.getClass(),ErrorNumber.ColumnAndRowNotMatchAtTwo);
```

如果你的错误对象是全局的，也就是在errorInt()之外定义的，你还可以采用下面的方法直接触发错误：

```java
error.enable();
```

## 收集错误

我们来看看下面的例子：

```java
public class ErrorExample {
    static final int[][] data = {{1,1,2},{1,2,0},{1,1,3},{1,23,3}}; //一个4*3的整型二维数组
    static final int[][] data1 = {{1,1,2},{1,0,1},{1,1,3}}; //一个3*3的整型二维数组

    public static void main(String[] arg)
    {
        Matrix matrix1 = new Matrix(data);  //用数组初始化矩阵
        Matrix matrix2 = new Matrix(data1); //用数组初始化矩阵
        matrix1.addWith(matrix2); //把矩阵1和矩阵2相加，结果必然出错，因为它们的大小不同
        ErrorList errorList = matrix1.getErrorList(); //获取执行后的错误列表对象

        List<Error> errors = errorList.getEnableError(); //获取执行后的已经被触发的错误列表
        for(Error error: errors) //遍历错误列表
        {
            if(error.id == Matrix.ErrorNumber.MatrixSizeNotMatch) //如果发现有被触发的错误中有一个是叫MatrixSizeNotMatch的
            {
                System.out.println("we got an MatrixSizeNotMatch error!");//打印提示
            }
        }
    }
}

```

我们把两个不一样大小的矩阵相加，毫无疑问，是会发生错误的，在Matrix类中，我把这个错误定义为了`MatrixSizeNotMatch`，具体的逻辑代码在[这里]()。

我们先用矩阵中的`getErrorList()`方法获取到运算过程中产生的错误列表，再获取已经被触发的错误，遍历它们，通过错误的id确定它们的身份，然后执行相应的操作。