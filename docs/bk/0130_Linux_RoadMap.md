-----

| Title     | Linux RoadMap                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2024-06-21T18:04:04Z`                               |
| Updated @ | `2026-11-30T03:39:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/130) |

-----

# [Linux RoadMap](https://junxnone.github.io/jstools/mdfishbone/?md=https://junxnone.github.io/linux/0130_Linux_RoadMap.md&base=https://junxnone.github.io/linux/%23)

> 硬件与系统相关条目（命令行工具、内存与 NUMA、perf、UEFI、启动与硬件接口）与 [硬件
> RoadMap](https://junxnone.github.io/xwiki/#/0339_Hardware_RoadMap)
> 互相引用；带链接的条目指向该系列文章。

## 1 入门

  - 认识系统
      - [x] [Linux 概览](/0001_Linux)
      - [x] [Linux 历史](/0113_Linux_History)
      - [x] [内核与发行版的关系](/0191_Linux_Distro)
      - [x] [开源协议 GPL](/0193_Linux_License_GPL)
      - [x] [发行版对比](/0191_Linux_Distro)
  - 发行版
      - [x] [Ubuntu](/0120_Ubuntu)
      - [x] [CentOS](/0107_Desktop_CentOS)
      - [x] [Debian 系与 RedHat 系的区别](/0192_Linux_Distro_DebianVsRedHat)
  - 安装与环境
      - [x] [虚拟机安装](/0194_Linux_Install_VM)
      - [x] [WSL](/0195_Linux_Install_WSL)
      - [x] [双系统](/0196_Linux_Install_DualBoot)
      - [x] [启动盘制作](/0197_Linux_Install_BootUSB)
      - [x] [升级系统](/0089_Ubuntu_Upgrade)
  - 第一次使用
      - [x] [终端与 Shell 的区别](/0198_Tools_Shell_Terminal)
      - [x] [目录结构 FHS](/0199_Linux_FHS)
      - [x] [路径与当前目录](/0200_Linux_Path)
      - [x] [帮助系统 man help info](/0201_Tools_Shell_Help)
      - [x] [环境变量与 PATH](/0202_Tools_Shell_Env)
  - 文件权限
      - [x] [权限位 rwx](/0184_Linux_Permission)
      - [x] [chmod chown umask](/0184_Linux_Permission)
      - [x] [SUID SGID Sticky](/0203_Linux_Permission_Special)
      - [x] [sudo 与 sudoers](/0204_Tools_OS_sudo)
  - 用户与组
      - [x] [用户管理](/0104_Ubuntu_UserAdd)
      - [x] [adduser](/0069_Tools_OS_adduser)
      - [x] [忘记密码](/0093_Ubuntu_ForgetPassword)
      - [x] [用户组与 id 命令](/0205_Linux_Group)
  - 软件管理
      - [x] [APT 包管理](/0015_Ubuntu_APT)
      - [x] [APT 源](/0119_Ubuntu_APT_Source)
      - [x] [snap](/0021_Tools_OS_snap)
      - [x] [update-alternatives](/0016_Tools_OS_updatealternatives)
      - [x] [dpkg](/0206_Tools_OS_dpkg)
      - [x] [yum 与 dnf](/0207_Tools_OS_yum_dnf)
      - [x] [源码编译 configure make](/0208_Linux_Build_Source)
      - [x] [pip 与虚拟环境](/0209_Tools_OS_pip_venv)

## 2 命令行

  - 总览
      - [x] [Linux Tools 总览](/0059_Tools)
  - Shell
      - [x] [Shell](/0134_Tools_Shell)
      - [x] [快捷键](/0135_Tools_Shell_hotkey)
      - [x] [bashrc](/0102_Linux_bashrc)
      - [x] [history](/0049_Tools_history)
      - [x] [通配符与引号](/0210_Tools_Shell_Glob)
      - [x] [命令替换与变量](/0211_Tools_Shell_Variable)
      - [x] [标准输入输出与重定向](/0183_Tools_Shell_Redirect)
      - [x] [管道](/0185_Tools_Shell_Pipe)
      - [x] [别名与函数](/0212_Tools_Shell_Alias)
      - [x] [作业控制与后台运行](/0213_Tools_Shell_JobControl)
  - Shell 脚本
      - [x] [script 记录终端](/0006_Tools_script)
      - [x] [脚本基础与 shebang](/0214_Tools_Shell_Script_Basic)
      - [x] [条件判断](/0215_Tools_Shell_Script_Condition)
      - [x] [循环](/0216_Tools_Shell_Script_Loop)
      - [x] [函数](/0217_Tools_Shell_Script_Function)
      - [x] [参数与 getopts](/0218_Tools_Shell_Script_Getopts)
      - [x] [错误处理 set -euo
        pipefail](/0219_Tools_Shell_Script_ErrorHandling)
      - [x] [脚本调试 set -x](/0220_Tools_Shell_Script_Debug)
      - [x] [ShellCheck](/0221_Tools_Shell_Script_ShellCheck)
  - 文件操作
      - [x] [文件工具总览](/0077_Tools_File)
      - [x] [ls](/0023_Tools_File_ls)
      - [x] [find](/0043_Tools_File_find)
      - [x] [tree](/0035_Tools_File_tree)
      - [x] [ln](/0033_Tools_File_ln)
      - [x] [rename](/0050_Tools_File_rename)
      - [x] [压缩归档](/0020_Tools_File_Archiver)
      - [x] [7z](/0128_Tools_File_Archiver_7z)
      - [x] [cp mv rm mkdir](/0222_Tools_File_CopyMove)
      - [x] [cat less head tail](/0223_Tools_File_View)
      - [x] [tar](/0189_Tools_File_tar)
      - [x] [file stat touch](/0224_Tools_File_Stat)
      - [x] [locate 与 updatedb](/0225_Tools_File_locate)
      - [x] [du df](/0226_Tools_File_DiskUsage)
  - 文本处理
      - [x] [文本工具总览](/0078_Tools_Text)
      - [x] [grep](/0025_Tools_Text_grep)
      - [x] [sed](/0027_Tools_Text_sed)
      - [x] [awk](/0052_Tools_Text_awk)
      - [x] [sort](/0031_Tools_Text_sort)
      - [x] [tr](/0026_Tools_Text_tr)
      - [x] [xargs](/0022_Tools_xargs)
      - [x] [json](/0042_Tools_Text_json)
      - [x] [正则表达式](/0227_Tools_Text_Regex)
      - [x] [cut paste join](/0228_Tools_Text_Columns)
      - [x] [uniq wc](/0229_Tools_Text_uniq)
      - [x] [tee](/0230_Tools_Text_tee)
      - [x] [diff 与 patch](/0231_Tools_Text_diff)
      - [x] [jq](/0232_Tools_Text_jq)
  - 编辑器
      - [x] [Vi](/0039_Tools_Text_Vi)
      - [x] [Vi UseCase](/0018_Tools_Text_Vi_UseCase)
      - [x] [Vi Plugins](/0017_Tools_Text_Vi_Plugins)
      - [x] [nano](/0233_Tools_Text_nano)
      - [x] [Vim 配置](/0234_Tools_Text_Vi_Config)
  - 文本对比
      - [x] [文本对比总览](/0054_Tools_TextCompare)
      - [x] [meld](/0004_Tools_TextCompare_meld)
  - 远程与传输
      - [x] [远程工具总览](/0075_Tools_Remote)
      - [x] [ssh](/0011_Tools_Remote_ssh)
      - [x] [ssh 连接不稳定](/0100_Tools_Remote_ssh_WorkUnStable)
      - [x] [sshd 问题](/0132_Ubuntu_Issues_sshd)
      - [x] [ssh 密钥与免密登录](/0188_Tools_Remote_ssh_Key)
      - [x] [ssh config 与跳板机](/0235_Tools_Remote_ssh_Config)
      - [x] [ssh 端口转发](/0236_Tools_Remote_ssh_Forward)
      - [x] [scp](/0010_Tools_Remote_scp)
      - [x] [rsync](/0044_Tools_Remote_rsync)
      - [x] [tmux](/0051_Tools_Remote_tmux)
      - [x] [tmux Arch](/0111_Tools_Remote_tmux_Arch)
      - [x] [tmux 插件](/0112_Tools_Remote_tmux_plugins)
      - [x] [screen](/0237_Tools_Remote_screen)
      - [x] [Samba](/0046_Tools_Remote_Samba)
      - [x] [syncthing](/0029_Tools_Remote_syncthing)
      - [x] [NFS](/0238_Tools_Remote_NFS)
      - [x] [sftp](/0239_Tools_Remote_sftp)
  - 远程桌面
      - [x] [远程桌面](/0058_Ubuntu_RemoteDesktop)
      - [x] [VNC](/0105_Linux_VNC)
      - [x] [vncserver](/0103_Tools_Remote_vncserver)
      - [x] [thinclientdrives 问题](/0092_Ubuntu_Issues_thinclientdrives)
  - 下载
      - [x] [下载工具总览](/0014_Ubuntu_Download)
      - [x] [aria2](/0091_Ubuntu_Download_aria2)
      - [x] [磁力链接](/0055_Ubuntu_Download_magnetW)
      - [x] [Google Drive
        命令行下载](/0109_Ubuntu_Download_GoogleDriveFilesCMD)
      - [x] [curl](/0240_Ubuntu_Download_curl)
      - [x] [wget](/0241_Ubuntu_Download_wget)
  - 多媒体
      - [x] [多媒体工具总览](/0076_Tools_Media)
      - [x] [ffmpeg](/0002_Tools_Media_ffmpeg)
      - [x] [mediainfo](/0053_Tools_Media_mediainfo)
      - [x] [image2string](/0036_Tools_Media_image2string)
      - [x] [live555](/0070_Tools_Media_live555)
  - 开发辅助
      - [x] [ctags](/0003_Tools_ctags)
      - [x] [ldd](/0124_Tools_ldd)
      - [x] [gcc 与 make](/0242_Tools_gcc)
      - [x] [gdb](/0243_Tools_gdb)
      - [x] [git](/0244_Tools_git)
      - [x] [cmake](/0245_Tools_cmake)
  - 小工具
      - [x] [date](/0024_Tools_date)
      - [x] [cal](/0007_Tools_cal)
      - [x] [bc](/0030_Tools_bc)
      - [x] [shuf](/0028_Tools_shuf)

## 3 系统管理

  - 进程与任务
      - [x] [进程管理总览](/0032_Tools_Process)
      - [x] [top](/0009_Tools_Process_top)
      - [x] [kill](/0019_Tools_Process_kill)
      - [x] [taskset](/0034_Tools_Process_taskset)
      - [x] [chrt](/0012_Tools_chrt)
      - [x] [ulimit](/0041_Tools_OS_ulimit)
      - [x] [ps 与 pstree](/0246_Tools_Process_ps)
      - [x] [htop](/0247_Tools_Process_htop)
      - [x] [nice renice](/0248_Tools_Process_nice)
      - [x] [信号详解](/0249_Tools_Process_Signal)
      - [x] [僵尸进程与孤儿进程](/0250_Tools_Process_Zombie)
      - [x] [nohup 与 disown](/0251_Tools_Process_nohup)
      - [x] [lsof](/0252_Tools_Process_lsof)
  - 定时任务
      - [x] [任务调度总览](/0040_Tools_TaskSchedule)
      - [x] [crontab](/0071_Tools_TaskSchedule_crontab)
      - [x] [at](/0037_Tools_TaskSchedule_at)
      - [x] [batch](/0038_Tools_TaskSchedule_batch)
      - [x] [jobs](/0047_Tools_TaskSchedule_jobs)
      - [x] [systemd timer](/0253_Tools_TaskSchedule_SystemdTimer)
  - 服务管理
      - [x] [systemd 概念](/0187_Linux_systemd)
      - [x] [systemctl](/0186_Tools_OS_systemctl)
      - [x] [unit 文件编写](/0254_Linux_systemd_Unit)
      - [x] [target 与启动级别](/0255_Linux_systemd_Target)
      - [x] [开机自启](/0256_Linux_systemd_Autostart)
      - [x] [journalctl](/0257_Tools_OS_journalctl)
      - [x] [服务依赖与排错](/0258_Linux_systemd_Troubleshooting)
  - 磁盘与文件系统
      - [x] [File System](/0064_FileSystem)
      - [x] [格式化与文件系统类型](/0081_FileSystem_Format)
      - [x] [LVM](/0131_Linux_LVM)
      - [x] [自动挂载](/0097_Ubuntu_AutoMountDisk)
      - [x] [增加 Swap](/0083_Ubuntu_IncreaseSwap)
      - [x] [大于 2TB 的磁盘](/0099_Ubuntu_Issues_DiskLargerThan2TB)
      - [x] [ncdu](/0137_Tools_OS_Disk_ncdu)
      - [x] [fdisk parted](/0259_Tools_OS_fdisk)
      - [x] [mount 与 fstab](/0260_Tools_OS_mount)
      - [x] [ext4 xfs btrfs](/0261_FileSystem_Types)
      - [x] [RAID 与 mdadm](/0262_FileSystem_RAID)
      - [x] [SMART 磁盘健康](/0263_Tools_OS_smartctl)
      - [x] [LUKS 磁盘加密](/0264_FileSystem_LUKS)
      - [x] [quota 配额](/0265_FileSystem_Quota)
  - 网络配置
      - [x] [网络工具总览](/0060_Tools_Networks)
      - [x] [端口](/0133_Tools_OS_Port)
      - [x] [端口工具](/0056_Tools_Networks_Port)
      - [x] [nmap](/0062_Tools_nmap)
      - [x] [ip 命令](/0190_Tools_Networks_ip)
      - [x] [ss](/0266_Tools_Networks_ss)
      - [x] [ping traceroute mtr](/0267_Tools_Networks_ping)
      - [x] [NetworkManager 与
        netplan](/0268_Tools_Networks_NetworkManager)
      - [x] [DNS 配置与 dig](/0269_Tools_Networks_DNS)
      - [x] [hosts 与 resolv.conf](/0270_Tools_Networks_hosts)
      - [x] [防火墙 ufw iptables nftables](/0271_Tools_Networks_Firewall)
      - [x] [路由与 NAT](/0272_Tools_Networks_NAT)
      - [x] [tcpdump](/0273_Tools_Networks_tcpdump)
      - [x] [Wireshark](/0274_Tools_Networks_Wireshark)
  - 代理
      - [x] [代理总览](/0080_Tools_Networks_Proxy)
      - [x] [代理对比](/0180_Tools_Networks_Proxy_Comparison)
      - [x] [V2Ray](/0066_Tools_Networks_Proxy_V2Ray)
      - [x] [shadowsocks](/0067_Tools_Networks_Proxy_shadowsocks)
      - [x] [Xray](/0175_Tools_Networks_Proxy_Xray)
      - [x] [sing-box](/0176_Tools_Networks_Proxy_sing-box)
      - [x] [Clash](/0177_Tools_Networks_Proxy_Clash)
      - [x] [Hysteria](/0178_Tools_Networks_Proxy_Hysteria)
      - [x] [TUIC](/0179_Tools_Networks_Proxy_TUIC)
      - [x] [proxychains](/0140_Tools_Networks_Proxy_proxychains)
      - [x] [Privoxy](/0139_Tools_Networks_Proxy_Privoxy)
      - [x] [Squid](/0141_Tools_Networks_Proxy_Squid)
      - [x] [dev-sidecar](/0138_Tools_Networks_Proxy_dev-sidecar)
      - 协议
          - [x] [协议总览](/0182_Tools_Networks_Proxy_Protocol)
          - [x] [VMess](/0142_Tools_Networks_Proxy_Protocol_VMess)
          - [x] [VLESS](/0143_Tools_Networks_Proxy_Protocol_VLESS)
          - [x]
            [Shadowsocks](/0144_Tools_Networks_Proxy_Protocol_Shadowsocks)
          - [x] [Trojan](/0145_Tools_Networks_Proxy_Protocol_Trojan)
          - [x] [Socks](/0146_Tools_Networks_Proxy_Protocol_Socks)
          - [x] [HTTP](/0147_Tools_Networks_Proxy_Protocol_HTTP)
          - [x] [MTProto](/0148_Tools_Networks_Proxy_Protocol_MTProto)
          - [x] [Freedom](/0149_Tools_Networks_Proxy_Protocol_Freedom)
          - [x]
            [Blackhole](/0150_Tools_Networks_Proxy_Protocol_Blackhole)
          - [x]
            [DokodemoDoor](/0151_Tools_Networks_Proxy_Protocol_DokodemoDoor)
          - [x]
            [WireGuard](/0152_Tools_Networks_Proxy_Protocol_WireGuard)
          - [x] [Loopback](/0153_Tools_Networks_Proxy_Protocol_Loopback)
      - 传输
          - [x] [传输总览](/0181_Tools_Networks_Proxy_Transport)
          - [x] [TCP](/0154_Tools_Networks_Proxy_Transport_TCP)
          - [x]
            [WebSocket](/0155_Tools_Networks_Proxy_Transport_WebSocket)
          - [x] [HTTP2](/0156_Tools_Networks_Proxy_Transport_HTTP2)
          - [x] [gRPC](/0157_Tools_Networks_Proxy_Transport_gRPC)
          - [x] [mKCP](/0158_Tools_Networks_Proxy_Transport_mKCP)
          - [x] [QUIC](/0159_Tools_Networks_Proxy_Transport_QUIC)
          - [x]
            [DomainSocket](/0160_Tools_Networks_Proxy_Transport_DomainSocket)
      - 安全
          - [x] [TLS](/0161_Tools_Networks_Proxy_Security_TLS)
          - [x] [XTLS](/0162_Tools_Networks_Proxy_Security_XTLS)
          - [x] [Reality](/0163_Tools_Networks_Proxy_Security_Reality)
      - V2Ray 配置
          - [x] [Routing](/0164_Tools_Networks_Proxy_V2Ray_Routing)
          - [x] [DNS](/0165_Tools_Networks_Proxy_V2Ray_DNS)
          - [x] [Sniffing](/0166_Tools_Networks_Proxy_V2Ray_Sniffing)
          - [x] [Mux](/0167_Tools_Networks_Proxy_V2Ray_Mux)
          - [x] [Policy](/0168_Tools_Networks_Proxy_V2Ray_Policy)
          - [x] [API](/0169_Tools_Networks_Proxy_V2Ray_API)
          - [x]
            [Transparent](/0170_Tools_Networks_Proxy_V2Ray_Transparent)
          - [x] [Systemd](/0171_Tools_Networks_Proxy_V2Ray_Systemd)
          - [x] [Nginx](/0172_Tools_Networks_Proxy_V2Ray_Nginx)
          - [x] [Client](/0173_Tools_Networks_Proxy_V2Ray_Client)
          - [x]
            [Troubleshooting](/0174_Tools_Networks_Proxy_V2Ray_Troubleshooting)
  - 日志与启动信息
      - [x] [Logs 对照](/0136_Logs)
      - [x] [系统 log](/0127_Tools_OS_log)
      - [x] [启动信息](/0061_Tools_OS_ShowBootInfo)
      - [x] [rsyslog](/0275_Tools_OS_rsyslog)
      - [x] [logrotate](/0276_Tools_OS_logrotate)
      - [x] [dmesg](/0277_Tools_OS_dmesg)
      - [x] [last 与 lastb](/0278_Tools_OS_last)
  - 时间与主机
      - [x] [hostname](/0072_Tools_OS_hostname)
      - [x] [wall](/0115_Tools_OS_wall)
      - [x] [write](/0116_Tools_OS_write)
      - [x] [时区与 timedatectl](/0279_Tools_OS_timedatectl)
      - [x] [NTP 与 chrony](/0280_Tools_OS_chrony)
  - 硬件信息
      - [x] [OS 工具总览](/0122_Tools_OS)
      - [x] [硬件信息](/0068_Tools_OS_HardwareInfo)
      - [x] [lscpu lsmem
        lsblk](https://junxnone.github.io/xwiki/#/0401_Hardware_Info_Lscpu)
      - [x] [lspci
        lsusb](https://junxnone.github.io/xwiki/#/0401_Hardware_Info_Lscpu)
      - [x]
        [dmidecode](https://junxnone.github.io/xwiki/#/0400_Hardware_Info)
      - [x] [sensors
        温度](https://junxnone.github.io/xwiki/#/0452_Hardware_Practice_PowerThermal)
  - 桌面与外设
      - [x] [桌面总览](/0057_Desktop)
      - [x] [GNOME](/0118_Desktop_GNOME)
      - [x] [KDE](/0117_Desktop_KDE)
      - [x] [安装桌面](/0094_Ubuntu_InstallDesktop)
      - [x] [桌面显示问题](/0095_Ubuntu_Issues_DesktopDisplay)
      - [x] [xset](/0008_Tools_OS_xset)
      - [x] [键盘 tab 延迟](/0126_Ubuntu_Issues_tabdelay)
      - [x] [USB 耳机无声](/0096_Ubuntu_Issues_USBHeadphoneNoSound)
      - [x] [前置耳机无声](/0101_Ubuntu_Issues_FrontHeadPhoneNotWorking)
      - [x] [Google 拼音](/0090_Ubuntu_InstallGooglePinyin)
      - [x] [Steam](/0063_Ubuntu_InstallSteam)
      - [x] [X11 与 Wayland](/0285_Desktop_DisplayServer)
      - [x] [显示管理器](/0286_Desktop_DisplayManager)
  - 安全
      - [x] [Security 总览](/0123_Security)
      - [x] [PAM 认证](/0065_Security_PAM)
      - [x] [ACL](/0287_Security_ACL)
      - [x] [SELinux 与 AppArmor](/0288_Security_SELinux)
      - [x] [防火墙与 fail2ban](/0289_Security_fail2ban)
      - [x] [系统加固](/0290_Security_Hardening)
      - [x] [审计 auditd](/0291_Security_auditd)
  - 备份与恢复
      - [x] [rsync](/0044_Tools_Remote_rsync)
      - [x] [tar 备份](/0292_Linux_Backup_tar)
      - [x] [快照](/0293_Linux_Backup_Snapshot)
      - [x] [系统恢复与救援模式](/0294_Linux_Backup_Recovery)
  - 常见问题
      - [x] [Ubuntu 问题总览](/0121_Ubuntu_Issues)
  - 容器与虚拟化
      - [x] [Docker 基础](/0295_Linux_Container_Docker)
      - [x] [镜像与容器](/0296_Linux_Container_Docker_Image)
      - [x] [Docker 网络与存储](/0297_Linux_Container_Docker_NetworkStorage)
      - [x] [KVM 与 QEMU](/0298_Linux_Virtualization_KVM)
      - [x] [libvirt](/0299_Linux_Virtualization_libvirt)

## 4 性能与排错

  - 方法
      - [x] [USE 方法](/0300_Linux_Perf_USE)
      - [x] [延迟与吞吐](/0301_Linux_Perf_LatencyThroughput)
      - [x] [排错流程](/0302_Linux_Perf_Troubleshooting)
      - [x] [基线与对比](/0303_Linux_Perf_Baseline)
      - [x] [负载与 load average](/0304_Linux_Perf_LoadAverage)
      - [x] [采样与追踪的区别](/0305_Linux_Perf_SamplingTracing)
  - 全局观测
      - [x] [top](/0009_Tools_Process_top)
      - [x] [iostat](/0045_Tools_OS_iostat)
      - [x] [sar](/0048_Tools_Networks_sar)
      - [x] [netdata](/0108_Tools_OS_netdata)
      - [x] [watch](/0098_Tools_OS_watch)
      - [x] [uptime](/0306_Tools_OS_uptime)
      - [x] [vmstat](/0307_Tools_OS_vmstat)
      - [x] [mpstat](/0308_Tools_OS_mpstat)
      - [x] [pidstat](/0309_Tools_OS_pidstat)
      - [x] [htop 与 btop](/0310_Tools_Process_btop)
  - CPU
      - [x] [CPU 使用率分解 us sy wa](/0311_Linux_Perf_CPUUsage)
      - [x] [上下文切换](/0312_Linux_Perf_ContextSwitch)
      - [x] [运行队列与调度延迟](/0313_Linux_Perf_RunQueue)
      - [x] [CPU 频率与功耗
        turbostat](https://junxnone.github.io/xwiki/#/0399_Hardware_PMUs_Turbostat)
      - [x] [CPU 缓存与 perf
        计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
  - 内存
      - [x] [Memory 指标](/0125_Tools_OS_Memory)
      - [x] [free 与 available](/0316_Tools_OS_free)
      - [x] [slabtop](/0317_Tools_OS_slabtop)
      - [x] [smem](/0317_Tools_OS_slabtop)
      - [x] [内存泄漏排查](/0318_Linux_Perf_MemoryLeak)
      - [x] [valgrind](/0319_Tools_valgrind)
      - [x] [OOM 分析](/0320_Linux_Perf_OOM)
      - [x] [cgroup 内存限制](/0321_Linux_Perf_CgroupMemory)
      - [x]
        [内存带宽测试](https://junxnone.github.io/xwiki/#/0407_Hardware_Perf_STREAM)
  - 磁盘与 I/O
      - [x] [iostat 详解](/0323_Tools_OS_iostat_Detail)
      - [x] [iotop](/0324_Tools_OS_iotop)
      - [x] [blktrace](/0325_Tools_Perf_blktrace)
      - [x] [文件系统缓存与 drop\_caches](/0326_Linux_Perf_PageCache)
      - [x]
        [fio](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
  - 网络
      - [x] [网络性能工具](/0106_Tools_Networks_PerformanceTools)
      - [x] [ss 详解](/0328_Tools_Networks_ss_Detail)
      - [x] [sar 网络指标](/0329_Tools_Networks_sar_Network)
      - [x]
        [iperf](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
      - [x] [tcpdump 排错](/0331_Tools_Networks_tcpdump_Troubleshooting)
      - [x] [丢包与重传分析](/0332_Linux_Perf_PacketLoss)
  - 基准测试
      - [x] [Benchmark](/0129_Tools_Benchmark)
      - [x] [sysbench](/0333_Tools_Benchmark_sysbench)
      - [x] [stress-ng](/0334_Tools_Benchmark_stressng)
      - [x] [Phoronix Test Suite](/0335_Tools_Benchmark_Phoronix)
      - [x] [基准测试的注意事项](/0336_Tools_Benchmark_Notes)
  - 剖析
      - [x] [perf
        stat](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [perf record 与
        report](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [perf
        top](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [火焰图](/0340_Tools_Perf_FlameGraph)
      - [x] [off-CPU 分析](/0341_Tools_Perf_OffCPU)
      - [x] [Intel VTune](/0342_Tools_Perf_VTune)
  - 追踪
      - [x] [strace](/0343_Tools_Trace_strace)
      - [x] [ltrace](/0344_Tools_Trace_ltrace)
      - [x] [ftrace 与 trace-cmd](/0345_Tools_Trace_ftrace)
      - [x] [uprobe 与 kprobe](/0346_Tools_Trace_Probe)
      - [x] [eBPF 与 bpftrace](/0347_Tools_Trace_bpftrace)
      - [x] [BCC 工具集](/0348_Tools_Trace_BCC)
  - 崩溃分析
      - [x] [core dump](/0349_Linux_Debug_CoreDump)
      - [x] [gdb 调试](/0350_Linux_Debug_gdb)
      - [x] [kdump 与 crash](/0351_Linux_Debug_kdump)
      - [x] [死锁与卡死排查](/0352_Linux_Debug_Deadlock)

## 5 内核基础

  - 内核与版本
      - [x] [Kernel 概览](/0013_Linux_Kernel)
      - [x] [设置默认内核](/0114_Ubuntu_SetDefaultKernel)
      - [x] [内核升级](/0073_Tools_OS_KernelUpgrade)
      - [x] [内核源码树结构](/0353_Linux_Kernel_Source)
      - [x] [内核版本与 LTS](/0353_Linux_Kernel_Source)
      - [x] [内核配置 menuconfig](/0354_Linux_Kernel_Config)
      - [x] [编译与安装内核](/0355_Linux_Kernel_Build)
      - [x] [内核启动参数](/0356_Linux_Kernel_Cmdline)
      - [x] [sysctl 参数](/0357_Linux_Kernel_sysctl)
      - [x] [proc 与 sys 文件系统](/0358_Linux_Kernel_ProcSys)
  - 启动流程
      - [x] [启动信息](/0061_Tools_OS_ShowBootInfo)
      - [x] [UEFI 与
        BIOS](https://junxnone.github.io/xwiki/#/0343_X_BIOS_UEFI)
      - [x] [GRUB](/0360_Linux_Boot_GRUB)
      - [x] [initramfs](/0361_Linux_Boot_initramfs)
      - [x] [init 与 systemd](/0362_Linux_Boot_Init)
  - 系统调用
      - [x] [用户态与内核态](/0363_Linux_Kernel_UserKernelMode)
      - [x] [系统调用路径](/0364_Linux_Kernel_Syscall)
      - [x] [vDSO](/0365_Linux_Kernel_vDSO)
      - [x] [seccomp](/0366_Linux_Kernel_seccomp)
  - 进程与线程
      - [x] [task\_struct](/0367_Linux_Kernel_TaskStruct)
      - [x] [fork exec clone](/0368_Linux_Kernel_ForkExecClone)
      - [x] [线程与 futex](/0369_Linux_Kernel_Futex)
      - [x] [信号机制](/0370_Linux_Kernel_Signal)
      - [x] [进程的虚拟地址空间](/0371_Linux_Kernel_AddressSpace)
  - 调度
      - [x] [chrt](/0012_Tools_chrt)
      - [x] [taskset](/0034_Tools_Process_taskset)
      - [x] [CFS 与 EEVDF](/0372_Linux_Kernel_Sched_CFS)
      - [x] [实时调度 FIFO RR DEADLINE](/0373_Linux_Kernel_Sched_RealTime)
      - [x] [抢占模型](/0374_Linux_Kernel_Sched_Preempt)
      - [x] [CPU 亲和与 NUMA
        调度](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [x] [cgroup CPU 控制](/0376_Linux_Kernel_Sched_cgroupCPU)
  - 中断与时间
      - [x] [硬中断与软中断](/0377_Linux_Kernel_IRQ)
      - [x] [tasklet 与 workqueue](/0378_Linux_Kernel_Workqueue)
      - [x] [时钟与定时器](/0379_Linux_Kernel_Clock)
      - [x] [hrtimer](/0380_Linux_Kernel_hrtimer)
  - 内存管理
      - [x] [增加 Swap](/0083_Ubuntu_IncreaseSwap)
      - [x]
        [虚拟内存与页表](https://junxnone.github.io/xwiki/#/0374_Hardware_Memory_VirtualMemory)
      - [x] [缺页异常](/0382_Linux_Kernel_Memory_PageFault)
      - [x] [伙伴系统与 slab](/0383_Linux_Kernel_Memory_BuddySlab)
      - [x] [页缓存](/0384_Linux_Kernel_Memory_PageCache)
      - [x] [内存回收与 kswapd](/0385_Linux_Kernel_Memory_Reclaim)
      - [x] [交换与 zswap](/0386_Linux_Kernel_Memory_zswap)
      - [x]
        [大页与透明大页](https://junxnone.github.io/xwiki/#/0375_Hardware_Memory_HugePage)
      - [x]
        [NUMA](https://junxnone.github.io/xwiki/#/0158_Hardware_NUMA)
      - [x] [mmap 与 brk](/0389_Linux_Kernel_Memory_mmap)
      - [x] [OOM killer](/0390_Linux_Kernel_Memory_OOMKiller)
  - 文件系统与存储
      - [x] [File System](/0064_FileSystem)
      - [x] [LVM](/0131_Linux_LVM)
      - [x] [VFS](/0391_Linux_Kernel_VFS)
      - [x] [inode 与 dentry](/0392_Linux_Kernel_InodeDentry)
      - [x] [页缓存与写回](/0393_Linux_Kernel_Writeback)
      - [x] [ext4 实现](/0394_Linux_Kernel_ext4)
      - [x] [块层与 I/O 调度](/0395_Linux_Kernel_BlockLayer)
      - [x] [NVMe](/0396_Linux_Kernel_NVMe)
      - [x] [device mapper](/0397_Linux_Kernel_DeviceMapper)
  - 网络协议栈
      - [x] [sk\_buff](/0398_Linux_Kernel_Network_SKB)
      - [x] [socket 与 TCP](/0399_Linux_Kernel_Network_Socket)
      - [x] [netfilter 与 iptables](/0400_Linux_Kernel_Network_netfilter)
      - [x] [epoll](/0401_Linux_Kernel_Network_epoll)
      - [x] [io\_uring](/0402_Linux_Kernel_Network_iouring)
      - [x] [网络设备与 NAPI](/0403_Linux_Kernel_Network_NAPI)
  - IPC
      - [x] [IPC 总览](/0086_Linux_IPC)
      - [x] [POSIX 与 System V](/0082_Linux_POSIX与SystemV)
      - [x] [共享内存](/0087_Linux_IPC_SharedMemory)
      - [x] [信号量](/0088_Linux_IPC_Semaphore)
      - [x] [管道与 FIFO](/0404_Linux_IPC_Pipe)
      - [x] [消息队列](/0405_Linux_IPC_MessageQueue)
      - [x] [Unix domain socket](/0406_Linux_IPC_UnixSocket)
  - 同步与并发
      - [x] [自旋锁与互斥锁](/0407_Linux_Kernel_Sync_Lock)
      - [x] [RCU](/0408_Linux_Kernel_Sync_RCU)
      - [x]
        [原子操作与内存屏障](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)
      - [x] [死锁与 lockdep](/0410_Linux_Kernel_Sync_Lockdep)
  - 容器基础
      - [x] [namespace](/0411_Linux_Kernel_Container_Namespace)
      - [x] [cgroup v2](/0412_Linux_Kernel_Container_cgroupv2)
      - [x] [capabilities](/0413_Linux_Kernel_Container_Capabilities)
      - [x] [chroot 与 pivot\_root](/0414_Linux_Kernel_Container_chroot)
  - 安全机制
      - [x] [LSM](/0415_Linux_Kernel_Security_LSM)
      - [x] [SELinux 与 AppArmor 原理](/0416_Linux_Kernel_Security_MAC)
      - [x] [内核加固](/0417_Linux_Kernel_Security_Hardening)
  - 追踪基础设施
      - [x] [tracepoint](/0418_Linux_Kernel_Trace_Tracepoint)
      - [x] [ftrace 原理](/0419_Linux_Kernel_Trace_ftrace)
      - [x] [perf
        events](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)
      - [x] [eBPF 原理](/0421_Linux_Kernel_Trace_eBPF)

## 6 驱动与内核开发

  - 驱动概览
      - [x] [Driver 概览](/0005_Driver)
      - [x] [字符设备 块设备 网络设备](/0422_Driver_Types)
      - [x] [用户态驱动](/0423_Driver_Userspace)
  - 内核模块
      - [x] [最小内核模块](/0424_Driver_Module_Hello)
      - [x] [insmod rmmod modprobe](/0425_Driver_Module_Tools)
      - [x] [模块参数](/0426_Driver_Module_Param)
      - [x] [模块依赖与导出符号](/0427_Driver_Module_Symbol)
      - [x] [DKMS](/0428_Driver_Module_DKMS)
  - 字符设备
      - [x] [file\_operations](/0429_Driver_Char_FileOperations)
      - [x] [cdev 与设备号](/0430_Driver_Char_cdev)
      - [x] [ioctl](/0431_Driver_Char_ioctl)
      - [x] [copy\_to\_user 与
        copy\_from\_user](/0432_Driver_Char_CopyUser)
      - [x] [poll 与 select](/0433_Driver_Char_poll)
      - [x] [mmap 驱动](/0434_Driver_Char_mmap)
  - 设备模型
      - [x] [kobject 与 sysfs](/0435_Driver_Model_kobject)
      - [x] [总线 设备 驱动](/0436_Driver_Model_Bus)
      - [x] [platform 驱动](/0437_Driver_Model_Platform)
      - [x] [udev 规则](/0438_Driver_Model_udev)
      - [x] [设备树](/0439_Driver_Model_DeviceTree)
      - [x] [ACPI](/0440_Driver_Model_ACPI)
  - 硬件接口
      - [x] [中断处理](/0441_Driver_Hardware_IRQ)
      - [x] [DMA](/0442_Driver_Hardware_DMA)
      - [x]
        [I2C](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)
      - [x]
        [SPI](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)
      - [x] [GPIO](/0445_Driver_Hardware_GPIO)
      - [x]
        [PCIe](https://junxnone.github.io/xwiki/#/0342_Hardware_PCIe)
      - [x] [USB 驱动](/0447_Driver_Hardware_USB)
      - [x]
        [电源管理](https://junxnone.github.io/xwiki/#/0415_Hardware_CPU_PowerMgmt)
      - [x] [固件加载](/0449_Driver_Hardware_Firmware)
  - 多媒体与显示
      - [x] [V4L2 框架](/0450_Driver_Media_V4L2)
      - [x] [V4L2 相机驱动](/0451_Driver_Media_Camera)
      - [x] [ISP 驱动](/0452_Driver_Media_ISP)
      - [x] [DRM 与 KMS](/0453_Driver_Media_DRM)
      - [x] [ALSA 音频](/0454_Driver_Media_ALSA)
      - [x] [framebuffer](/0455_Driver_Media_Framebuffer)
  - 显卡与加速器
      - [x] [NVIDIA 驱动](/0110_Ubuntu_Issues_NVIDIAGPUDriver)
      - [x] [Intel GPU i915 与 xe](/0456_Driver_GPU_Intel)
      - [x] [Intel Media Driver 与 VA-API](/0457_Driver_GPU_VAAPI)
      - [x] [计算加速器框架](/0458_Driver_GPU_Accel)
  - 内核调试
      - [x] [printk 与 dmesg](/0459_Driver_Debug_printk)
      - [x] [dynamic debug](/0460_Driver_Debug_DynamicDebug)
      - [x] [kprobe 与 ftrace](/0461_Driver_Debug_kprobe)
      - [x] [oops 与 panic 分析](/0462_Driver_Debug_Oops)
      - [x] [kgdb](/0463_Driver_Debug_kgdb)
      - [x] [QEMU 调试内核](/0464_Driver_Debug_QEMU)
      - [x] [KASAN 与 lockdep](/0465_Driver_Debug_KASAN)
  - 内核开发流程
      - [x] [代码风格 checkpatch](/0466_Driver_Dev_CodeStyle)
      - [x] [git 与补丁](/0467_Driver_Dev_Patch)
      - [x] [邮件列表与 send-email](/0468_Driver_Dev_Mailing)
      - [x] [kselftest](/0469_Driver_Dev_kselftest)
      - [x] [Rust for Linux](/0470_Driver_Dev_Rust)
  - 嵌入式构建
      - [x] [Yocto](/0084_Linux_Yocto)
      - [x] [Yocto 静态 IP](/0085_Linux_Yocto_SetStaticIP)
      - [x] [Buildroot](/0471_Linux_Embedded_Buildroot)
      - [x] [U-Boot](/0472_Linux_Embedded_UBoot)
      - [x] [BSP](/0473_Linux_Embedded_BSP)
