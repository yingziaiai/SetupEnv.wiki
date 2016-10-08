inux下命令“ll”是“ls -l"的别名。别名相当于windows里的快捷方式

http://www.cnblogs.com/sophine/archive/2012/04/26/2471188.html
ubuntu下的vi编辑：
:w  保存；
:w  filename 另存为filename；
:wq! 保存退出；
:wq! filename 注：以filename为文件名保存后退出；
:q! 不保存退出；
:x 应该是保存并退出 ，功能和:wq!相同


3.4 光标移动；

当我们按ESC进入Command模式后，我们可以用下面的一些键位来移动光标；

j 向下移动一行；
k 向上移动一行；

h 向左移动一个字符；
l 向右移动一个字符；

ctrl+b  向上移动一屏；
ctrl+f  向下移动一屏；

向上箭头    向上移动；
向下箭头    向下移动；
向左箭头    向左移动；
向右箭头    向右移动；

我们编辑一个文件时，对于 j、k、l和h键，还能在这些动作命令的前面加上数字，比如 3j，表示向下移动3行。

Ubuntu 更改文件夹权限及chmod详细用法 
http://blog.chinaunix.net/uid-21880738-id-1813031.html