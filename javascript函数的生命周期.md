本博客关于函数相关概念，知识以es5标准为基准。

# 概念介绍
  在正式介绍函数的生命周期之前，先过一过与函数相关的概念

### 什么是执行环境栈
  当 js 引擎转入 js 脚本的可执行代码时(具体指全局环境创建和函数的调用)，引擎会创建一个执行环境，当前活动的多个执行环境会在逻辑上形成一个*栈结构*，这个逻辑栈的最顶层的执行环境称为当前运行的执行环境。通常只有最*顶层的执行环境*会被算法直接修改。如下图所示：

![执行环境栈](./img/function1/ecs_env.png)

### 执行环境的组成
  精确的来说，一个执行环境（有地方称执行上下文，后文简称 ec）包含一个 *词法环境*、*变量环境* 和 *this*，在执行环境刚创建的时候，词法环境和变量环境是同一个值，但是词法环境在代码的执行过程中是有可能改变的（与 `with` 语句和 `catch` 语句相关）。每次 `return` 都会退出当前执行环境，但是退出当前执行环境，词法环境却不一定会被销毁。

  > 词法环境：用于解析该执行环境内的代码创建的标识符引用。

  > 变量环境：用于保存由该执行环境内创建的绑定。

  简单来说，一个执行环境中的词法环境和变量环境一开始是对同一个对象的引用。词法环境用于解析，变量环境用于存储。而正因为是同一引用，对于存储于变量环境中的属性，词法环境也相应的存储着。

### 词法环境
  一个词法环境由一个*环境记录项*和可能为空的*外部词法环境引用*构成。当每次代码执行到*函数声明*，*with语句*，*catch语句*时，都会有一个新的词法环境被创建出来。那什么是环境记录项呢？

### 词法环境的环境记录项
  顾名思义，环境记录项记录着当前环境的一些数据。环境记录项又分为两类，*声明式环境记录项*与*对象式环境记录项*。
  通俗来讲：

  > 声明式环境记录项：用于保存变量声明的变量，函数声明的函数对象，函数参数以及 `catch` 语句。

  > 对象式环境记录项：用于保存将*标识符*与*具体对象的属性*绑定脚本元素，例如 `with` 语句和*全局对象*。

  我们可以简单的把环境记录项理解为 js 里面的对象，一个 key 对应一个 value。

## 函数对象的创建与函数调用的初始化过程

### 函数对象的创建
  当 js 引擎遇见函数表达式，函数生命，匿名函数的时候，准确来讲是遇见 `function` 关键字的时候（以es5为基准），会创建一个函数对象，如果是个匿名函数，如果没有立马调用，会被垃圾回收给销毁。如果是函数表达式或函数声明的方式，会以表达式或声明式的 name 在当前所在的 oc 的变量环境里面添加一个绑定。
  我们假定 `FormalParameterList` 为可选参数列表，`FunctionBody` 为函数体，`Scope` 为 词法环境 ，`Strict` 为布尔标记。

  + js 引擎会把函数参数（paramList）、函数体（functionBody）、和当前 oc 的词法环境（Scope）作为参数

  + 先创建一个 ECMAScript 原生对象（F），设定 F 的 `[[Class]]` 属性为"Function"。

  + 设定 F 的 `[[Call]]` 内部属性，这个 `[[Call]]` 才是函数调用时进行一系列初始化后最后进行调用的内部方法，在很多内部方法中都有用到。

  + 设定 F 的 `[[Construct]]` 内部属性，当 F 做为构造函数来使用时（也就是 `new F()`）,会调用这个 `[[Construct]]` 内部方法，然后在里面会调用 `[[Call]]` 内部方法。

  + 设定 F 的 `[[HasInstance]]` 内部属性，这个内部属性是为 `A instance B` 语句来准备的，当遇见 `instance` 语句时，会调用此方法，在内部判断 A 的 `__proto__` 和 B `prototype` 是不是同一个引用。

  + 设定 F 的 `[[Scope]]` 内部属性为 Scope 的值，`[[Scope]]` 属性是干嘛用的，没错，这就是作用域链的关键之处，每次函数调用的时候创建的词法环境的外部引用，就是根据这个内部属性拿到的，认祖宗😂

  + 声明一个 names 列表容器，然后把传入的参数的字符串匹配后从左到右的顺序放入到这个列表容器，你可以把 names 想象为一个数组，然后一个一个的 `push`。
  ```js
    // 可以用以下代码表示
    var params = 'arg1, arg2, arg3' // 形参字符
    var names = []
    var reg = /(,\s?)?([^,]+)/g
    var match

    while (match = reg.exec(params)) {
      names.push(match[2])
    }
    // names [arg1, arg2, arg3]
  ```

  + 设定 F 的 `[[FormalParameters]]` 内部属性为 `names`。

  + 设定 F 的 `[[Code]]` 内部属性为 `FunctionBody`。
  ```js
    // 我们可以写一个函数来获取函数体
    function getFunBody (fun) {
      const funStr = String(fun)
      const regOne = /{([^{|^}])*(.|\s)*}/g
      const regTwo = /[>|)].*/g
      const regThr = /[)].*[>]/g

      const complate = funStr.match(regOne)
      const omitted = funStr.match(regTwo)

      if (!complate && !omitted) return ''
      if (complate) {
        return complate[0].slice(1, complate[0].length - 1).trim()
      }

      if (omitted[0].match(regThr)) {
        return omitted[0].replace(regThr, '').trim()
      }
      return omitted[0].replace(/>|\)g/, '').trim()
    }
  ```

  +
# 例子

### with 语句理解声明式和对象式环境记录项
  ```javascript
    function test (arg1) {
      var outWith = 1
      with ({tt: 'tt'}) {
        var insertWith = 2
        console.log(tt, insertWith) // 'tt', 2
      }
      console.log(outWith, insertWith) // 1, 2
      console.log(tt) // Error: tt is not defined
    }
    test()
  ```

  从上面的例子可以看到，我们能在 `with` 语句外面拿到 `insertWith` 这个变量，这从函数作用域来看，是不可能的，在函数外面怎么可能拿到函数内部的一个变量？Are you kidding me? 这就是为什么需要一个*变量环境*和*词法环境*，原因如下：

  + 当 js 引擎执行到 `function test () { ... }` 的时候会创建一个函数对象并保持到全局环境的环境记录项（这里是对象式环境记录项，但与本测试案例无关）里面。

  + 当这个名为 test 的函数对象创建完成后，js 引擎继续执行直到遇见 `test()` ，这是一个函数调用，那么引擎会创建一个新的 ec，并入栈（执行环境栈）。

  + 当函数调用时，会初始化 `this` 关键字的值，初始化*词法环境*与*变量环境*。

  + 函数的初始化绑定，把所有的参数，变量声明等都放*变量环境*里面。

  + 当引擎遇见 `with` 语句时，会把 test 的词法环境存起来，新建一个词法环境，它的对象式环境记录项的绑定对象为为{tt: 'tt'}，并让 test 的词法环境作为外部词法环境引用，而变量环境不变，那么此时 oc 情况用 js 代码表示大概是：
    ```javascript
    var test = {
      // 词法环境
      LexicalEnvironment: {
        arg1: undefined,
        outWith: 1,
        insertWith: 2,
      },
      // 变量环境
      VariableEnvironment: {
        arg1: undefined,
        outWith: 1,
        insertWith: 2,
      }
    }

    var With = {
      LexicalEnvironment:{
        tt: 'tt',
        __proto__: test,
      }
    }
    ```
    这里的标识符解析与 js 对象的继承是类似的原理，但变量赋值的原理和 js 对象是不一样的。这个例子里面的俩 `log` 是打印，是个标识符解析的过程，只关乎词法环境。

  + 当引擎遇见 `insertWith = 2` 时，其实这个 insetWith 早已经在*初始化绑定*时给绑定到了 test 的变量环境里面，那么这里只不过把变量环境里面绑定 insertWith 的值从 undefined 变为了2。需要注意的是变量环境和词法环境本是同一个引用，可以参考 js 引用类型的概念。

  + 当引擎遇见第一个 `log` 时，我们知道，标识符的解析，也就是去拿到变量的时候是通过词法环境来作用的。而现在 oc 里面的词法环境是伪代码中的 With，所以此时所有的变量、属性都是可以拿到的，不论是 `test` 还是 `with` 自己的词法环境

  + 当引擎遇见第二三个 `log` 时，在词法环境层面上，当前 oc 的词法作用域已经恢复为原来的词法环境，而 `with` 语句里面的词法环境已经被销毁。那么 tt 这个属性已经随着 with 词法环境一起销毁了。结果当然是 1，2 和报错了。