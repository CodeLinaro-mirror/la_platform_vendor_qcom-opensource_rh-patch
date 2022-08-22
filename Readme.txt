emac driver patch integration notes
======================================
Files in patches
deconfig
0001-arm64-defconfig-enable-EMAC-V3-support.patch
0002-arm64-config-make-stmmac-in-build.patch
dtsi
0001-gcc-add-emac-gdsc-for-sc8280sp.patch
0002-arm64-dts-qcom-Add-emac-config.patch
other
0001-net-ethernet-disable-some-ethernet-drivers.patch

stmmac
phase1
0001-net-stmmac-fix-a-null-pointer-dereference.patch
0001-net-stmmac-Fix-ethtool-get-reg-crash.patch
0001-net-stmmac-Change-HW-address-for-DMA-and-MTL-for-VER.patch
0001-net-stmmac-SDx55-EMAC-HW-configuration-changes.patch
0002-net-stmmac-Add-support-for-smmu-enablement.patch
0003-net-stmmac-Add-IO-Macro-changes-HW-V3.patch
0004-net-stmmac-Add-support-for-Mac2Mac.patch
0005-net-stmmac-Making-sure-to-not-register-for-phylink-f.patch
0006-net-stmmac-support-88Q5072-mac-switch.patch
phase2
0001-net-phy-add-88EA1512-to-Marvell-PHY-driver.patch
0001-net-stmmac-Add-support-for-PHY-interrupts.patch
0002-net-stmmac-add-support-for-marvel-phy.patch
0003-net-stmmac-bring-up-emac0-instance.patch
0004-net-stmmac-Add-debugfs-entries.patch
0001-net-stmmac-add-register-reading-to-debugfs.patch
Phase3
0001-arm64-dts-qcom-Add-io-macro-settings-to-emac-nodes.patch
0001-net-stmmac-SDx55-add-pps-signal-and-interrupts-suppo.patch
0002-net-stmmac-Enable-PPS0-on-bootup.patch
0003-net-stmmac-Add-multi-queue-support.patch
0004-net-stmmac-Add-support-for-pps-alignment-feature.patch
0005-net-stmmac-Support-eth-type-based-TX-intr-moderation.patch
0006-net-stmmac-Adding-IO-macro-and-HSR-settings.patch
0007-net-stmmac-HSR-seq-programming-in-ethqos_configure_m.patch

Porting instruction:
- patches are on top of refs/heads/clo/centos/automotive-qcom-wip (52/4171652/1)
- patches under deconfig, dtsi and other are for eth BU reference
- follow the order above to apply the stmmac patches
- stmmac driver porting can be sparated by 2 phases
	build only with phase 1 - can test one ethernet instance with mac2mac config.
	build with both phase 1 and phase 2 - both eth0 (phy) and eth1 (mac2mac) are supported
	phase 3 is to support AVB and config io macro from DT. Not affect emac driver BU.

Test instruction with phase 1:
- ip addr - check ethernet interface, should see eth0 from phase 1
- ifconfig eth0 192.168.1.5 up - bring up ethernet interface with ip address
- Connect ethernet cable between device 1000Base-T port and PC.
  The new ethernet connection will show in Network status
  Config Link Parter PC: Add ip address 192.168.1.10 in properties setting TCP/IPV4 advanced
- ping 192.168.1.5 from PC
- ping 192.168.1.10 from device
- Push iperf3 to device and run data traffic test 

Limitation:
- with phase 2, you can bring up either eth interface to test but not both.
- concurrence of 2 interfaces are not verified/supported by now.
- 0001-arm64-dts-qcom-Add-io-macro-settings-to-emac-nodes.patch must apply with phase3 together.
	Otherwise eth interface won't work due to wrong configuration.
- AVB and PTP features are not able to verify by now.
