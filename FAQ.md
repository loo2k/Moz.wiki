## 如何自定义目录

一般情况下，我们不建议用户调整 moz 的目录结构。但你仍然可以通过以下方法配置自己的目录结构：

编辑 `moz.config.js` 配置，添加以下配置项，并根据自己的需要调整变量中的目录。

```javascript
module.exports = {
    // 开发目录
    app: 'app'，

    // 编译文件目录
    dist: 'dist',

    // 打包文件目录
    package: 'package',

    // 需要复制的静态文件
    static: [
        'app/css/**/*.css'
        'app/images/**/*',
        'app/fonts/**/*',
        'app/media/**/*',
    ],

    // 样式文件
    styleFiles: [
        'app/css/*.less',
        '!app/css/_*.less'
    ],

    // 模板文件
    tmplFiles: [
        'app/*.html',
        '!app/_*.html'
    ],

    // 脚本文件
    scriptFiles: [
        'app/js/**/*.js',
        '!app/js/**/_*.js'
    ],

    // 需要监听的样式文件
    styleFiles4Watch: [
        'app/**/*.less',
    ],

    // 需要监听的模板文件
    tmplFiles4Watch: [
        'app/**/*.html'
    ],

    // 需要监听的脚本文件
    scriptFiles4Watch: [
        'app/js/**/*.js'
    ]
}
```

*注：修改目录接口为隐藏功能，如有问题请留意 moz 的更新！*