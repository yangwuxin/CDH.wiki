#!/bin/bash
################################################
#data:20191010
#CDH 5.16 for centos 7.2 installation code.
#found by wuxin
################################################


#自定义变量
dat=`date '+%Y-%m-%d %H:%M:%S'`
hostname1=`cat /etc/hostname`;
img_home="/sxd_install/img/"
img_host="192.168.132.200"
hostchk=`grep -vc localhost /etc/hosts`
vmchk=`grep -ic "vm" /etc/sysctl.conf`
mmchk=`grep -ic "never" /etc/rc.local`
jdk_chk=`ls -l /usr/java/|grep jdk1.8|wc -l`
cdrom_path="http://$img_host/centos/centos7.2/"
ntpchk=`systemctl status ntpd|grep -c PID`

source $img_home/conf/function.sh


echo "---------------------------------------------"
echo "$dat INFO: CDH5.16 环境配置脚本"
echo "---------------------------------------------"
echo "提示："
echo "（1）请配置好IP和hosts文件。"
echo "（2）请配置好ssh免密到各节点。"
echo "---------------------------------------------"



read -p "请按任意键继续......"

echo "$dat INFO:第一步，检查IP地址、主机名和本地解析配置。"

echo "---------------------------------------------------"
ip add|grep -iv 'loopback'|grep -v '127.0'|grep -v 'forever'
echo "---------------------------------------------------"

echo "$dat INFO: /etc/hosts解析配置"

grep -v "localhost" /etc/hosts
echo "---------------------------------------------------"


sleep 3

echo "$dat INFO:主机名称为："$hostname1
if [ "$hostname1" == "localhost" ]; then
        echo "Warning：请修改主机名！"

        read -p "请输入主机名:" hname
        hostnamectl set-hostname $hname
        hostname
fi

if [ $hostchk -eq 0 ];then
        echo "$dat Warning: 注意，未配置本地解析，请手动配置！！！"
fi
##############################

echo "$dat INFO: 第二步，安全配置"
#vim /etc/selinux/config
echo "$dat INFO: 关闭SELinux"
setenforce 0
sed -i -e  "s/SELINUX=enforcing/SELINUX=disabled/g"  /etc/selinux/config

echo "$dat INFO: 关闭防火墙"
systemctl disable firewalld
systemctl stop firewalld


echo "$dat INFO: 第三步，系统优化配置"
if [ $vmchk -ge 1 ]; then
        echo "$dat INFO: vm缓存已配置，跳过。"
else
echo "$dat INFO: 配置缓存输出swappiness=1"
echo "vm.swappiness=1" >> /etc/sysctl.conf
sysctl -p
fi

echo "配置透明大页hugepage"
echo never > /sys/kernel/mm/transparent_hugepage/defrag
echo never > /sys/kernel/mm/transparent_hugepage/enabled

if [ $mmchk -ge 2 ]; then
                echo "$dat INFO: 已配置，跳过。"
else
echo "echo never > /sys/kernel/mm/transparent_hugepage/defrag" >>/etc/rc.local
echo "echo never > /sys/kernel/mm/transparent_hugepage/enabled" >>/etc/rc.local
chmod +x /etc/rc.d/rc.local
fi

######################################
echo "$dat INFO: 第四步，JDK8安装"

if [ $jdk_chk -gt 1 ]; then
        echo "$dat INFO: JDK已经安装，跳过。"
else
        yesno "$dat INFO:是否安装java1.8"
        echo "开始安装jdk1.8"

#安装java8
        yum install -y $img_home/packages/jdk1.8/jdk-8u181-linux-x64.rpm

        if [ $? -eq 0 ]; then

#配置JAVA环境
echo "配置JAVA环境到全局profile"
cat >>/etc/profile <<EOF
export JAVA_HOME=/usr/java/jdk1.8.0_181-amd64
export PATH=\$JAVA_HOME/bin:\$PATH
EOF

tail /etc/profile

echo "========ok========"
        else
        echo "$dat Warning:jdk安装异常，请稍后检查。"
        fi
fi


########################################

echo "$dat INFO: 第五步，本地源配置"

local_repo

waits "请按任意键继续......"

echo "$dat INFO: 第六步，安装时钟同步服务。"

yum repolist
        if [ $ntpchk -ne 0 ]; then
                echo "$dat INFO: nptd服务已经安装，跳过。"
        else
                echo "$dat INFO: 安装ntp"
                yum  -y install ntp

                echo "$dat INFO: 同步时钟。"
                ntpdate $img_host
                echo "$dat INFO: 启动服务。"
                #timedatectl set-timezone Asia/Shanghai
                #vim /etc/ntp.conf
                systemctl start ntpd
                systemctl enable ntpd

                echo "$dat INFO: 关闭自带的chronyd服务。"
                systemctl stop chronyd
                systemctl disable chronyd

        fi
if [ $? -eq 0 ]; then
        echo "$dat INFO:完成标识：OK"
fi

echo "---------------------------------------------------------------------"
echo "$dat INFO: CDH安装环境准备完成，下一步开始部署Clouser Manager,CDH"
echo "---------------------------------------------------------------------"

read -r -p "是否继续: [Y/N] " input

if [ "$input" <> "Y" -o "$input" <> "y" ]; then

        echo "$dat Warning： 已退出。"
        exit 0;
fi

echo "准备安装包。"
