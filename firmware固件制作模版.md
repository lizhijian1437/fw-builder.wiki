## 项目目录结构

```
.
├── build #该目录是结果输出目录，动态生成
│   └── nodes
│       ├── example #该目录的名称与根目录名称相同
│       │   ├── image
│       │   ├── ipk_install
│       │   ├── out
│       │   └── rootfs
│       └── package
│           └── ipk
├── fwb.n
├── nodes
│   └── package
│       ├── file
│       └── fwb.n
└── toolchains
    └── openwrt_arm_cortex-a9+neon
        ├── host
        ├── toolchain-arm_cortex-a9+neon_gcc-7.5.0_musl_eabi
        └── toolchain.sh

```

## 模版使用方法

* fwb.n

```
#主节点负责安装、删除ipk包以及固件制作
TEMPLATE := firmware

#包管理使用的是opkg，需要提供安装包的架构
ARCH := arm_cortex-a9+neon

#依赖pkg1和pkg2，该案例中根文件系统路径build/template/example/rootfs
DEPEND := [
    package
]

#需要从根文件系统删除的包，该案例中根文件系统路径build/template/example/rootfs
OPKG_RMPKG_LIST := [
    package2
]

#设置固件大小，如果不设置则使用文件原始大小
FIRMWARE_SIZE := 33554432

#分区表编写，制作固件，该案例中生成的固件会在build/template/example/image
PARTITION := [
    #FILL表示段间填充，第二个参数表示填充的值
    FILL  | 0xff 
    #第一个参数表示文件地址，第二个参数表示文件，此处为案例
    0x400 | ${BUILD_DIR}/u-boot.imx
]

TRACE := {
    #每个阶段的前后都有钩子事件
    echo "$1"
}
```

* nodes/package/fwb.n
```
#子节点负责编译以及ipk包的制作
#PACKAGE的版本是必填参数
PACKAGE_VERSION := v1

#若输出目录是${FBAU_IPK_TO_ROOTFS}，则表明安装进rootfs，若不填默认是build/template/example/out
PACKAGE_OUT := ${FBAU_IPK_TO_ROOTFS}

#包管理使用的是opkg，需要提供安装包的架构
ARCH := arm_cortex-a9+neon
#设置工具链,工具链与架构的值相同,工具链在toolchains目录中设置
TOOLCHAIN := openwrt_arm_cortex-a9+neon

TRACE := {
    echo "$1"
    if [ "$1" == "PKG_BUILD_BEGIN" ];then
        #FBAU_IPK_ROOT是ipk包的根目录
        cp file ${FBAU_IPK_ROOT}
    fi
}
```

* toolchains/openwrt_arm_cortex-a9+neon/toolchain.sh
```
#该文件是工具链环境配置案例，其他工具链接入可参照该文件
#!/bin/bash
export ARCH=arm
export STAGING_DIR="NULL"
export CROSS_COMPILE=arm-openwrt-linux-
#FBAU_TOOLCHAIN_DIR是工具链目录
export CROSS_TOOLS="${FBAU_TOOLCHAIN_DIR}/toolchain-arm_cortex-a9+neon_gcc-7.5.0_musl_eabi/bin"
export LDFLAGS="${LDFLAGS} -L${FBAU_TOOLCHAIN_DIR}/lib"
export CFLAGS="${CFLAGS} -I${FBAU_TOOLCHAIN_DIR}/include"
export CC="${CROSS_TOOLS}/${CROSS_COMPILE}gcc"
export CXX="${CROSS_TOOLS}/${CROSS_COMPILE}g++"
export LD="${CROSS_TOOLS}/${CROSS_COMPILE}ld"
export AR="${CROSS_TOOLS}/${CROSS_COMPILE}ar"
export OBJCOPY="${CROSS_TOOLS}/${CROSS_COMPILE}objcopy"
export STRIP="${CROSS_TOOLS}/${CROSS_COMPILE}strip"
if [ "$PATH" == "" ];then
    export PATH="${CROSS_TOOLS}"
else
    export PATH="${PATH}:${CROSS_TOOLS}"
fi
```

进入项目根目录，调用fw-build/build.sh

功能：使用firmware模版，主节点依赖package节点，package节点会制作ipk包，主节点会从根文件系统中删除package2这个包（当前案例中不存在），然后把package包安装进入根文件系统中，最后根据分区表制作固件（该案例中分区表只是一个演示，并无作用）。