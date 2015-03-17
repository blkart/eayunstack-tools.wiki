# EayunStack 运维工具的详细设计

运维工具只做**检测**工作，**不做**管理工作。

## 命令介绍

### doctor

进行检查工作，如服务状态的检查，配置文件的检查等。

```
# docter --help
usage: doctor [--help] [--all] [--output FILE]
              {all, environment, cluster, stack}

COMMAND:
environment                   检查系统基本环境
cluster                       检查集群状态
stack                         检查 OpenStack 的状态
all                           检查所有状态，包括environment, cluster, stack,以及 stack 的所有相关配置文件

OPTION:
-h, --help                    显示本帮助信息
-o, --output PATH/FILENAME    输出错误配置文件及位置、服务名称和状态及所在节点，并保存到指定文件，须指定文件和路径
```

#### all

```
# eayunstack doctor all
检查所有状态，包括 environment, cluster, stack，以及 stack 的所有相关配置文件
```

#### environment

```
# eayunstack doctor environment [option]
```

```
OPTION:
-a, --all                      检查整个系统环境(默认选项)
-n, --name ENVIRONMENT         检查单独某个服务或组件的状态
                               {ntp, network, SELinux, disk}
```

#### cluster

```
# eayunstack doctor cluster [OPTION]
```

```
OPTION:
-a, --all                      检查所有集群的状态(默认选项) 
-n, --name CLUSTER             检查单个集群的状态
                               {mysql, rabbitmq, ceph, pacemaker}
```

#### stack

```
# eayunstack doctor stack [OPTION]
```

```
OPTION:
-a, --all                       检查整个 OpenStack 环境(默认选项)
--profile                       只检查 OpenStack 的配置文件是否正确，且是全部节点的配置文件
--service                       只检查 OpenStack 的服务状态，且是全部节点的服务
--controller                    只检查 controller 节点，可与 [--profile | --service] 配合使用
--compute                       只检查 compute 节点，可与 [--profile | --service] 配合使用
--network                       只检查 network 节点，可与 [--profile | --service] 配合使用
```
