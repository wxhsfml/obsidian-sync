## 安装esptool
###  1. 检查python版本和系统平台字符串
~~~bash
~ $ python --version && python -c "import sys; print(sys.platform.lower())"Python 3.13.13
android
~~~
***如果当前python>=3.12那么返回的系统平台字符串就不是linux 这就需要修改`list_ports_posix.py`来绕过 此文件来自 `pyserial`包***
~~~bash
~ $ vim /data/data/com.termux/files/usr/lib/python3.13/site-packages/serial/tools/list_ports_posix.py
~~~
~~~vim
修改成
 29 if plat[:7] == 'android':    # Linux (confirmed)  # noqa
~~~
建议安装低于3.12版本的python
### 2. 先非依赖式安装esptool
esptool版本可以自选
~~~bash
pip install --no-deps esptool==4.8.1
~~~
### 3. 修改esptool的依赖
~~~bash
~ $ vim ../usr/lib/python3.13/site-packages/esptool-4.8.1.dist-info/METADATA
~~~
~~~vim
修改成
 30 Requires-Dist: bitstring!=4.2.0,==4.2.3
删除
 31 Requires-Dist: cryptography>=2.1.4
~~~
### 4. 模拟安装一遍
~~~bash
~ $ pip install --dry-run esptool==4.8.1
Requirement already satisfied: esptool==4.8.1 in /data/data/com.termux/files/usr/lib/python3.13/site-packages (4.8.1)
Collecting bitstring!=4.2.0,==4.2.3 (from esptool==4.8.1)
  Downloading bitstring-4.2.3-py3-none-any.whl.metadata (5.0 kB)
Collecting ecdsa>=0.16.0 (from esptool==4.8.1)
  Using cached ecdsa-0.19.2-py2.py3-none-any.whl.metadata (29 kB)
Collecting pyserial>=3.3 (from esptool==4.8.1)
  Using cached pyserial-3.5-py2.py3-none-any.whl.metadata (1.6 kB)
Collecting reedsolo<1.8,>=1.5.3 (from esptool==4.8.1)
  Using cached reedsolo-1.7.0-py3-none-any.whl.metadata (23 kB)
Collecting PyYAML>=5.1 (from esptool==4.8.1)
  Using cached pyyaml-6.0.5.tar.gz (139 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting intelhex (from esptool==4.8.1)
  Using cached intelhex-2.3.0-py2.py3-none-any.whl.metadata (2.7 kB)
Collecting argcomplete>=3 (from esptool==4.8.1)
  Using cached argcomplete-3.9.1-py3-none-any.whl.metadata (16 kB)
Collecting bitarray<3.0.0,>=2.9.0 (from bitstring!=4.2.0,==4.2.3->esptool==4.8.1)
  Downloading bitarray-2.9.3.tar.gz (132 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting six>=1.9.0 (from ecdsa>=0.16.0->esptool==4.8.1)
  Downloading six-1.17.0-py2.py3-none-any.whl.metadata (1.7 kB)
Would install PyYAML-6.0.5 argcomplete-3.9.1 bitarray-2.9.3 bitstring-4.2.3 ecdsa-0.19.2 intelhex-2.3.0 pyserial-3.5 reedsolo-1.7.0 six-1.17.0
~~~
### 5. 没有报错就正式安装
~~~bash
~ $ pip install esptool==4.8.1
Requirement already satisfied: esptool==4.8.1 in /data/data/com.termux/files/usr/lib/python3.13/site-packages (4.8.1)
Collecting bitstring!=4.2.0,==4.2.3 (from esptool==4.8.1)
  Using cached bitstring-4.2.3-py3-none-any.whl.metadata (5.0 kB)
Collecting ecdsa>=0.16.0 (from esptool==4.8.1)
  Using cached ecdsa-0.19.2-py2.py3-none-any.whl.metadata (29 kB)
Collecting pyserial>=3.3 (from esptool==4.8.1)
  Using cached pyserial-3.5-py2.py3-none-any.whl.metadata (1.6 kB)
Collecting reedsolo<1.8,>=1.5.3 (from esptool==4.8.1)
  Using cached reedsolo-1.7.0-py3-none-any.whl.metadata (23 kB)
Collecting PyYAML>=5.1 (from esptool==4.8.1)
  Using cached pyyaml-6.0.5.tar.gz (139 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting intelhex (from esptool==4.8.1)
  Using cached intelhex-2.3.0-py2.py3-none-any.whl.metadata (2.7 kB)
Collecting argcomplete>=3 (from esptool==4.8.1)
  Using cached argcomplete-3.9.1-py3-none-any.whl.metadata (16 kB)
Collecting bitarray<3.0.0,>=2.9.0 (from bitstring!=4.2.0,==4.2.3->esptool==4.8.1)
  Using cached bitarray-2.9.3.tar.gz (132 kB)
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
Collecting six>=1.9.0 (from ecdsa>=0.16.0->esptool==4.8.1)
  Using cached six-1.17.0-py2.py3-none-any.whl.metadata (1.7 kB)
Downloading bitstring-4.2.3-py3-none-any.whl (71 kB)
Downloading reedsolo-1.7.0-py3-none-any.whl (32 kB)
Downloading argcomplete-3.9.1-py3-none-any.whl (45 kB)
Downloading ecdsa-0.19.2-py2.py3-none-any.whl (150 kB)
Downloading pyserial-3.5-py2.py3-none-any.whl (90 kB)
Downloading six-1.17.0-py2.py3-none-any.whl (11 kB)
Downloading intelhex-2.3.0-py2.py3-none-any.whl (50 kB)
Building wheels for collected packages: bitarray, PyYAML
  Building wheel for bitarray (pyproject.toml) ... done
  Created wheel for bitarray: filename=bitarray-2.9.3-cp313-cp313-android_24_arm64_v8a.whl size=217365 sha256=e32066ed712d174b196d31c175e1e08a0a2be51a7eb510762ec49abfd79fcdd9
  Stored in directory: /data/data/com.termux/files/home/.cache/pip/wheels/da/6a/57/17600dd050786a0293a7b170f16909d3162cd6f2faa1c272a3
  Building wheel for PyYAML (pyproject.toml) ... done
  Created wheel for PyYAML: filename=pyyaml-6.0.5-cp313-cp313-android_24_arm64_v8a.whl size=46097 sha256=f5b7b7f68d79185d0b9a7686156362e3123cf6ce841a0add8d89be7e04501d66
  Stored in directory: /data/data/com.termux/files/home/.cache/pip/wheels/48/10/fa/6395e3791d68ca1237f4060d519d94d6e00d0db27f4cc15bd4
Successfully built bitarray PyYAML
Installing collected packages: reedsolo, pyserial, intelhex, bitarray, six, PyYAML, bitstring, argcomplete, ecdsa
Successfully installed PyYAML-6.0.5 argcomplete-3.9.1 bitarray-2.9.3 bitstring-4.2.3 ecdsa-0.19.2 intelhex-2.3.0 pyserial-3.5 reedsolo-1.7.0 six-1.17.0
~~~
### 6.解决报错
~~~bash
Traceback (most recent call last):
  File "/data/data/com.termux/files/usr/bin/esptool.py", line 34, in <module>
    import esptool
  File "/data/data/com.termux/files/usr/lib/python3.13/site-packages/esptool/__init__.py", line 41, in <module>
    from esptool.bin_image import intel_hex_to_bin
  File "/data/data/com.termux/files/usr/lib/python3.13/site-packages/esptool/bin_image.py", line 18, in <module>
    from .loader import ESPLoader
  File "/data/data/com.termux/files/usr/lib/python3.13/site-packages/esptool/loader.py", line 59, in <module>
    import serial.tools.list_ports as list_ports
  File "/data/data/com.termux/files/usr/lib/python3.13/site-packages/serial/tools/list_ports.py", line 31, in <module>
    from serial.tools.list_ports_posix import comports
  File "/data/data/com.termux/files/usr/lib/python3.13/site-packages/serial/tools/list_ports_posix.py", line 114, in <module>
    raise ImportError("Sorry: no implementation for your platform ('{}') available".format(os.name))
ImportError: Sorry: no implementation for your platform ('posix') available
~~~
python版本太高导致的 解决方法按第一步来
## 安装esp-idf(v5.4.1)
### 1. 安装sdk依赖的包
##### 先进入`proot-distro login debian`环境 交叉编译器工具链运行需要glibc
~~~bash
#apt-get install git wget flex bison gperf python3 python3-pip python3-venv cmake ninja-build ccache libffi-dev libssl-dev dfu-util libusb-1.0-0
apt-get install flex bison gperf python3-venv cmake ccache libffi-dev libssl-dev
~~~
##### 排除了一些会操控串口设备的包
~~~
root@localhost:~# apt-get install flex bison gperf ccache                  Reading package lists... Done                                              Building dependency tree... Done
Reading state information... Done
The following additional packages will be installed:
  libfl-dev libfl2 libhiredis0.14 m4
Suggested packages:                                                          bison-doc distcc | icecc build-essential flex-doc m4-doc
The following NEW packages will be installed:
  bison ccache flex gperf libfl-dev libfl2 libhiredis0.14 m4
0 upgraded, 8 newly installed, 0 to remove and 45 not upgraded.
Need to get 2,757 kB of archives.                                          After this operation, 7,576 kB of additional disk space will be used.      Do you want to continue? [Y/n] y
Get:1 http://deb.debian.org/debian bookworm/main arm64 m4 arm64 1.4.19-3 [276 kB]
Get:2 http://deb.debian.org/debian bookworm/main arm64 flex arm64 2.6.4-8.2 [411 kB]
Get:3 http://deb.debian.org/debian bookworm/main arm64 bison arm64 2:3.8.2+dfsg-1+b1 [1,152 kB]                                                       Get:4 http://deb.debian.org/debian bookworm/main arm64 libhiredis0.14 arm64 0.14.1-3 [33.8 kB]
Get:5 http://deb.debian.org/debian bookworm/main arm64 ccache arm64 4.8+really4.7.5-1 [570 kB]
Get:6 http://deb.debian.org/debian bookworm/main arm64 gperf arm64 3.1-1 [145 kB]                                                                     Get:7 http://deb.debian.org/debian bookworm/main arm64 libfl2 arm64 2.6.4-8.2 [84.1 kB]                                                               Get:8 http://deb.debian.org/debian bookworm/main arm64 libfl-dev arm64 2.6.4-8.2 [85.3 kB]                                                            Fetched 2,757 kB in 2s (1,297 kB/s)                                        debconf: delaying package configuration, since apt-utils is not installed
Selecting previously unselected package m4.
(Reading database ... 23667 files and directories currently installed.)
Preparing to unpack .../0-m4_1.4.19-3_arm64.deb ...
Unpacking m4 (1.4.19-3) ...
Selecting previously unselected package flex.
Preparing to unpack .../1-flex_2.6.4-8.2_arm64.deb ...
Unpacking flex (2.6.4-8.2) ...
Selecting previously unselected package bison.
Preparing to unpack .../2-bison_2%3a3.8.2+dfsg-1+b1_arm64.deb ...
Unpacking bison (2:3.8.2+dfsg-1+b1) ...
Selecting previously unselected package libhiredis0.14:arm64.
Preparing to unpack .../3-libhiredis0.14_0.14.1-3_arm64.deb ...
Unpacking libhiredis0.14:arm64 (0.14.1-3) ...
Selecting previously unselected package ccache.
Preparing to unpack .../4-ccache_4.8+really4.7.5-1_arm64.deb ...
Unpacking ccache (4.8+really4.7.5-1) ...                                   Selecting previously unselected package gperf.
Preparing to unpack .../5-gperf_3.1-1_arm64.deb ...                        Unpacking gperf (3.1-1) ...
Selecting previously unselected package libfl2:arm64.                      Preparing to unpack .../6-libfl2_2.6.4-8.2_arm64.deb ...
Unpacking libfl2:arm64 (2.6.4-8.2) ...
Selecting previously unselected package libfl-dev:arm64.
Preparing to unpack .../7-libfl-dev_2.6.4-8.2_arm64.deb ...
Unpacking libfl-dev:arm64 (2.6.4-8.2) ...
Setting up m4 (1.4.19-3) ...                                               Setting up gperf (3.1-1) ...
Setting up libfl2:arm64 (2.6.4-8.2) ...
Setting up bison (2:3.8.2+dfsg-1+b1) ...
update-alternatives: using /usr/bin/bison.yacc to provide /usr/bin/yacc (yacc) in auto mode
Setting up libhiredis0.14:arm64 (0.14.1-3) ...
Setting up flex (2.6.4-8.2) ...
Setting up ccache (4.8+really4.7.5-1) ...                                  Updating symlinks in /usr/lib/ccache ...
Setting up libfl-dev:arm64 (2.6.4-8.2) ...
Processing triggers for libc-bin (2.36-9+deb12u14) ...
~~~
### 2. 浅克隆esp-idf仓库
~~~bash
mkdir -p ~/esp
cd ~/esp
git clone -b v5.4.1 --depth 1 --recursive https://github.com/espressif/esp-idf.git
~~~
### 3. 导入环境变量
工具链安装路径
~~~bash
mkdir /opt/toolchain
export IDF_TOOLS_PATH="/opt/toolchain"
~~~
idf venv安装路径
~~~bash
export IDF_PYTHON_ENV_PATH="/opt/toolchain"
~~~
***注意termux python会使用android linker来dlopen 所以venv必须在namespace允许的路径下 比如/data/data 如果是debian python安装venv路径随便***
~~~bash
mkdir /data/data/com.termux/files/home/idf-venv
export IDF_PYTHON_ENV_PATH="/data/data/com.termux/files/home/idf-venv"
~~~
### 4. 修改工具链安装脚本
~~~bash
vim ~/esp/esp-idf/tools/idf_tools.py
~~~
~~~vim
 217行 PLATFORM_FROM_NAME表中添加一行
 'Android-aarch64': PLATFORM_LINUX_ARM64,
~~~
### 5. 修改idf venv包依赖清单
由于android平台/dev访问受限制 可以注释掉一些工具减少报错
~~~bash
vim ~/esp/esp-idf/tools/requirements/requirements.core.txt
~~~
~~~vim
importlib_metadata; python_version < "3.8"                                 click
pyserial
cryptography                                                              pyparsing
pyelftools
idf-component-manager                                                      #esp-coredump
#esptool
esp-idf-kconfig                                                            #esp-idf-monitor
esp-idf-nvs-partition-gen
esp-idf-size                                                               esp-idf-panic-decoder
pyclang                                                                    construct                                                                  rich                                                                       psutil
~~~
修改一下包版本限制文件
~~~bash
vim /opt/toolchain/espidf.constraints.v5.4.txt
~~~
~~~vim
#注释掉esptool的版本约束 因为老版本的esptool会依赖一些额外的包
30  #esptool~=4.14
#因为手动补的包会被install.sh升级导致报错 所以要固定pydantic-core版本
323 pydantic-core==2.46.4;
~~~
***需要手动安装这些依赖包 因为官方pip源没有android平台的wheel会触发源码构建导致rustc报错***
~~~bash
$IDF_PYTHON_ENV_PATH/bin/python -m pip install --dry-run --index-url https://nsyhykui.github.io/python_wheels_for_termux/simple/ psutil
~~~
~~~bash
$IDF_PYTHON_ENV_PATH/bin/python -m pip install --dry-run --index-url https://pypi.flet.dev --extra-index-url https://pypi.org/simple cryptography==43.0.1
~~~
~~~bash
$IDF_PYTHON_ENV_PATH/bin/python -m pip install --index-url https://nsyhykui.github.io/python_wheels_for_termux/simple/ pydantic-core
~~~
### 6. 运行安装脚本
~~~bash
cd ~/esp/esp-idf && ./install.sh esp32s3 && . ./export.sh
~~~