# Masscan 1.3.2：802.1Q 网关 ARP 应答修复

本目录的补丁和仓库根目录的 `masscan.exe` 用于修复 CF-IP v3.5 Windows 图形界面在校园网中无法自动获取网关 MAC 的问题。

## 原因

Masscan 1.3.2 的 `stack_arp_resolve()` 只有在显式传入 `--vlan` 时才按带标签的报文解析。部分校园网会接受未打标签的 ARP 请求，却在网关上加上 802.1Q 标签后再返回应答，导致图形界面在未配置 VLAN 参数时丢弃有效应答，最后只能手填 `--router-mac`。

## 修改

- 自动识别普通 ARP、802.1Q（`0x8100`）、802.1ad/QinQ（`0x88A8`）及 `0x9100` 标签。
- 支持多层 VLAN 标签，不再依赖必须显式设置 `--vlan`。
- 在每次解析前清理有效标志，避免截断报文沿用上一次解析结果。
- 添加离线回归测试，覆盖普通 ARP、单层/双层 VLAN、非 ARP 和截断报文。
- 增加 MinGW 兼容保护，避免新版 MinGW 的 `clock_gettime` 声明冲突。

发送逻辑保持不变；本修复只扩大接收端对网关 ARP 应答的兼容性。

## 使用

将仓库根目录的 `masscan.exe` 复制到 CF-IP v3.5 图形界面目录，替换同名文件。替换前请备份原文件。之后可正常从图形界面启动，无需因上述带标签应答而手填网关 MAC。

文件信息：

- 基础版本：Masscan 1.3.2（`06902c40d1494881c17b7968ef530e1d6bbd320c`）
- 构建标识：`1.3.2-vlan-arp`
- 架构：Windows x86 32 位，与 CF-IP v3.5 原文件一致
- SHA-256：`5519E15176285E648EF54182EEF5605D83C241A4C1CA621832B0E4131D146BF1`

## 验证

```powershell
.\masscan.exe --version
.\masscan.exe --selftest
.\masscan.exe --iflist
```

完整回归测试应输出 `regression test: success!`。`--iflist` 用于确认本机 Npcap/WinPcap 能正常加载，不会发起扫描。实际校园网链路上的自动网关解析仍应在目标网络中验证。

## 从源码构建

在 Ubuntu 中安装 `make` 和 `gcc-mingw-w64-i686`，获取 Masscan 1.3.2 源码并应用本目录补丁。新版 MinGW 在大小写敏感文件系统上需要以下头文件名兼容链接：

```bash
mkdir -p vs10/include
ln -sf /usr/share/mingw-w64/include/winsock.h vs10/include/WinSock.h
ln -sf /usr/share/mingw-w64/include/winsock2.h vs10/include/WinSock2.h
ln -sf /usr/share/mingw-w64/include/ws2tcpip.h vs10/include/WS2tcpip.h
ln -sf /usr/share/mingw-w64/include/windows.h vs10/include/Windows.h
make clean
make -j4 CC=i686-w64-mingw32-gcc GITVER=1.3.2-vlan-arp \
  LIBS="-liphlpapi -lws2_32" LDFLAGS="-static"
i686-w64-mingw32-strip bin/masscan.exe
```

Masscan 的许可证仍适用；本补丁不包含任何第三方闭源代码。
