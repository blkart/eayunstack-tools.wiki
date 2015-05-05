## EayunStack 运维工具详细设计 -- 关于 manage 子命令

manage 子命令主要实现对 EayunStack 环境一些特殊对象的管理，详情请看[这里](https://github.com/eayunstack/eayunstack-tools/wiki/%E8%AF%A6%E7%BB%86%E8%AE%BE%E8%AE%A1#%E5%90%84%E5%91%BD%E4%BB%A4%E5%85%B7%E4%BD%93%E5%8A%9F%E8%83%BD)。

命令的使用：

```
# eayunstack manage --help
usage: eayunstack manage [-h]
                         {instance, volume, image, evacuation}

COMMANDS:
instance            管理错误的虚拟机
volume              管理错误的卷
image               上传 AMI 镜像
evacuation          对 compute 节点进行故障迁移

OPTIONS:
-h, --help          显示帮助信息
```

### instance

错误的虚拟机有时无法删除，因此该运维工具提供管理错误虚拟机的功能。

命令的使用：

```
# eayunstack manage instance --help
usage: eayunstack manage instance [-h] [-l] [-d]

OPTIONS:
-l, --list          列出错误的虚拟机
-d, --delete        删除指定的错误虚拟机
-h, --help          显示帮助信息
```

### volume

同虚拟机一样，错误的卷有时无法删除，因此该运维工具提供错误卷的管理功能。

命令的使用：

```
# eayunstack manage volume --help
usage: eayunstack manage volume [-h] [-l] [-d]

OPTIONS:
-l, --list          列出错误的卷
-d, --delete        删除指定的错误卷
-h, --help          显示帮助信息
```

### ami

对上传 AMI 镜像的命令进行封装，使用更简单。所上传的镜像是 public 的，如想修改，须手动解决。

命令的使用：

```
# eayunstack manage ami --help
usage: eayunstack manage ami [-h] 
                                [--kernel-file <FILENAME>]
                                [--initrd-file <FILENAME>]
                                [--image-file <FILENAME>]
                                [-n, --name <IMAGE_NAME>]

Optional arguments:
--kernel-file <FILENAME>
--initrd-file <FILENAME>
--image-file <FILENAME>
-n, --name <IMAGE_NAME>
-h, --help 
```

### evacuation

为故障的 compute 节点提供 Evacuation 功能，也就是故障迁移。

命令的使用：

```
# eayunstack manage evacuation --help
usage: eayunstack manage evacuation [-h]

...
```