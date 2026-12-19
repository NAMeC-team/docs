# Set up your development environment
This guide will help you install all the necessary tools to compile and flash
most of our firmware, from the motor card firmware to the base station's firmware.

Tested in a Ubuntu 24.04 container.

 > [!IMPORTANT]
 > Even though mBed is now deprecated and its documentation is unavailable online,
 > we still use it at the time this is redacted (2026/12/19).
 > 
 > Transition to [mBed CE](https://mbed-ce.dev) or something else is planned.


## Toolchain installation
### Necessary binaries
Most of what is written here is taken directly from [6tron mBed setup tools docs](https://6tron.io/ressources_logicielles/mbed/setup-tools).

Install Git, Mercurial (for old mBed libraries) and Pipx (Python isolation with environments)

```bash
sudo apt install git mercurial pipx
```

Ensure that path is correctly modified with pipx-installed programs.
```bash
python3 -m pipx ensurepath
```
Close your terminal and open a new one to ensure pipx changes apply.

### Cross-compilation gcc
Compiling the firmware with your current version of `gcc` is not possible : the CPU your computer
uses is most likely different from the CPU used on the robots. We need to *cross-compile* the code to
a different target architecture : the ARM microprocessor chips used by the electronical cards of the robot.
You can check for yourself with the datasheet of the STM32L4A6RG CPU [here](https://www.st.com/resource/en/datasheet/stm32l4a6rg.pdf?download=true)

Install the latest version of the GNU ARM Embedded Toolchain :
1. Open the following link in your browser : [click me!](https://www.st.com/resource/en/datasheet/stm32l4a6rg.pdf?download=true)
2. Scroll down to the README and click on the link for version 16.2rel1
![](./assets/gnu_arm_toolchain_downloads.png)
3. Unfold the architecture you use (aarch64 for Macbooks, x86_64 for other). We will assume x86_64 here.
4. Select the variant ending with `arm-none-eabi.tar.xz`
![](./assets/gnu_arm_toolchain_selection.png)
5. Decompress the archive downloaded locally.

```bash
mkdir -p ~/.local/opt/gcc-arm-none-eabi/
tar -xf arm-gnu-toolchain-16.2.rel1-x86_64-arm-none-eabi.tar.xz --directory ~/.local/opt/gcc-arm-none-eabi/
```

> [!NOTE]
> If you encounter the error 
> ```
> tar (child): xz: Cannot exec: No such file or directory
> ```
> then `tar` tries to run a binary (named xz) it does not locate in your installation. Run the following and retry
> ```
> sudo apt install -y xz-utils
> ```

6. Run these commands to be able to run the cross-compiler without specifying the full path

```bash
echo 'export MBED_GCC_ARM_PATH="$HOME/.local/opt/gcc-arm-none-eabi/arm-gnu-toolchain-16.2.rel1-x86_64-arm-none-eabi/bin"' >> ~/.bashrc
echo 'export PATH=$MBED_GCC_ARM_PATH:$PATH' >> ~/.bashrc
```
7. Finally, restart a new terminal to apply the changes

### mbed-cli installation
This is the tool we use to compile our mBed projects.

Install a compiler and the headers to build required Python modules:

```bash
sudo apt install build-essential python3-dev
```

Install mbed-cli in a Python environment:

```bash
pipx install mbed-cli
pipx runpip mbed-cli install --upgrade "six>=1.16"
```


Check that the installation went well by trying this

```bash
mkdir -p /tmp/folder
cd /tmp/folder
mbed import mbed-os-example-blinky
cd mbed-os-example-blinky
mbed compile -t GCC_ARM -m NUCLEO_F401RE
```

If you see the following output after dozens of compilation progress lines :

```
Elf2Bin: mbed-os-example-blinky
| Module           |         .text |       .data |        .bss |
|------------------|---------------|-------------|-------------|
| [fill]           |       58(+58) |       0(+0) |     21(+21) |
| [lib]/c.a        |   5308(+5308) | 1568(+1568) |   373(+373) |
| [lib]/gcc.a      |     884(+884) |       0(+0) |       0(+0) |
| [lib]/misc       |     264(+264) |       0(+0) |     25(+25) |
| main.o           |       50(+50) |       0(+0) |       0(+0) |
| mbed-os/cmsis    |   6556(+6556) |   168(+168) | 5953(+5953) |
| mbed-os/drivers  |       70(+70) |       0(+0) |       0(+0) |
| mbed-os/hal      |     994(+994) |       4(+4) |     58(+58) |
| mbed-os/platform |   4462(+4462) |   260(+260) |   348(+348) |
| mbed-os/rtos     |       32(+32) |       0(+0) |       0(+0) |
| mbed-os/targets  |   5894(+5894) |       8(+8) |   382(+382) |
| Subtotals        | 24572(+24572) | 2008(+2008) | 7160(+7160) |
Total Static RAM memory (data + bss): 9168(+9168) bytes
Total Flash memory (text + data): 26580(+26580) bytes

Image: ./BUILD/NUCLEO_F401RE/GCC_ARM/mbed-os-example-blinky.bin
```
then congratulations ! Your installation is complete and you are now ready to enter the embedded world of our robots !