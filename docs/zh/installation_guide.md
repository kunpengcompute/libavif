# 鲲鹏libavif安装指南

## 安装说明

本文主要介绍鲲鹏优化版libavif的安装步骤。

## 环境要求

**表1 硬件环境要求**

| 项目  | 说明    |
| ------------ | ------------ |
| CPU | 鲲鹏920新型号处理器 |

**表2 操作系统要求**

| 项目  | 版本    |
| ------------ | ------------ |
| OS | openEuler 22.03 LTS SP4 |

**表3 软件环境要求**

| 项目  | 版本    |
| ------------ | ------------ |
| 编译器 | GCC 10.3.1 或以上版本|
| make | 4.3 或以上版本|
| cmake | 3.10 或以上版本|

## 安装步骤

1. 安装基础环境。

    ``` bash
    yum install make libpng libpng-devel zlib-devel cmake gcc gcc-c++ zip unzip which wget expect man pcre-devel autoconf automake libtool nasm bzip2-devel libtool-ltdl-devel gettext-devel texinfo git vim zip perl-IPC-Cmd gdb file -y
    ```

2. 下载本项目到`/home`目录下。

    ``` bash
    cd /home
    git clone https://gitcode.com/boostkit/libavif.git
    ```

3. 应用优化patch。

    ``` bash
    cd /home/libavif
    #解压aom和avif源码包
    mkdir aom
    tar -zxvf aom-3.2.0.tar.gz -C aom
    tar -zxvf libavif-0.9.3.tar.gz
    #应用aom优化
    cd /home/libavif/aom
    patch -p1 < 0001-aom_3.2.0-optimize-v1.0.1.patch
    #应用avif优化
    cd /home/libavif/libavif-0.9.3
    patch -p1 < 0002-avif_0.9.3-optimize-v1.0.1.patch
    ```

4. 切换到`/home/libavif`目录下，将以下代码保存到build.sh脚本中。

    ``` bash
    #!/bin/bash
    INSTALL_PATH="/home/libavif/install" 
    echo "$INSTALL_PATH/lib" > /etc/ld.so.conf.d/INSTALL.conf
    echo "$INSTALL_PATH/lib64" > /etc/ld.so.conf.d/INSTALL_lib64.conf
    export PKG_CONFIG_PATH="$INSTALL_PATH/lib/pkgconfig:$PKG_CONFIG_PATH"
    pushd aom && rm -rf aom_build && mkdir aom_build && pushd aom_build && cmake -DCMAKE_INSTALL_PREFIX:PATH=$INSTALL_PATH -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_INSTALL_FULL_LIBDIR=/lib -DBUILD_SHARED_LIBS=1 -DENABLE_TESTS=ON -DENABLE_EXAMPLES=ON -DENABLE_DOCS=OFF -DCMAKE_C_FLAGS="-Ofast -ffp-contract=off -fPIC"  .. && make -j8 && make install && popd && popd && \
    mkdir -p $INSTALL_PATH/lib64 && cp $INSTALL_PATH/lib/libaom.so $INSTALL_PATH/lib64/ && pushd libavif-0.9.3 && rm -rf build && mkdir build && pushd build && cmake -DCMAKE_INSTALL_PREFIX:PATH=$INSTALL_PATH -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_INSTALL_FULL_LIBDIR=/lib -DCMAKE_LIBRARY_ARCHITECTURE=ON -DBUILD_SHARED_LIBS=1 -DAVIF_CODEC_AOM=ON -DAVIF_CODEC_DAV1D=OFF -DAVIF_CODEC_LIBGAV1=OFF -DAVIF_CODEC_RAV1E=OFF -DAVIF_CODEC_SVT=OFF -DAVIF_BUILD_EXAMPLES=OFF -DCMAKE_VERBOSE_MAKEFILE=OFF -DAVIF_BUILD_APPS=ON  -DDAV1D_INCLUDE_DIR=$INSTALL_PATH/include  -DCMAKE_C_FLAGS=" -fopenmp" .. && make -j8 && make install && popd && popd
    ```

    执行脚本，等待脚本执行完成。

    ```bash
    sh build.sh
    ```

5. 验证是否安装成功。

    ``` bash
    export LD_LIBRARY_PATH=/home/libavif/install/lib/:/home/libavif/install/lib64/:$LD_LIBRARY_PATH
    /home/libavif/install/bin/avifenc --version
    ```

    如果回显正常显示AVIF的版本号，说明安装成功。

   ## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2025-09-30 | 第一次正式发布。 |
