

注意：webpack 本课程中暂时不用了，所以要把所有我总结的 webpack 相关技巧都总结到这一个文件之中。

### 重回 webpack

https://github.com/happypeter/modern-book/issues/21

### webpack 的介绍

- https://www.youtube.com/watch?v=TaWKUpahFZM


- webpack 最最最基本使用
  - 基本就是要一个 sass-loader 和 livereload 功能
  - doc/webpack-start.md
  - 问题：webpack 加载的都是 js 文件，所以不能加载 html
  - 如果 html 修改后不能 livereload 那么，实时刷新意义就不大了

参考这里：https://webpack.github.io/docs/tutorials/getting-started/

webpack 不但要全局安装，还要本地安装，不然启动


    webpack --progress --colors --watch


就会报错，说找不到一个 module 叫 'arr-diff' 。


要 livereload 的功能当然要

   webpack-dev-server --progress --colors

这样访问：


http://localhost:8080/webpack-dev-server/bundle

就可以看到 页面自动刷新了，但是即使是修改了 css 文件，页面也会刷新，不爽了。


如果在 index.html 里面添加

```html
    <script src="http://localhost:8080/webpack-dev-server.js"></script>
```
这样就可以直接访问

http://localhost:8080

也有 livereload 的。

### 页面要想不刷新就要用 HMR

http://webpack.github.io/docs/hot-module-replacement-with-webpack.html

>It’s LiveReload but for every module kind.

那是不是 jsx 文件也能不刷新页面了？


```js
webpack-dev-server --devtool eval --progress --colors --hot --content-base .
```
使用这样的命令，加上下面的 webpack.config.js 文件

```
var path = require('path');

module.exports = {
    entry: ['webpack/hot/dev-server', path.resolve(__dirname, 'entry.js')],

    output: {
        path: __dirname,
        filename: "bundle.js"
    },
    module: {
        loaders: [
            { test: /\.css$/, loader: "style!css" }
        ]
    }
};
```

css 每次修改后，都可以自动刷新了，但是 index.html 中无论怎么改都肯定是不行的。

顺便说一下，webpack-dev-server 命令执行的时候，是会去读 webpack.config.js 的。


### base64 url, goodbye css sprites

https://github.com/petehunt/webpack-howto

```js
 {test: /\.(png|jpg)$/, loader: 'url-loader?limit=8192'} // inline base64 URLs for <=8k images, direct URLs for the rest
    ]
```


### why webpack ?

>You might be familiar with tools such as LiveReload or Browsersync already. These tools refresh the browser(s) automatically as you make changes. HMR takes things one step further. In the case of React it allows the application to keep state. This sounds simple but it makes a big difference in practice.

http://survivejs.com/webpack_react/webpack_compared/

### inline image base64
http://christianalfoni.github.io/react-webpack-cookbook/Inlining-images.html


### webpack 下使用 source map ？

https://github.com/happypeter/modern-book/issues/12


### webpack-dev-server 配合 pushstate-server #2
https://github.com/happypeter/modern-book/issues/2


### webpack 基础知识学习

https://github.com/happypeter/modern-book/issues/3


### modern-book 自己一开始用的 webpack.config.js

```js
var path = require('path');
var node_modules = path.resolve(__dirname, 'node_modules');

config = {
    entry: ['webpack/hot/dev-server', path.resolve(__dirname, 'app/main.js')],
    output: {
        path: path.resolve(__dirname, 'build'),
        filename: 'bundle.js',
    },
    module: {
        loaders: [{
            test: /\.jsx?$/,
            loader: 'babel'
        },{
          test: /\.scss$/,
          loader: 'style!css!sass'
        }
        ]
    }
};

module.exports = config;
```