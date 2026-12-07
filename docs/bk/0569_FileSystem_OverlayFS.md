-----

| Title     | FileSystem OverlayFS                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:23Z`                               |
| Updated @ | `2026-12-07T03:38:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/569) |

-----

# OverlayFS

OverlayFS
是一种**联合文件系统**：把多个目录层叠成一个统一视图。下层（lowerdir）只读，上层（upperdir）可写，修改发生在上层，下层保持不变。它是
**Docker 容器镜像分层**的默认存储驱动，也用于 live CD 与只读根文件系统。内核实现见 [OverlayFS
实现](0745_Linux_Kernel_OverlayFS.md)。

## 结构

``` mermaid
flowchart TB
    M["merged 合并视图 容器看到的根"] --> U["upperdir 可写层 修改与新文件"]
    M --> L1["lowerdir 层 2 只读"]
    M --> L2["lowerdir 层 1 只读 基础镜像"]
    W["workdir 内部使用 必须与 upper 同文件系统"] -.-> U
```

图中：merged 是对外呈现的目录；读取时从上往下找，找到第一个即返回；写入总是落到 upperdir。`workdir` 是
overlayfs 内部的原子操作临时目录。

## 手动挂载

``` bash
mkdir -p /tmp/ov/{lower,upper,work,merged}
echo base > /tmp/ov/lower/a.txt
sudo mount -t overlay overlay \
  -o lowerdir=/tmp/ov/lower,upperdir=/tmp/ov/upper,workdir=/tmp/ov/work /tmp/ov/merged
echo changed > /tmp/ov/merged/a.txt      # 实际写到 upper
cat /tmp/ov/lower/a.txt                  # 仍是 base
ls /tmp/ov/upper                         # a.txt 的新版本（copy-up）
rm /tmp/ov/merged/a.txt
ls -l /tmp/ov/upper                      # 出现 whiteout 字符设备文件 c 0:0
```

多层 lowerdir 用冒号，**左边优先级高**：`lowerdir=/l2:/l1`。

## 关键行为

| 操作        | 结果                               |
| --------- | -------------------------------- |
| 读         | 从上到下找第一个存在的文件                    |
| 修改下层文件    | **copy-up**：先复制到上层，再修改           |
| 删除下层文件    | 在上层创建 **whiteout** 标记遮盖          |
| 删除下层目录    | 创建 opaque 目录标记                   |
| 新建文件      | 直接在上层创建                          |
| rename 目录 | 默认返回 `EXDEV`（`redirect_dir` 可改变） |

## 在 Docker 中

``` bash
docker info | grep -i 'storage driver'          # overlay2
docker inspect <c> -f '{{json .GraphDriver.Data}}'
# LowerDir 各镜像层 / UpperDir 容器可写层 / MergedDir 合并视图
sudo ls /var/lib/docker/overlay2/
```

镜像层只读共享，所以同一镜像启动多个容器只占用一份基础层空间，见
[镜像与容器](0296_Linux_Container_Docker_Image.md)。

## 应用

  - 容器与容器运行时（`runc`、`containerd`）的根文件系统。
  - **只读系统 + 可写层**：嵌入式设备 squashfs 根 + overlay（见 [squashfs
    与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md)）。
  - Live USB：ISO 的只读层 + 内存/持久化可写层。

## 限制

  - 不支持 NFS 作为 upper；upper 与 work 必须同一文件系统。
  - 对大文件的首次小改动会触发整文件 copy-up，数据库类负载建议用 volume 绕开。
  - 某些文件系统特性（如 inotify 对下层修改）的表现需要注意。

## Reference

  - [内核文档 overlayfs](https://docs.kernel.org/filesystems/overlayfs.html)
