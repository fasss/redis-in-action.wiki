<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [简介](#%E7%AE%80%E4%BB%8B)
- [ad-hoc](#ad-hoc)
  - [ping模块](#ping%E6%A8%A1%E5%9D%97)
  - [shell模块](#shell%E6%A8%A1%E5%9D%97)
  - [Copy模块](#copy%E6%A8%A1%E5%9D%97)
  - [setup模块](#setup%E6%A8%A1%E5%9D%97)
  - [file模块](#file%E6%A8%A1%E5%9D%97)
  - [user模块](#user%E6%A8%A1%E5%9D%97)
  - [service模块](#service%E6%A8%A1%E5%9D%97)
  - [包管理模块](#%E5%8C%85%E7%AE%A1%E7%90%86%E6%A8%A1%E5%9D%97)
- [ansible-playbook](#ansible-playbook)
  - [shell模块](#shell%E6%A8%A1%E5%9D%97-1)
  - [使用sudo执行命令](#%E4%BD%BF%E7%94%A8sudo%E6%89%A7%E8%A1%8C%E5%91%BD%E4%BB%A4)
  - [apt模块](#apt%E6%A8%A1%E5%9D%97)
  - [file模块](#file%E6%A8%A1%E5%9D%97-1)
  - [重启apache服务](#%E9%87%8D%E5%90%AFapache%E6%9C%8D%E5%8A%A1)
  - [templates 模板](#templates-%E6%A8%A1%E6%9D%BF)
  - [nginx实例](#nginx%E5%AE%9E%E4%BE%8B)
  - [yaml语法](#yaml%E8%AF%AD%E6%B3%95)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 简介

 ![ansible-workflow](http://7xpd47.com1.z0.glb.clouddn.com/ansible-multi-node-deployment-workflow.png)

ansible是一个简单的IT自动化工具,ansible是基于paramiko 开发的，paramiko是一个纯Python实现的ssh协议库，这个工具的目标有:
* 自动化部署APP
* 自动化配置管理项
* 自动化的持续交付
* 自动化云部署


基本概念
* yaml，数据交换格式，类似json和xml，但是比它们更具有可读性，通常用于作为程序的配置文件。ansible的playbook配置使用yaml格式来表达。
* task，由模块来完成的一个单位任务，如修改文件或者启动服务
* play，一组task的集合，ansible会自上而下执行
* handler，task可以触发一定的事件，而处理该事件的task即为handler
* host，应用play的主机范围
* user，在这些主机上以什么用户运行playbook
* role，角色，一组playbook以及和其配合的元素（vars, files等）的集合

## 有关roles

定义主机对应的角色，角色是一组按照目录组合的配置，ansible自动完成文件搜索，去找对应目录下的main.yml文件来执行，具体目录结构如下：


* defaults/ 默认的变量保存在这个目录下
* files/ 文件
* templates/ 模板
* tasks/ 任务
* handlers/ 处理器
* vars/ 变量
* meta/ 角色本身的信息，如通过dependencies指令指定依赖
* library/ 私有模块

另外，你也可以给role传递变量。


# ad-hoc

语法 ```ansible <pattern> [-f forks] [-m module] [-a args] ARGUMENTS pattern 组名，或者主机名，匹配hosts文件```


该命令选项的作用分别为：

   *  -i：指定 inventory 文件，使用当前目录下的 hosts
   * all：针对 hosts 定义的所有主机执行，这里也可以指定组名或模式
   *  -m：指定所用的模块，我们使用 Ansible 内置的 ping 模块来检查能否正常管理远端机器
   *  -u：指定远端机器的用户


编辑文件: /etc/ansible/hosts

```
sudo  vi /etc/ansible/hosts
```

添加内容
```
[web]
#采用密钥登录的方式
172.16.76.234 ansible_ssh_user=root
172.16.76.235 ansible_ssh_user=root
172.16.76.236 ansible_ssh_user=root
```


## ping模块

该模块检查远程服务器是否存活

运行命令
```
ansible web -m ping
```

执行结果:

![ansible-ping](http://7xpd47.com1.z0.glb.clouddn.com/ansible_ping.png)


## shell模块

该模块让你在远程主机上执行shell命令,如果执行「ansible」命令时，默认就是「shell」模块


运行命令
```
ansible web -m shell -a 'uptime'
```

执行结果:

![uptime](http://7xpd47.com1.z0.glb.clouddn.com/ansible_uptime.png)


## Copy模块
该模块让你拷贝数据到远程主机

运行命令
```
ansible ubuntu  -m copy -a 'src=~/Desktop/addOrderNew.log dest=/tmp/' 
```
![ansible-copy](http://7xpd47.com1.z0.glb.clouddn.com/ansible-copy.png)

## setup模块
得到更多的初始化信息，使用「setup」模块
```
ansible  -m setup 172.16.76.234
```

也可以过滤一下信息
```
ansible web -m setup -a "filter=ansible_nodename"
```
![ansible-setup-filter](http://7xpd47.com1.z0.glb.clouddn.com/ansible-setup-filter.png)


## file模块
file模块能够创建文件和文件夹，删除文件和文件夹，以及修改相关的权限

```
ansible ubuntu -m file -a 'dest=/tmp/my_t.log state=touch'
```

执行结果

![ansible-file.png](http://7xpd47.com1.z0.glb.clouddn.com/ansible-file.png)



** 修改文件的所有组、人、权限。**
```
- file: path=/etc/foo.conf owner=foo group=foo mode=0644
```
操作链接的案例
```
- file: src=/file/to/link/to dest=/path/to/symlink owner=foo group=foo state=link
```

参数化案例
```
- file: src=/tmp/{{ item.path }} dest={{ item.dest }} state=link
  with_items:
    - { path: 'x', dest: 'y' }
    - { path: 'z', dest: 'k' }
 ```

使用touch来创建一个空文件并定义权限

```
- file: path=/etc/foo.conf state=touch mode="u=rw,g=r,o=r"
```

touch一个空文件，并且修改权限

```
- file: path=/etc/foo.conf state=touch mode="u+rw,g-wx,o-rwx"
```

## user模块
user模块用于创建用户和操作已经存在的用户
```
ansible ubuntu -m user -a "name=web-user" --sudo -K
```
结果:

![ansible-user.png](http://7xpd47.com1.z0.glb.clouddn.com/ansible-user.png)

> 「sudo」的方式执行名 -K 提示输入sudo密码


## service模块

```
ansible ubuntu -m service -a "name=apache2 state=stopped" --sudo -K
```
结果；

![ansible-service.png](http://7xpd47.com1.z0.glb.clouddn.com/ansible-service.png)

> 执行service命令需要sudo权限，所以需要输入相关参数



确保httpd服务已经启动
```
ansible ubuntu -m service -a "name=httpd state=started"
```

重启httpd服务
```
ansible ubuntu -m service -a "name=httpd state=restarted"
```

确保httpd服务已经停止

```
ansible ubuntu -m service -a "name=httpd state=stopped"
```

state 状态值
  * running
  * started
  * stopped
  * restarted
  * reloaded


## 包管理模块

安装包
```
ansible ubuntu -m yum -a "name=acme state=present"
```

安装指定的版本
```
ansible ubuntu -m yum -a "name=acme-1.5 state=present"
```

确保包安装最新版本
```
ansible webservers -m yum -a "name=acme state=latest"
```

卸载包
```
ansible webservers -m yum -a "name=acme state=absent"
```

state的状态值:
* present
* lastest
* absent




# ansible-playbook

## shell模块

第一个yml文件定义，文件「uptime.yml」的内容
```
- hosts: all
  tasks:
    - name: 查看当前负载
      shell: 'uptime >> /tmp/aa.log'
```

执行命令
```
ansible-playbook -i ./hosts uptime.yml 
```



## 使用sudo执行命令

sudo.yml文件定义
```
- hosts: ubuntu
  sudo: yes 
  tasks:
    - name: root家目录创建一个文件
      shell: 'touch /root/my.ddt'
```

当前执行的用户是「ubuntu」,需要执行的远程主机组是「ubuntu」,接着在/root的家目录创建一个文件。
因此需要「sudo」权限。

```
ansible-playbook -i ./hosts sudo.yml --ask-sudo-pass
```
> 选项 --ask-sudo-pass也可以用-K代替

## apt模块

「apache.yml」文件定义
```
- hosts: ubuntu
  sudo: yes
  tasks:
    - name: 安装apache
      apt: pkg=apache2 state=installed

```

说明
* ubuntu 表示要执行的主机
* sudo 以sudo身份运行
* apt是模块名称


运行 ansible-playbook
```
ansible-playbook -i ./hosts apache.yml -K
```

> 使用sudo 安装apache。「apt」模块安装debain包，


## file模块
file模块的作用
* file 模块可以改变文件的权限和所属用户组
* file 模块可以创建目录
* file 模块可以删除文件

删除文件
```
dest=/etc/apache2/sites-enabled/default state=absent
```
删除文件 「/etc/apache2/sites-enabled/default」 。当state是 absent的时候，表示删除文件


创建文件，并修改相关权限
```
dest=/usr/local/src/test mode=600 owner=www group=www state=touch
```

* dest 目标文件或文件夹
* mode 权限位
* owner 所有人
* group 所属组


file.yml文件
```
- hosts: ubuntu
  sudo: yes
  tasks:
    - name: 创建一个文件
      file: dest=/tmp/my_temp.txt mode=600 owner=www group=www state=touch

```

运行ansible-playbook
```
ansible-playbook -i ./hosts  file.yml  -K
```

## 重启apache服务

```
 - hosts: ubuntu
   sudo: yes 
   tasks:
    - name: 安装apache 服务
      apt: pkg=apache2 state=installed
    - name: 推送默认的配置
      copy: src=files/awesome-app dest=/etc/apache2/sites-available/awesome-app mode=0640 
    - name: 创建文档根目录
      file: dest=/var/www/awesome-app state=directory
    - name: 移除默认的虚拟主机
      file: dest=/etc/apache2/sites-available/000-default.conf state=absent
      notify:
        - restart apache

   handlers:
    - name: restart apache
      service: name=apache2 state=restarted
```


运行命令
```
 ansible-playbook config.yml -K
```

运行结果
![ansible-config.png](http://7xpd47.com1.z0.glb.clouddn.com/ansible-config.png)


## templates 模板

创建一个用户

```
- hosts: ubuntu
  sudo: yes
  vars:
    - user: "ppkm"
  tasks:
    - name: 创建 {{ user }}
      user: name="{{ user }}"
```

运行命令
```
ansible-playbook template.yml -K
```

创建用户并同步文件 

templates/file文件内容
```
hello {{ name }}
```

template.yml文件内容
```
- hosts: ubuntu
  sudo: yes
  vars:
    - user: "ppkm"
    - name: "ajax"
    - filename: "dest.log"
  tasks:
    - name: 创建 {{ user }}
      user: name="{{ user }}"
  tasks:
    - name: 更新文件
      template: src=templates/file dest=/tmp/{{ filename }}
```

运行命令
```
ansible-playbook template.yml -K
```

查看服务器的文件 ```cat /temp/dest.log```

```
hello ajax
```


## nginx实例

nginx模板文件
```
user {{ work_user }};
worker_processes {{ worker_processes }};
pid /run/nginx.pid;

events {
    worker_connections 768;
}

http {

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;
    types_hash_max_size 2048;
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    ##
    # Logging Settings
    ##

    access_log /var/log/nginx/access.log;
    error_log /var/log/nginx/error.log;

    ##
    # Gzip Settings
    ##

    gzip on;
    gzip_disable "msie6";

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;

}
```
> 上面的模板文件定义了2个变量「work_user」和「worker_processes」


nginx.yml文件定义
```
#这个是你选择的主机
- hosts: ubuntu
#这个是变量
  vars:
    work_user: www-data
    worker_processes: 2
#sudo方式运行
  sudo: yes
  tasks:
#利用apt模块来操作
  - name: ensure nginx is installed
    apt: pkg=nginx state=installed
  - name: write the nginx config file
    template: src=templates/nginx.j2 dest=/etc/nginx/nginx.conf
#触发重启服务器
    notify:
    - restart nginx
  - name: ensure nginx is running
    service: name=nginx state=started
#这里的restart nginx 和上面的触发是配对的。这就是handlers的作用。
  handlers:
    - name: restart nginx
      service: name=nginx state=restarted
```

运行命令
```
ansible-playbook nginx.yml -K
``` 


## yaml语法
yaml可以简单表达清单，散列，标量等数据结构。其结构(structure)通过空格来展示，序列(sequence)里的项
用用「-」来表示。 map里的键值对用「:」分割。


** 使用一个跟着空格的「-」符号来声明一个序列 **

```
- php
- python
- perl
```

> 相当于php的 array('php','python','perl')


** 使用一个跟着空格的冒号标记每一个键值对来什么一个散列表 **
```
php: 5.2.17
mysql: 5.5.46
nginx: 1.6.2
```
> 相当于php的代码 array('php' => '5.2.17', 'mysql'=> '5.5.46', 'nginx' => '1.6.2')


** yaml 使用一个或多个空格的缩进来描述嵌套集合 **

** yaml 文件中使用缩进时必须牢记一件事: 必须使用一个或多个缩进，不能使用制表符 **


# ansible格式

## looping

## condition

```
- hosts: ubuntu
  sudo: yes
  vars:
    epic: true
  tasks:
     - name: 如果是ubuntu
       shell: 'touch /tmp/ubuntu.txt'
       when: ansible_os_family == 'Debian'
     - name: 输出
       shell: echo "aaa" > /tmp/aaa.txt
       when: epic
     - name:  安装ntp 在debian上
       apt: name=ntp state=installed
       when: ansible_os_family == 'Debian'
     - name:  安装ntp 在RedHat上
       yum: name=ntp state=installed
       when: ansible_os_family == 'RedHat'
```

第一个表达式，当操作系统是「Debian」时，输入内容到 「/tmp/aaa.txt」。
第二，三个表示是，如操作系统是「Debian」，执行「apt」。 如是「RedHat」执行 「yum」




学习堆栈
  * Vagrant
  * VirtualBox
  * Ansible



Setup
  * Clone the repo: git clone https://github.com/Phansible/phansible.git
  *  Go into the phansible folder cd phansible/
  *  Install the dependencies with composer: php composer install /composer install
  *  Run the php built in server: php -S 0.0.0.0:8080 -t web/
  *  You can now go on http://localhost:8080 to see your modification.





格外补充

https://github.com/ansible/ansible-examples

https://github.com/phansible/phansible

http://phansible.com/

http://ansible-tran.readthedocs.org/

https://shijingjing1221.gitbooks.io/

http://www.2cto.com/os/201409/337053.html

https://github.com/leucos/ansible-tuto

http://chendihao.cn/post/build-operation-tool-with-ansible/

http://chendihao.cn/post/ansible-in-five-minutes/

http://www.aikaiyuan.com/6299.html

https://github.com/leucos/ansible-tuto

http://www.ansible.com.cn/
