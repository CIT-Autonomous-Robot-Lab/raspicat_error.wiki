### 1

roscore をしようとしたら発生した。

エラー文
![image][pasted-2021.11.11-14.52.12.jpg]

WARNING: disk usage in log directory [/home/raspi-cat/.ros/log] is over 1GB. It's recommended that you use the 'rosclean’ command.

解決方法
```
rosclean purge
```

参考にしたサイト
 [LINK](https://answers.ros.org/question/195630/roscore-warning/) 