# EayunStack 运维工具的详细设计 -- doctor 子命令

运维工具只做**检测**工作，**不做**管理工作。

## 命令介绍

### doctor

进行检查工作，如服务状态的检查，配置文件的检查等。

```
# eayunstack docter --help
usage: doctor [--help]
              {environment, cluster, stack, all}

COMMAND:
environment                   检查系统基本环境
cluster                       检查集群状态
stack                         检查 OpenStack 的状态（包括各组件配置文件及服务运行状态的检查）
all                           检查所有状态，包括environment, cluster, stack,以及 stack 的所有相关配置文件

OPTION:
-h, --help                    显示本帮助信息
```

### 子命令介绍

  * env

  ```
# eayunstack doctor env [option]
```

  ```
OPTION:
-a, --all                      检查整个系统环境
-n, --name ENVIRONMENT         检查单独某个服务或组件的状态
                               {ntp, network, SELinux, disk}
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
```

  * cls

  ```
# eayunstack doctor cls [OPTION]
```

  ```
OPTION:
-a, --all                      检查所有集群的状态
-n, --name CLUSTER             检查单个集群的状态
                               {mysql, rabbitmq, ceph, pacemaker}
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
```

  * stack

  ```
# eayunstack doctor stack [OPTION]
```

  ```
OPTION:
-a, --all                       检查整个 OpenStack 环境
--profile                       只检查 OpenStack 的配置文件是否正确，且是全部节点的配置文件
--service                       只检查 OpenStack 的服务状态，且是全部节点的服务
--controller                    只检查 controller 节点，可与 [--profile | --service] 配合使用
--compute                       只检查 compute 节点，可与 [--profile | --service] 配合使用
--network                       只检查 network 节点，可与 [--profile | --service] 配合使用
-o, --output PATH/FILENAME      将输出信息保存到指定文件中
```

  * all

  ```
# eayunstack doctor all
检查所有状态，包括 environment, cluster, stack，以及 stack 的所有相关配置文件
```

* * *

> #### 注：
> 检测工作分为**单节点**和**所有节点**的检测。此工具将在所有节点上进行安装。
> * 在 Fuel 节点上进行安装该工具：可以对所有节点进行检测，即本文所描述的所有功能。
> * 在各个节点上进行安装，分为下列情况：
>   * 在 controller 节点上安装，对 environment/stack 进行的检测是对执行命令的节点本身 (以下称“本的节点”) 进行检测，对 cluster 可以进行所有集群的检测。
>   * 在除 controller 节点之外的节点安装，只可以对 environment/stack 进行本地检查，且**不能**进行 cluster 的检查。
