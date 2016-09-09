# Reddit的简单模仿
在这一章中，我们将会构建这样一个应用：它允许用户在我们的Web应用中发布一篇文章，包括标题和链接，用户可以对这些发布的文章投票。这和早期的[Reddit](https://www.reddit.com/)或者[Product Hunt](https://www.producthunt.com/)这两个网站有点像。
通过这个简单的应用，我们将会学习到Anuglar2的主要精华部分，包括以下：
* 自定义组件
* 接收用户表单输入
* 向视图渲染一组对象
* 阻断用户的点击事件并且做出响应

完成本应用你将会对如何构建一个Angular2有一个不错的了解。
这是该应用完成后的截图：

![First_app_completed](https://raw.githubusercontent.com/Wayne1234/pics-for-wiki/master/first_app_completed.png)


操作说明：用户在上方两个输入框中填写文章的标题和链接，点击submit，然后用户就可以给这个文章点赞或者点反对。每一篇文章都有一个分数，我们觉得有用的文章就可以点赞。

在这个项目以及整本书中，我们将会使用TypeScript。TypeScript是JavaScript ES6的一个超集。我们在这个章节中并不会非常深入地讨论TypeScript，但是如果你对ES5（现在主流的JavaScript标准）/ES6（ES2015，未来的JavaScript标准）比较熟悉的话，理解这一章节不会有什么问题。我们将会在后面的章节对TypeScript做详细的讨论，因此对于一些新的语法感到困惑也不必担心。

# 开始我们的应用
## TypeScript的安装
要使用TypeScript，你需要安装Node.js。安装Node.js有很多方法，你可以去[Node.js](https://nodejs.org/en/download/)的官网查看.
> Note:是不是一定要使用TypeScript？这倒不一定，但是我们建议还是使用TypeScript。Angular2的确有ES5的API，但是Angular2本身是用TypeScript写的并且大多数开发者也都在用。我们使用TypeScript是因为在Angular2中它更加方便简单。

你安装好Node.js之后，下一步就是安装TypeScript，确保你安装的Node.js是1.7版本或者更高的。安装TypeScript请打开控制台输入下面的命令：

`$npm install -g typescript`

> Note:ng-book2中的命令是`npm install -g 'typescript@1.9.0-dev.20160409' `，经测试该命令行安装失败。这里的-g是全局安装的意思，typescript将会被安装到根目录中，使用的时候需要用require命令。相对的还有本地安装，本地安装时你要先建一个工程目录，在该目录下打开控制台，然后输入`npm install typescript`，在这个目录下就会出现一个node_modules的子目录，所有通过npm安装到本地的库、依赖包等都会出现在这个目录中。npm是Node.js的一部分，如果你发现你安装完Node.js之后没有npm，那么检查一下你下的Node.js版本，确保其中包含了npm。


> Warn：本书所有的命令行都是在Linux/OS X环境下的，我们推荐你安装[Cygwin](https://www.cygwin.com/),这样就能在windows下使用和Linux/OS X中一样的命令了。不想安装Cygwin也可以，我会在需要注意的地方标注windows下需要使用什么命令来达到相同的效果。

## 样例项目
现在你已经有了开发环境，那我们就开始写第一个Angular2应用，打开本书附带的代码，在控制台中进入到first_app/angular2-reddit-base这个目录中

`$cd first_app/angular2-reddit-base`

>Note:cd代表change directory，你在Mac下还可以用这样的方法：

> 1. 打开Terminal

> 2. 输入cd，不要按回车键

> 3. 在Finder中找到angular2-reddit-base这个文件夹，拖到Terminal中

> 4. 按下回车键，这样你就进入了这个目录

接下来我们要安装所有的依赖，在控制台中输入：

`$npm install`

>Note：我们在配置文件中已经写了本工程需要的所有依赖，npm install命令会让npm去配置文件中查找我们的工程需要哪些包，然后会将这些包下载到node_modules中，后面我们会讲这些配置文件是如何写的，现在你只需要关注Angular2本身即可。

在根目录下创建一个index.html文件，然后添加下面这些代码：

```
<!doctype html>
<html>
<head>
    <title>Angular 2 - Simple Reddit</title>
</head>
<body>
</body>
</html>
```

你的angular2-reddit-base目录应该有下面这些文件：
```
|-- README.md            // 有用的README帮助文件
|-- index.html           // 你刚刚创建的index.html
|-- index-full.html      // 样例index.html文件
|-- node_modules/        // 安装的所有依赖
|-- package.json         // npm配置文件
|-- resources/           // 资源文件，包含图片，字体等
|-- styles.css           // css样式
|-- tsconfig.json        // 编译配置文件
|-- tslint.json          // 代码风格标准
```

##Angular2的依赖
Angular2依赖以下这些js文件：
* es6-shim
* zone.js
* reflect-metadata
* SystemJS

>Warn:你不必深入理解这些依赖，但是你需要将这些文件引入到你的index.html文件中，如果你不想了解这些依赖的话就直接跳过好了。

添加以下代码到你的index.html文件中：
```
<script src="node_modules/es6-shim/es6-shim.js"></script>
<script src="node_modules/zone.js/dist/zone.js"></script>
<script src="node_modules/reflect-metadata/Reflect.js"></script>
<script src="node_modules/systemjs/dist/system.src.js"></script>
```

>Note:注意到这些js文件都是从node_modules中加载的，npm install之后就会有这个文件夹，如果你没有这个文件夹，请确保你在输入npm install时，你所在的目录是angular2-reddit-base这个目录。

###ES6 Shim
Shim即垫片的意思，ES6提供了很多垫片使得现在的大多数JavaScript引擎尽可能符合ECMAScript 6标准。当然对于较新版本的Safari，Chrome浏览器等，Shim是不需要的，但是对于一些老版本的IE则是必须的。

>Note：shim究竟是什么？可能你听说过shims和polyfills这两个概念，Shim是使得多种浏览器行为一致的代码。可以查看[ES6 Compatibility Table](https://kangax.github.io/compat-table/es6/)，并不是每一个浏览器都完整支持所有的ES6特性，使用不同的Shims可以让我们在不同浏览器中调用统一的方法。关于polyfills和shims的区别可以查看：[What is the difference between a shim and a polyfill](http://www.2ality.com/2011/12/shim-vs-polyfill.html)

###Zones
Zone.js，它描述JavaScript执行过程的上下文，可以在异步任务之间进行持久性传递，它类似于Java中的TLS（thread-local storage: 线程本地存储）技术，zone.js则是将TLS引入到JavaScript语言中的实现框架。这儿话题比较难懂，你可以直接忽略它。

###Reflect Metadata
Angular本身是用TypeScript写的，并且它为添加metadata提供了注解，粗略地说，reflect-metadata包就是一个让我们使用metadata的polyfill。

###SystemJS
模块加载器，帮我们创建模块，解决依赖问题。模块加载在浏览器端是相当复杂的，SystemJS则帮我们简化了这个过程。

##所有依赖加载完成后
现在我们已经添加了所有的依赖，index.html应该像下面这样：
```
<!doctype html>
<html>
<head>
    <title>Angular 2 - Simple Reddit</title>
    <!-- Libraries -->
    <script src="node_modules/es6-shim/es6-shim.js"></script>
    <script src="node_modules/systemjs/dist/system.src.js"></script>
    <script src="node_modules/rxjs/bundles/Rx.js"></script>
    <script src="node_modules/angular2/bundles/angular2.dev.js"></script>
</head>
<body> </body>
</html>
```

##添加CSS
在\<head>中添加如下代码即可，我们使用[Semantic UI](http://www.semantic-ui.cn/introduction/getting-started.html)，Semantic UI是一个CSS框架，类似于Foundation和Twitter的Bootstrap，在resources文件夹中有这个css文件。
```
<link rel="stylesheet" type="text/css" href="resources/vendor/semantic.min.css">
<link rel="stylesheet" type="text/css" href="styles.css">
```

# 第一个TypeScript文件
现在我们创建第一个TypeScript文件。在根目录下新建一个名为app.ts的文件，并且添加以下内容：

>Note：注意到我们的TypeScript文件的后缀是.ts而不是.js，这是因为我们的浏览器还不能够解析TypeScript文件，我们需要将.ts文件编译成.js才能使用。

```
import { bootstrap } from "@angular/platform-browser-dynamic";
import { Component } from "@angular/core";

@Component({
    selector: 'hello-world',
    template: `
<div>
Hello world
</div>
 `
})
class HelloWorld {
}
bootstrap(HelloWorld);
```
这个代码片段可能一开始会看起来有点可怕，但是不用担心，我们将会一步步分析这段代码。
TypeScript是一种类型化的JavaScript。为了在浏览器中使用Angular，我们需要告诉TypeScript的编译器去哪儿找这些类型文件。文件开头的申明指出了类型文件（后缀名为d.ts）的路径。

> 当使用一个外部JavaScript库时，就需要使用一个声明文件（declaration file：.d.ts）来描述这个库中各个函数的接口等等，如果你不理解这个部分也没有关系，一般来讲很多常用的库都已经有人写好了相应的d.ts文件，而且自己写d.ts文件也不是很麻烦，可以查看typescript官方网站了解更多内容。

import这个关键词定义了我们将要使用的组件，我们在这个文件中引入了两个组件：Component和bootstrap。我们从“@angular/core”中引入Component组件。这个“@angular/core”就告诉了编译器去哪儿查找这个依赖项。类似的，我们从“@angular/platform-browser-dynamic”中引入了bootstrap组件。

注意到，这个import语句的形式是import{things} from wherever。在{things}这个部分，我们所做的部分被称为解构，解构是ES6提供的一个特性，我们后面会有更详细的讨论。（可以参见阮一峰的ES6教程中关于解构的这一章节做一个初步的了解：[ECMAScript6：变量的解构赋值](http://es6.ruanyifeng.com/?search=%E8%A7%A3%E6%9E%84&x=0&y=0#docs/destructuring)）

import这个特性和Java中的import或是Ruby中的require很像：即将其他组件拉过来，添加到本文件的依赖中，从而使这些组件可以为我们所用。

##写一个组件
Angular2最核心的一大思想就是组件化。

在我们的Angular应用中，我们通过写HTML的标签来构造我们的交互式应用。但是浏览器只知道少数的一些标签：比如<select>或者是<form>或者是<video>，浏览器的开发者已经给这些标签的功能都做了定义，但是如果我们想教浏览器识别出一些新的标签呢？要是我们想用一个<weather>标签来展示天气呢？或者如果我们想用<login>标签来创建一个登陆面板。

这就是组件背后的思想：我们教浏览器识别出这些有着新功能的新标签。

>Note：如果你了解过Angular 1的话，组件其实就是directives的新版本。

当我们的组件写好了，我们就可以在HTML文件中用这样的方式来使用我们的组件：
```
<hello-world></hello-world>
```

那么，我们究竟该怎么定义一个新的组件呢（废话真是多啊，这外国佬写的书）？一个基本的组件要有两个部分：
1. 组件注释
2. 组件的类定义

让我们一个一个来看，如果你常写JavaScript的话，你会对下面这种申明方式感到一丝疑惑：

```
@Component({
    //  ...
})
```

这是怎么回事？如果你有Java的基础的话，你就会比较熟悉：这些都是注释。把注释当成是加到你代码的metadata，当我们使用@Component的时候，我们将HelloWorld这个类“装饰”成了一个组件。

我们需要给这个@Component配置选择器(selector)的值为hello-world，这样我们就能在HTML文件中使用<hello-world>这个标签了。

```
@Component({
    selector:'hello-world'
})
```

如果你对CSS的选择器，XPath，或者JQuery的选择器比较熟悉的话，你就会知道有很多的方法来配置一个选择器。Angular采用了它自己独有的一种方式来添加选择器，我们后面会讲道这个部分。到这里，你只需要知道我们定义了一个新的标签。

这个选择器的属性同时也告诉了这个组件将会使用哪个DOM元素，只要在HTML模板中使用了这个标签，最终就会使用这个组件类来编译。

##添加一个模板
我们可以给我们的组件通过加一个template选项的方式来添加模板：
```
@Component({
    selector:'hello-world',
    template:`
        <div>
            Hello world
        </div>
    `
})
```
注意到我们在反引号（`...`）中定义了我们模板，这是ES6中的一个新的特性，它允许我们写多行的HTML模板字符串，它让我们在代码中添加HTML模板更加方便。

>Note：我们应该在我们的代码中写模板文件吗？答案是看情况。很长一段时间以来，开发者都认为，代码和模板应该分开。尽管这可能对某些开发团队而言是一件比较容易的事情，但是对于某些项目来讲，这就有点过了，有时候会不得不在很多文件之间跳转。

>个人认为，如果模板比较短小（不是完整的一个页面）的话，我倾向于将这个模板放在代码一起（也就是写在.ts文件中），我可以同时看到代码逻辑和呈现效果，这样可以让我很容易理解他们是如何交互的。

>把代码和模板放一起最大的缺点就是很多编辑器并不支持模板中代码的高亮，我们希望可以看到更多的编辑器支持代码高亮。

