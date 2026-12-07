-----

| Title     | Linux Dev KernelCI                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:37Z`                               |
| Updated @ | `2026-12-07T03:44:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/867) |

-----

# KernelCI 与 0-day

内核开发者每天提交大量补丁，**自动化构建与测试基础设施**必不可少。**0-day（Intel 的 Linux Kernel Test
Robot）** 对邮件列表补丁与 git 分支做**编译、静态检查、性能回归测试**并给出报告；**KernelCI**
是社区驱动的**多硬件、多配置的启动与回归测试**平台。**syzbot** 做模糊测试（见
[syzkaller 模糊测试](0861_Linux_Debug_Syzkaller.md)）。

## 对比

| 系统                                           | 做什么                                                                                                                                  | 特点                                                    |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| **0-day / kernel test robot**（lkp-tests）     | 对 git 树/补丁**构建**（几百种 config、多架构）、`sparse`/`smatch`/`coccinelle`、`checkpatch`、**启动测试**、**性能基准（Phoronix、fio、netperf、will-it-scale）回归** | **邮件报告**（`kernel test robot <lkp@intel.com>`），响应快，覆盖广 |
| **KernelCI**                                 | 在**真实硬件与虚拟机**（LAVA 实验室）上**启动内核并运行测试**（kselftest、LTP、v4l2-compliance），汇总到 dashboard                                                   | 覆盖板级差异（ARM/RISC-V 开发板），Linux 基金会项目                    |
| **syzbot**                                   | 模糊测试，崩溃自动报告                                                                                                                          | 动态漏洞发现                                                |
| **LKFT**（Linaro）                             | 对 LTS/mainline 大量回归测试                                                                                                                |                                                       |
| **CKI**（Red Hat）                             | RHEL/Fedora 与上游                                                                                                                      |                                                       |
| **Intel GFX CI**、**NVIDIA/AMD CI**、**KCIDB** | 子系统/厂商 CI，**KCIDB** 汇总各 CI 结果                                                                                                        |                                                       |

## 0-day 报告怎么读

补丁邮件后你可能收到：

``` text
[linus:master] BUILD REGRESSION 3c1a...
config: arm64-randconfig-r001-20250101
drivers/foo/foo.c:123:10: error: implicit declaration of function 'foo_helper'
...
If you fix the issue in a separate patch/commit (i.e. not just a new version of the same patch/commit), kindly add following tags
| Reported-by: kernel test robot <lkp@intel.com>
| Closes: https://lore.kernel.org/oe-kbuild-all/...
```

处理：用报告里的 **config** 重现（`wget` config，`make ARCH=arm64
olddefconfig`），修复后用 `Reported-by:` 与 `Closes:` 标签致谢并关联，见
[MAINTAINERS 与 b4](0865_Linux_Dev_MaintainersB4.md)。**性能回归**报告（`kernel
test robot noticed a 25.3% regression of
will-it-scale.per_process_ops`）给出复现脚本：

``` bash
git clone https://github.com/intel/lkp-tests.git ; cd lkp-tests ; sudo bin/lkp install job.yaml ; sudo bin/lkp run job.yaml       # 复现性能测试
```

## 本地复现 CI

``` bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- allmodconfig ; make -j$(nproc) W=1              # 交叉编译，见 [交叉编译](0550_Tools_Dev_CrossCompile.md)
make C=2 drivers/foo/ ; make coccicheck ; scripts/checkpatch.pl --strict 0001.patch            # 见 [sparse 与 Coccinelle](0862_Linux_Debug_SparseCoccinelle.md)
./tools/testing/kunit/kunit.py run                                                              # 见 [KUnit](0866_Linux_Dev_KUnit.md)
make -C tools/testing/selftests TARGETS=net run_tests                                            # 见 [kselftest](0469_Driver_Dev_kselftest.md)
```

## KernelCI 使用

``` mermaid
flowchart LR
    A["内核树更新 mainline next stable 子系统树"] --> B["KernelCI 构建 多架构 多 config"]
    B --> C["提交 测试作业 到 LAVA 实验室 真实开发板 QEMU"]
    C --> D["启动 并 运行 kselftest LTP v4l2 igt 等"]
    D --> E["结果 到 KCIDB dashboard 邮件回归报告"]
    E --> F["开发者 bisect 修复 回归"]
```

图中：KernelCI 的价值在于**真实硬件覆盖**（不同 SoC、驱动、设备树），能发现 QEMU 抓不到的板级回归；**自动
bisect** 缩小到引入提交。

  - 看板：`https://dashboard.kernelci.org/`（按树/分支/硬件/测试过滤）。
  - 把自己的开发板接入：搭建 **LAVA lab** 并向 KernelCI 注册，让社区在你的硬件上测试（设备树 + 驱动覆盖）。
  - 子系统维护者订阅**回归邮件**，对 `regression` 标签优先处理。

## 对开发者的建议

1.  提交前本地跑**多架构编译**、`W=1`、`C=2`、`checkpatch`，减少 0-day 噪声。
2.  **把测试写进内核**（KUnit、kselftest），CI 才能执行。
3.  收到回归邮件尽快回复并给出修复；`Fixes:` 提交需要 `Cc: stable`，见
    [稳定版回移流程](0868_Linux_Dev_StableBackport.md)。
4.  性能敏感的改动留意 0-day 性能报告，见 [性能回归测试](0638_Linux_Perf_Regression.md)。
5.  为你维护的驱动，**确保能在 QEMU/虚拟设备**上自测，才能被 CI 覆盖。

## Reference

  - [KernelCI](https://kernelci.org/)
  - [lkp-tests](https://github.com/intel/lkp-tests)
