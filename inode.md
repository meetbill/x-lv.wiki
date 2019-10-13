## 如何获取文件 inode
> shell
```
ls -il
```
> python
```
os.stat 系统调用时用来返回相关文件的系统状态信息的


os.stat() 形参接收一个包含路径的文件名，其返回值有 10 个，列表如下：

返回属性	解释
st_mode	    inode 保护模式
st_ino	    inode 节点号
st_dev	    inode 驻留的设备
st_nlink    inode 的链接数
st_uid      所有者的用户 ID
st_gid      所有者的组 ID
st_size	    普通文件以字节为单位的大小
st_atime    最后一次访问的时间
st_mtime    最后一次修改的时间
st_ctime    文件创建时间

如果想要访问文件的相关信息，则可直接通过点语法获取。例如，若要获取某个文件的大小，则如下即可：
os.stat('utils.py').st_size
```
