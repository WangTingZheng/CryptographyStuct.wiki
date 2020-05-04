## 开始

### 配置IDEA

首先你需要开启Maven的一项设置，以确保你能正常得下载依赖包。前往:

> Setting -> Build Execution, Deployment -> Build Tools -> Maven

勾选上下面这个选项

- [x] Always update snapshots

### 安装一些插件

到IDEA的插件窗口搜索安装下面的插件，虽然不安装也能用，但是最好还是按一下

- [ ] Git Commit Template: 在commit窗口格式化输入提交的信息
- [ ] Gitee: 登录码云，在上传代码的时候有用

### 升级框架

如果你需要升级框架，请修改`pom.xml`里的下面一块代码块:

```xml
<dependencies>
    <dependency>
        <groupId>com.wangtingzheng.cryptography</groupId>
        <artifactId>CryptographyStuct</artifactId>
        <version>1.1.7</version>
    </dependency>
</dependencies>
```

你只需要修改`<version>1.1.7</version>`内的值到为你需要的值就好了，jar包的发布，你可以在[Github Package](https://github.com/WangTingZheng/CryptographyStuct/packages)查看。



