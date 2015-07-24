### 异常处理备忘

* 处理路径为    

`try` -> `catch` -> `finally`->`try` -> `catch`    

* 之所以会出现循环 是因为如果`try`或`catch`中出现了`return`或`throw`时 要先执行`finally`之后再回到`try`或`catch`中执行`return`或`throw`    

* `return`和`throw`会改变程序执行路径

有以下代码段

    try {
        doSomething();
        return;
    } catch (Exception e) {
        throw e;
        // return;
    } finally {
        return;
    }

* `catch`中`throw e;`之后的`return;`永远不会被执行 
* 若`doSomething();`正常执行 则在执行下一句`return`之前先执行`finally`中的代码段 而其中的`return;`会使程序返回 `doSomething();`之后的`return;`将不会被执行
* 若`doSomething();`执行时抛出异常 则先执行`catch`中的代码段 但在`throw e;`执行之前 仍要先执行`finally`中的代码段 而其中的`return;`会使程序返回 `throw e;`将不会被执行 故`doSomething();`中抛出的异常会被忽略
* 所以 不要在`finally`中使用`return;`语句
* 如果`try`、`catch`和`finally`中存在`throw`或`return` 则`try` -> `catch` -> `finally`之后的语句将不会执行 否则继续执行

参考
* [http://blog.csdn.net/tiantiandjava/article/details/46777051](http://blog.csdn.net/tiantiandjava/article/details/46777051)
* [http://www.programmerinterview.com/index.php/java-questions/will-finally-run-after-return/](http://www.programmerinterview.com/index.php/java-questions/will-finally-run-after-return/)
* [http://www.cnblogs.com/hujunzheng/p/3817703.html](http://www.cnblogs.com/hujunzheng/p/3817703.html)