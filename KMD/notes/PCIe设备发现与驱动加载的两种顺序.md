# PCIe 设备发现与驱动加载的两种顺序

归档日期：2026-12-02

两种顺序的区别是：**Linux 先掌握设备信息，还是先掌握驱动信息。两者都具备后，Linux 才能完成匹配并调用 `probe()`。**

这里的“发现设备”指 Linux 已经通过枚举识别设备，并建立对应的 PCI 设备对象。以下以本仓库 `cim.ko` 的 PCIe 驱动调用关系说明流程。

## 一、先发现设备，再加载驱动

这是“加速卡开机前已经插好，系统启动后再加载 `cim.ko`”的典型流程。

```text
① 主机和设备上电
   完成必要的时钟、复位和 PCIe 链路训练
                  ↓
② Linux 扫描 PCIe 总线
   读取设备配置空间
                  ↓
③ Linux 发现加速卡
   读取 Vendor ID、Device ID、BAR 等信息
   建立 struct pci_dev，处理设备资源配置
                  ↓
④ 此时没有匹配的 KMD
   设备已被 Linux 记录，但尚未绑定专用驱动
   通常已经可以在 lspci 中看到
                  ↓
⑤ 用户或安装脚本执行 insmod cim.ko
   请求 Linux 加载模块
                  ↓
⑥ Linux 模块加载器调用 cm_init()
   这是 module_init(cm_init) 指定的入口
                  ↓
⑦ cm_init() 调用 cm_device_init()
                  ↓
⑧ cm_device_init() 调用 pci_register_driver()
   将设备 ID 表、probe/remove 回调等交给 PCI 子系统
                  ↓
⑨ Linux 检查已有、尚未绑定的 PCI 设备
   用设备身份与驱动 ID 表进行匹配
                  ↓
⑩ 匹配成功，Linux 调用 cm_pci_probe(pdev, id)
   pdev 指向前面已经发现的设备
                  ↓
⑪ KMD 初始化这块设备
   启用资源、映射 BAR、准备 DMA、中断和设备通信等
                  ↓
⑫ probe() 成功返回
   设备成功绑定到驱动
```

这里有两个关键点：

- **发现设备不需要加速卡 KMD 参与。** Linux 的 PCI 子系统可以读取配置空间并识别设备。
- **加载 KMD 通常不需要重新枚举整条总线。** Linux 可以直接用已经保存的设备对象进行匹配。

驱动注册时，对已有设备的匹配和 `probe()` 调用通常就会在注册过程中发生；某些内核配置或驱动设置可能采用异步探测。

平台固件可能已经在 Linux 启动前完成一轮枚举和资源分配。Linux 扫描时可检查并沿用有效配置，以上流程不表示所有资源都由 Linux 从头分配。

## 二、先加载驱动，再发现设备

以“系统已经运行，先加载驱动，再通过支持热插拔的方式接入设备”为例。

```text
① Linux 已经运行
   此时目标加速卡尚未被发现
                  ↓
② 用户或安装脚本执行 insmod cim.ko
                  ↓
③ Linux 模块加载器调用 cm_init()
                  ↓
④ cm_init() 调用 cm_device_init()
                  ↓
⑤ cm_device_init() 调用 pci_register_driver()
   将设备 ID 表、probe/remove 回调等交给 PCI 子系统
                  ↓
⑥ Linux 检查已有设备
   没有找到匹配的目标设备
   因而不会为这张卡调用 cm_pci_probe()
                  ↓
⑦ 驱动保持注册状态
   Linux 保存驱动信息
   驱动不需要自己不断扫描设备
                  ↓
⑧ 后来设备接入支持热插拔的平台
   完成必要的供电、复位和链路建立
                  ↓
⑨ Linux PCIe 热插拔机制触发下游扫描
   读取新设备的配置空间
                  ↓
⑩ Linux 发现加速卡
   建立 struct pci_dev，处理设备资源配置
                  ↓
⑪ Linux 检查已经注册的 PCI 驱动
   用新设备的身份与驱动 ID 表进行匹配
                  ↓
⑫ 匹配成功，Linux 调用 cm_pci_probe(pdev, id)
                  ↓
⑬ KMD 初始化这块设备
   启用资源、映射 BAR、准备 DMA、中断和设备通信等
                  ↓
⑭ probe() 成功返回
   设备成功绑定到驱动
```

如果设备是通过后续总线重新扫描才被发现，后半段流程也类似：**扫描发现设备 → 匹配已注册驱动 → 调用 `probe()`。**

“驱动保持注册状态”不表示驱动线程一直阻塞等待设备。它表示 Linux 保存了驱动对象，以便以后出现新设备时使用。

另外，PCI 驱动注册本身通常不要求现场必须存在匹配设备；但具体模块如果有额外的初始化要求，其加载结果仍由模块实现决定。这里的热插拔流程说明 Linux 的机制，不代表已经验证当前设备及驱动完整支持热插拔。

## 三、两种顺序对照

| 环节 | 先设备，后驱动 | 先驱动，后设备 |
|---|---|---|
| Linux 最先保存什么 | PCI 设备对象 | PCI 驱动对象 |
| 暂时缺少什么 | 匹配的驱动 | 匹配的设备 |
| 后续触发匹配的事件 | 驱动注册 | 新设备被发现并加入设备模型 |
| 匹配时检查什么 | 新驱动能否支持已有设备 | 已注册驱动能否支持新设备 |
| 谁调用 probe() | Linux PCI 驱动核心 | Linux PCI 驱动核心 |
| probe() 负责什么 | 初始化具体设备 | 初始化具体设备 |

两条流程最终汇合到同一个位置：

```text
路径一：发现设备 → 保存设备信息 → 注册驱动 ─┐
                                         ├→ Linux 匹配 → probe() → 设备初始化
路径二：注册驱动 → 保存驱动信息 → 发现设备 ─┘
```

**模块初始化和设备初始化也要分开理解：**一次加载 `cim.ko`，模块入口 `cm_init()` 执行一次；如果存在两块匹配的卡，Linux 会分别为它们调用 `cm_pci_probe()`，每次初始化一块具体设备。

## 四、本仓库的源码入口

- [安装脚本：insmod cim.ko](hpu-drv/script/install.ev.sh)
- [模块入口：module_init(cm_init)，以及 cm_init() 调用 cm_device_init()](hpu-drv/cm_init.c)
- [PCI 驱动：设备 ID 表、cm_pci_driver、pci_register_driver() 和 cm_pci_probe()](hpu-drv/arch/pci/pci.c)
