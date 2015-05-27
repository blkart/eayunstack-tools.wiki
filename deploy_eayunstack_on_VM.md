## 虚拟机环境下部署EayunStack

### 环境需求

* 物理服务器1台（内存大于等于32G，硬盘大于等于1T）
* CentOS7系统安装介质
* EayunStack环境安装介质

### 虚拟环境搭建

* 在物理机（以下简称**宿主机**）上安装CentOS7操作系统（Minimal）

* 登录CentOS7系统，将系统安装介质挂载为本地YUM源mzcwlong@vip.qq.com

* 安装"Virtualization Host"软件包组

  ```
  # yum -y groupinstall "Virtualization Host"
  ```

* 启动libvirtd服务

  ```
  # systemctl start libvirtd
  # systemctl enable libvirtd
  ```

* 本地系统安装virt-manager，连接服务器

  ```
  # yum -y install virt-manager
  ```

* 为宿主机与外部通信的网卡配置网卡桥接

  * 备份当前物理网卡配置文件

    ```
    # mv /etc/sysconfig/network-scripts/ifcfg-eth0{,.bak}
    ```

  * 创建桥接网卡配置文件

    ```
    # vim /etc/sysconfig/network-scripts/ifcfg-br0
    DEVICE=br0
    NAME=br0
    BOOTPROTO=static
    ONBOOT=yes
    TYPE=Bridge
    IPADDR=192.168.1.6
    NETMASK=255.255.255.0
    GATEWAY=192.168.1.1
    DNS1=8.8.8.8
    ```

  * 创建物理网卡配置文件

    ```
    # vim /etc/sysconfig/network-scripts/ifcfg-eth0
    DEVICE=eth0
    BOOTPROTO=none
    ONBOOT=yes
    BRIDGE=br0
    ```

* 创建虚拟网络

  > ###### 注意
  > 该操作通过virt-manager工具完成

  * PXE+Management Network
  * Public Network（如需将OpenStack Public网络接入外部网络，该虚拟网络不需要创建）
  * Storage Network
  * Private Network
  * Ceph Cluster Network

* 创建新存储池

  * 创建存储池目录
 
    ```
    # mkdir /home/libvirt/isos
    # mkdir /home/libvirt/images
    ```
 
  * 通过virt-manager创建新的存储池。

* 将EayunStack安装介质（EayunStack-XX.iso）拷贝到iso目录（/home/libvirt/isos/）

* 创建虚拟机

  按照下表配置信息创建对应虚拟机

  |节点角色|虚拟机数量|CPU(Core)|MEM(M)|DISK(G)|NIC0|NIC1|NIC2|NIC3|NIC4|系统引导方式|
  |----|----|----|----|----|----|----|----|----|----|----|----|
  |Fuel|1|8|4096|500|PXE+Management|br0|N/A|N/A|N/A|CD/DVD(仅第一次)|
  |Controller|3|8|4096|500|PXE+Management|br0|Storage|Private|N/A|NIC0|
  |Compute|2|8|2048|500|PXE+Management|br0|Storage|Private|N/A|NIC0|
  |Ceph-osd|3|8|2048|500|PXE+Management|br0|Storage|Private|Ceph Cluster|NIC0|
  |Mongo|1|8|4096|500|PXE+Management|br0|Storage|Private|N/A|NIC0|
