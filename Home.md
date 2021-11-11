### 1

roscore をしようとしたら発生した。

エラー文
https://user-images.githubusercontent.com/73636802/141247068-c2659988-9286-4703-860a-190c7f26c2d8.jpg

WARNING: disk usage in log directory [/home/raspi-cat/.ros/log] is over 1GB. It's recommended that you use the 'rosclean’ command.

解決方法
```
rosclean purge
```

参考にしたサイト
 [LINK](https://answers.ros.org/question/195630/roscore-warning/) 