# wxRobot启用

## 运行环境
- python3

## 准备
- pip3 install itchat
- pip3 install schedule  

## 启动命令
当前目录下执行
_python3 ./wx_robot.py_  

## 扫码登录
执行之后wxRobot下会生成二维码图片，然后扫码登录即可测试。

## 说明
`itchat`模块启动时候，`wx_robot.py`里面这段代码是控制是否每次需要重新启动，以及启动后回调事件
```
itchat.auto_login(hotReload=True,loginCallback=lc)
itchat.run()
```
