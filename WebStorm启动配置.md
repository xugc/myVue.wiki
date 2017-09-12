package.json中脚本启动命令：\
"scripts": {\
    "build":"webpack",\
    "start": "webpack-dev-server"\
}

webpack             编译静态文件打包命令\
webpack-dev-server  自动刷新命令\
webpack.config.js   webpack配置文件

工具栏Run>>Edit configurations,在配置标签页添加启动执行的脚本命令npm,选择执行build和start两个命令\
如图所示![run/debug config](https://github.com/xugc/myVue/blob/master/runconfig.png)

项目内容借鉴于[vue入门](http://blog.csdn.net/weixin_36185028/article/details/60479614)