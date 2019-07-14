# error: open("xxxxxx"): Filename too long
解决方法：\
执行：git config --global core.longpaths true\
–global是该参数的使用范围，只想对本版本库设置该参数，上述命令中去掉–global

# warning: LF will be replaced by CRLF in "xxxx"
解决方法：\
执行：\
1、rm -rf .git（如已执行git add .）\
2、git config --global core.autocrlf false\
3、git init\
4、git add .