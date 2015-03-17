# EayunStack 运维工具的详细设计

运维工具只做**检测**工作，**不做**管理工作。

## 命令介绍

### doctor

进行检查工作，如服务状态的检查，配置文件的检查等。

#### environment

```
# eayunstack doctor environment [option]
```

```
OPTION:
-a, --all                      检查整个系统环境(默认选项)
-n, --name <environment>       检查单独某个服务或组件的状态
                               {ntp, net, SELinux, disk, TimeSync}
-o, --output <path/filename>   输出错误配置文件及位置、服务名称和状态及所在节点，并保存到指定文件，须指定文件和路径
```

#### cluster

```
# eayunstack doctor cluster [OPTION]
```

```
OPTION:
-a, --all                      检查所有集群的状态(默认选项) 
-n, --name <cluster>           检查单个集群的状态
                               {mysql, rabbitmq, ceph}
-o, --output <path/filename>   输出错误配置文件及位置、服务名称和状态及所在节点，并保存到指定文件，须指定文件和路径
```

#### stack

```
# eayunstack doctor stack [OPTION]
```

```
OPTION:
-a, --all                       检查整个 OpenStack 环境(默认选项)
--file                          只检查 OpenStack 的配置文件是否正确，且是全部配置文件
--service                       只检查 OpenStack 的服务状态，且是全部服务
--name <service | component>    与 --file 或 --service 结合使用，可以只检查某个组件的配置文件或服务状态
                                {keystone, nova, glance, neutron, ceph, ....需要完善}
-o, --output  <path/filename>   输出错误配置文件及位置、服务名称和状态及所在节点，并保存到指定文件，须指定文件和路径
```
