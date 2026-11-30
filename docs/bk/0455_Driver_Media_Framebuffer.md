-----

| Title     | Driver Media Framebuffer                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:40Z`                               |
| Updated @ | `2026-11-30T03:27:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/455) |

-----

# framebuffer

**framebuffer（帧缓冲，fbdev）**是 Linux
最早、最简单的图形显示接口：把屏幕抽象成一块**线性内存**（每个像素若干字节），用户态通过
`/dev/fb0` **直接写这块内存**就能改变屏幕内容，无需 GPU
驱动或窗口系统。它至今仍用于**启动早期画面、虚拟控制台（fbcon）、嵌入式小屏**和
Plymouth 启动动画。现代 GPU 的显示管理由 [DRM 与 KMS](0453_Driver_Media_DRM.md)
负责，fbdev 现在多是 DRM 提供的**兼容仿真层**。

## 概念

``` mermaid
flowchart LR
    A["应用 写像素"] -->|"mmap dev fb0"| B["帧缓冲内存 显存或系统内存"]
    B --> C["显示控制器 扫描输出"]
    C --> D["显示器"]
    E["fbcon 内核文本控制台"] --> B
    F["DRM fbdev 仿真"] --> B
```

图中：

  - 应用把 `/dev/fb0` **mmap** 到进程地址空间，每个像素的位置由 `y * stride + x *
    bytes_per_pixel` 决定，写入即显示，见 [mmap 驱动](0434_Driver_Char_mmap.md)。
  - **fbcon** 是内核在帧缓冲上渲染文本控制台（tty1–tty6）的驱动；现代内核里 `/dev/fb0` 通常由 **DRM
    驱动的 fbdev 仿真**提供，而不是传统的 fbdev 驱动。
  - 显示控制器按固定频率（如 60 Hz）从帧缓冲读取像素扫描输出，**没有硬件加速**（拷贝、缩放、混合都由 CPU 完成）。

## 参数与像素格式

``` bash
ls -l /dev/fb*                           # fb0 fb1 ...
fbset -i                                 # 当前模式：分辨率、虚拟分辨率、色深、时序
cat /sys/class/graphics/fb0/virtual_size ; cat /sys/class/graphics/fb0/bits_per_pixel
cat /sys/class/graphics/fb0/name         # inteldrmfb / simpledrmdrmfb / vesafb ...
cat /sys/class/graphics/fb0/stride
```

| 参数                              | 含义                                           |
| ------------------------------- | -------------------------------------------- |
| `xres` × `yres`                 | 可见分辨率                                        |
| `xres_virtual` × `yres_virtual` | 虚拟分辨率（可大于可见，用于**平移/双缓冲**）                    |
| `bits_per_pixel`                | 每像素位数：16（RGB565）、24、32（XRGB8888）             |
| `line_length`（stride）           | **每行字节数**，可能大于 `xres × bpp/8`（对齐填充），计算偏移必须用它 |
| `red/green/blue/transp`         | 各分量的位偏移与长度                                   |

表中易错点是 **stride**：直接用宽度乘字节数会得到错位的"斜条纹"图像。

## 用户态示例

``` c
#include <linux/fb.h>
#include <sys/mman.h>
#include <fcntl.h>
#include <sys/ioctl.h>

int fd = open("/dev/fb0", O_RDWR);
struct fb_var_screeninfo v; struct fb_fix_screeninfo f;
ioctl(fd, FBIOGET_VSCREENINFO, &v);                 // 可变信息：分辨率 bpp
ioctl(fd, FBIOGET_FSCREENINFO, &f);                 // 固定信息：line_length smem_len
uint8_t *fb = mmap(NULL, f.smem_len, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);

for (int y = 100; y < 200; y++)
    for (int x = 100; x < 300; x++) {
        uint32_t *p = (uint32_t *)(fb + y * f.line_length + x * (v.bits_per_pixel / 8));
        *p = 0x00FF0000;                           // XRGB8888：红色矩形
    }
munmap(fb, f.smem_len); close(fd);
```

``` bash
cat /dev/urandom > /dev/fb0                         # 满屏噪点（需 root，在 tty 下）
dd if=/dev/zero of=/dev/fb0 bs=4M                   # 清屏（黑）
fbi -d /dev/fb0 -T 1 image.png                      # 在控制台显示图片
fbgrab screenshot.png                               # 截图
mplayer -vo fbdev2 video.mp4                        # 控制台播放视频（旧）
```

接口基于 [ioctl](0431_Driver_Char_ioctl.md) 与
`mmap`。使用前通常要切到文本控制台（Ctrl+Alt+F3）并确保没有图形服务器占用显示（X/Wayland
合成器通常是 DRM master，会阻止 fbdev 写入）。

## 内核驱动结构

``` c
static struct fb_ops my_fb_ops = {
    .owner        = THIS_MODULE,
    .fb_check_var = my_check_var,         // 检查用户请求的模式是否可行
    .fb_set_par   = my_set_par,           // 应用到硬件
    .fb_setcolreg = my_setcolreg,         // 调色板（索引色）
    .fb_blank     = my_blank,             // 熄屏/DPMS
    .fb_fillrect  = cfb_fillrect,         // 通用软件绘制函数
    .fb_copyarea  = cfb_copyarea,
    .fb_imageblit = cfb_imageblit,
    .fb_mmap      = my_mmap,
};

info = framebuffer_alloc(sizeof(struct my_par), dev);
info->fbops = &my_fb_ops;
info->screen_base = dma_alloc_wc(...);     // 显存或 DMA 缓冲，见 DMA
info->fix.smem_len = ...; info->var.xres = 800; ...
register_framebuffer(info);                // 创建 /dev/fb0
```

**新驱动应使用 DRM**；fbdev 已进入维护模式，社区只接受 bug 修复。小 SPI/并口 LCD（`fbtft`）也已迁移到
`drivers/gpu/drm/tiny/`，见 [SPI](0444_Driver_Hardware_SPI.md)。

## 启动阶段的 framebuffer

| 驱动                                 | 说明                                                                                |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| `efifb` / `simplefb` / `simpledrm` | 使用**固件（UEFI GOP）或 bootloader 设置好的帧缓冲**显示早期画面，不需要真正的 GPU 驱动；`simpledrm` 现在是 DRM 版本 |
| `vesafb`（旧）                        | BIOS VESA 模式                                                                      |
| 真正的 KMS 驱动（i915/amdgpu）            | 加载后**接管**帧缓冲，可能出现闪烁/分辨率切换                                                         |

``` bash
dmesg -T | grep -iE 'efifb|simpledrm|fb0|framebuffer|Console: switching'     # 见 dmesg 文章
```

内核参数
`video=1920x1080@60`、`video=HDMI-A-1:1280x720@60`、`fbcon=font:TER16x32`（大字体，HiDPI
屏）、`nomodeset`（禁用 KMS，使用 efifb），见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 控制台与 fbcon

``` bash
cat /sys/class/graphics/fbcon/rotate            # 旋转控制台
echo 1 | sudo tee /sys/class/graphics/fbcon/rotate_all
sudo setfont ter-v32n                           # 设置控制台字体（HiDPI 用大字）
con2fbmap 1 0                                   # 虚拟终端到 fb 的映射
```

没有图形环境的服务器/嵌入式设备，`fbcon` 就是你看到的控制台；串口控制台 `console=ttyS0` 则不使用
framebuffer。

## 常见问题

1.  **`/dev/fb0` 不存在**：内核没启用 `CONFIG_FB`/DRM fbdev 仿真；`nomodeset` 与 KMS
    冲突；用 `ls /sys/class/graphics`。
2.  **写了没显示**：图形服务器占用；不在文本控制台；`/dev/fb1` 才是目标屏。
3.  **画面斜条纹/错位**：用了宽度而不是 `line_length`；像素格式不匹配（BGR vs RGB）。
4.  **颜色不对**：`red/green/blue` 偏移与 `bits_per_pixel`，RGB565 与 XRGB8888 混用。
5.  **刷新慢/撕裂**：fbdev 无硬件加速与 vsync；使用 DRM/KMS 的 page flip，见 [DRM 与
    KMS](0453_Driver_Media_DRM.md)。
6.  **嵌入式小屏选 fbdev 还是 DRM**：新项目选 DRM（tiny 驱动），fbdev 兼容用 DRM 的 fbdev 仿真。

## 相关文章

  - [DRM 与 KMS](0453_Driver_Media_DRM.md)
  - [mmap 驱动](0434_Driver_Char_mmap.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [ioctl](0431_Driver_Char_ioctl.md)
