#### EayunStack 运维工具的详细设计 -- doctor 命令

### 简介

该命令用来对EayunStack环境的配置及运行状态进行快速检查，便于环境维护人员在环境出现问题时对故障点进行快速定位，缩短故障排除的时间。该命令只负责检测工作，不对环境做任何修改，通过该工具确认故障点后，需要维护人员进行故障排除。

##### 命令格式

```
# eayunstack docter --help
usage: doctor [--help]
              {environment, cluster, stack, all}

COMMAND:
env           检查系统基本环境
cls           检查集群状态
stack         检查 OpenStack 的状态（包括各组件配置文件及服务运行状态的检查）
all           检查所有状态，包括environment, cluster, stack

OPTION:
-h, --help    显示本帮助信息
```

### 子命令介绍

  * env

  ##### 功能

  该子命令主要负责对EayunStack基础环境(environment)的检测，检测的对象及检测内容如下：

  |检测对象|检测内容|
  |-------|-------|
  |ntp|ntp服务运行状态|
  |network|各网卡状态及网络连通性|
  |selinux|当前模式及配置文件中所配置的模式|
  |disk|“/”文件系统的空间使用率|

  ##### 命令格式

  ```
# eayunstack doctor env [option]
```

  ```
OPTION:
-a, --all                      检查所有检测项
-n, --name ENVIRONMENT         检查单独某个服务或组件的状态
                               {ntp, network, selinux, disk}
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
-h, --help                     显示本帮助信息
```

  * cls

  ##### 功能

  该子命令主要负责对EayunStack环境中各集群运行状态的检测，检测的对象及检测内容如下：
  
  |检测对象|检测内容|
  |-------|-------|
  |mysql|mysql集群运行状态|
  |rabbit|rabbit集群运行状态|
  |ceph|ceph集群运行状态|
  |pacemaker|pacemaker集群运行状态|

  ##### 命令格式

  ```
# eayunstack doctor cls [OPTION]
```

  ```
OPTION:
-a, --all                      检查所有检测项
-n, --name CLUSTER             检查单个集群的状态
                               {mysql, rabbit, ceph, pacemaker}
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
-h, --help                     显示本帮助信息
```

  * stack

  ##### 功能

  该子命令主要负责对EayunStack环境中各OpenStack组件的配置文件的检查及服务运行状态的检测，检测对象及内容如下：

  |检测对象|检测内容|
  |-------|-------|
  |keystone|keystone配置文件；keystone相关服务运行状态|
  |glance|glance配置文件；glance相关服务运行状态|
  |neutron|neutron配置文件；neutron相关服务运行状态|
  |nova|nova配置文件；nova相关服务运行状态|
  |cinder|cinder配置文件；cinder相关服务运行状态|
  |ceilometer|ceilometer配置文件；ceilometer相关服务运行状态|

  > **重要**
  >
  > 不同角色的节点执行该命令时所检测的组件不同，例如在compute节点执行该命令，只对neutron及nova两个组件进行检测。

  ##### 命令格式

  ```
# eayunstack doctor stack [OPTION]
```

  ```
OPTION:
-a, --all                      检查所有检测项
--profile                      检查 OpenStack 的配置文件是否正确
--service                      检查 OpenStack 的服务状态
--controller                   检查 controller 节点，可与 [--profile | --service] 配合使用
--compute                      检查 compute 节点，可与 [--profile | --service] 配合使用
--ceilometer                   检查 ceilometer 节点，可与 [--profile | --service] 配合使用
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
-h, --help                     显示本帮助信息
```

  * all

  ##### 功能

  同时检查env, cls, stack对应的所有检测项

  ##### 命令格式

  ```
# eayunstack doctor all
```

  ```
OPTION:
-o, --output PATH/FILENAME     将输出信息保存到指定文件中
-h, --help                     显示本帮助信息
```

* * *

> #### 注：
> 检测工作分为**单节点**和**所有节点**的检测。此工具将在所有节点上进行安装。
> * 在 Fuel 节点上进行安装该工具：可以对所有节点进行检测，即本文所描述的所有功能。
> * 在各个节点上进行安装，分为下列情况：
>   * 在 controller 节点上安装，对 environment/stack 进行的检测是对执行命令的节点本身 (以下称“本的节点”) 进行检测，对 cluster 可以进行所有集群的检测。
>   * 在除 controller 节点之外的节点安装，只可以对 environment/stack 进行本地检查，且**不能**进行 cluster 的检查。
