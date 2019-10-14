Welcome to the xinglv wiki!

> * [他山之石](https://github.com/meetbill/x-lv/wiki/stone)

```
#base on :http://stackoverflow.com/questions/136168/get-last-n-lines-of-a-file-with-python-similar-to-tail
def tail(fpath, lines_2find=20):
    the_file = open(fpath)
    the_file.seek(0, 2)                         #go to end of file
    bytes_in_file = the_file.tell()
    lines_found, total_bytes_scanned = 0, 0
    while lines_2find+1 > lines_found and bytes_in_file > total_bytes_scanned:
        byte_block = min(1024, bytes_in_file-total_bytes_scanned)
        the_file.seek(-(byte_block+total_bytes_scanned), 2)
        total_bytes_scanned += byte_block
        lines_found += the_file.read(1024).count('\n')
    the_file.seek(-total_bytes_scanned, 2)
    line_list = list(the_file.readlines())
    return line_list[-lines_2find:]
```

相关实现
* [python-tail](https://github.com/kasun/python-tail)
* [获取文件 inode](https://github.com/meetbill/x-lv/wiki/inode)
* [tell & seek](https://github.com/meetbill/x-lv/wiki/tell_seek)