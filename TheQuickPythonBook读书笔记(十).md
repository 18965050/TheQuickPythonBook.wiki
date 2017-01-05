## 标准库使用

- 通过sys.argv 获取输入参数

- optparse的使用

	```python
	from optparse import OptionParser
	
	def main():
	    parser = OptionParser()
	    parser.add_option("-f", "--file", dest="filename",
	                      help="write report to FILE", metavar="FILE")
	    parser.add_option("-x", "--xray", dest="xray",
	                      help="write report to FILE", metavar="FILE")
	    parser.add_option("-q", "--quiet",
	                      action="store_false", dest="verbose", default=True,
	                      help="don't print status messages to stdout")
	
	    (options, args) = parser.parse_args()
	
	    print ("options:",str(options))
	    print ("arguments:",args)
	main()
	```
- fileinput

### 让Python脚本在Unix环境可运行
1. 给脚本添加执行权限(chmod 命令)

2. 脚本开头添加 `#! /usr/bin/env python`

`if __name__ == "__main__"`: 如果脚本被直接调用, `__name__="__main__"`, 判断为真; 如果脚本被其他模块加载. `__name__="<模块名称>"`, 判断为假

## 文件系统
文件系统的操作包括两部分内容: 对文件的操作(读写)和对文件的管理(生成, 命名, 删除, 修改属性等)

### 路径和路径名

不同操作系统路径的差别

绝对路径和相对路径

### 基本操作
- os.getcwd(): 获取当前工作路径

- os.curdir: 当前路径. 等价于"."

- os.listdir(path): 列出当前文件夹中的文件

- os.path.join(path,*paths): 路径连接 

- os.path.split(path): 返回两个元素的tuple, 第一个是路径, 第二个是basename

- os.path.basename(path)

- os.path.isdir(path): 判断是否为路径

- os.environ: 获取环境变量

- os.path.exists/os.path.isfile/os.path.isdir

- os.chdir(path): 修改当前路径

- os.rename(oldname,newname): 重命名

- os.remove()

- os.makedir()

基本上可以看出: os模块关联对文件或目录操作; os.path 模块关联对路径操作

![文件系统操作-1](attachment/img/10/filesystem-operation-1.png)
![文件系统操作-2](attachment/img/10/filesystem-operation-2.png)

## 文件操作
- open(filename, mode, newline): 打开文件. mode默认为"r". mode不带"b"表示文本操作, 可用方法有readline()/writeline()等; 带"b"表示二进制操作, 可用read()/write()等方法. newline表示换行符, 不同操作系统换行符不一样

- <file句柄>.close()

- input(): 从标准输入(sys.stdin)读入

- sys.stdin/sys.stdout/sys.stderr

- 使用struct模块处理二进制

- 使用 pickle.dump()/pickle.load() 进行序列化/反序列化

- 使用shelve操作dict类型数据