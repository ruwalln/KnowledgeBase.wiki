# NVIDIA Quadro FX 4800

## HowTo create Device Properties List for OpenCore

For example NVIDIA GraphicCards has been dropped from macOS since 12.+ Monterey. A bunch of prerequisite has to be fullfilled before NV graphicards can be used. 

With legacy Nvidia GPUs, macOS has difficulties enabling acceleration due to many missing properties. To work around this, we can inject properties into IOService for macOS to easily interpret. In Opencore you can easily inject "Device Properties" using OpenCore Configurator or PropperTree.

Prerequisites :

 * You have installed a running version of macOS <= 11.+
 * Your GPU chip is either Fermi or older
   - Kepler and newer do not need Device Property injection
   - Info: please check your GPU chip here [TechPowerUp Website](https://www.techpowerup.com/gpu-specs/quadro-k4000.c1841)
 * You have to load .kext [Lilu](https://github.com/acidanthera/Lilu/releases) and [WhatEverGreen](https://github.com/acidanthera/WhateverGreen/releases) Kernel Extensions.
   - To check this please use the following shell command by open a "CommandShellWindow". So make sure both are loaded in your EFI configuration.

```
       kextstat | grep -E "Lilu|WhateverGreen"
```
  * BootArgs for NVIDIA graphics adapter and how to use this inside Opencores EFI configuration.
    - If you get a blackscreen situation you can disable NVIDIA adapters using :
```
       nv_disable=1
```
    - Please note "nvda_drv=1" is obsolete. To use NVIDIA webdriver package use the following NVRAM variable.

   