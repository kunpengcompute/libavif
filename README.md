# 项目介绍<a name="ZH-CN_TOPIC_0000002442318928"></a>

鲲鹏图像库libavif代码仓使用了向量优化，算法优化，流程优化等方法针对开源图像库libavif图片编码性能进行了优化。

libavif是基于AV1编解码器的图像库，用于处理AVIF图像格式。AVIF以更先进的压缩算法闻名，在保留高质量细节的同时提供极低的文件体积，特别适合需要高质量但受限于带宽或存储的场景，如移动设备或在线视频平台的封面图。

# 版本说明<a name="ZH-CN_TOPIC_0000002442159056"></a>

<a name="table740710612324"></a>
<table><thead align="left"><tr id="row144075603214"><th class="cellrowborder" valign="top" width="33.33333333333333%" id="mcps1.1.4.1.1"><p id="p114078693216"><a name="p114078693216"></a><a name="p114078693216"></a>操作系统</p>
</th>
<th class="cellrowborder" valign="top" width="33.33333333333333%" id="mcps1.1.4.1.2"><p id="p84081465329"><a name="p84081465329"></a><a name="p84081465329"></a>开源软件</p>
</th>
<th class="cellrowborder" valign="top" width="33.33333333333333%" id="mcps1.1.4.1.3"><p id="p19408196163219"><a name="p19408196163219"></a><a name="p19408196163219"></a>特性</p>
</th>
</tr>
</thead>
<tbody><tr id="row64089653211"><td class="cellrowborder" valign="top" width="33.33333333333333%" headers="mcps1.1.4.1.1 "><p id="p24084615327"><a name="p24084615327"></a><a name="p24084615327"></a><span>openEuler 22.03 LTS SP4</span></p>
</td>
<td class="cellrowborder" valign="top" width="33.33333333333333%" headers="mcps1.1.4.1.2 "><p id="p1040846123216"><a name="p1040846123216"></a><a name="p1040846123216"></a>libavif-0.9.3</p>
</td>
<td class="cellrowborder" valign="top" width="33.33333333333333%" headers="mcps1.1.4.1.3 "><p id="p18561121519347"><a name="p18561121519347"></a><a name="p18561121519347"></a>图片编码性能优化</p>
</td>
</tr>
</tbody>
</table>

# 环境部署<a name="ZH-CN_TOPIC_0000002475599025"></a>

鲲鹏图像库基于开源社区libavif进行性能优化，合入优化的patch编译安装后即可使用。

1.  安装基础环境。

    ```
    yum install make zlib-devel cmake gcc gcc-c++ zip unzip which wget expect man pcre-devel autoconf automake libtool nasm bzip2-devel libtool-ltdl-devel gettext-devel texinfo git vim zip perl-IPC-Cmd gdb file -y
    ```

2.  获取[aom-3.2.0](https://aomedia.googlesource.com/aom)源码并进入目录目录，复制huawei\_aom-v3.2.0\_opt.patch到当前目录，并合入patch。

    ```
    cd /home/software/aom/
    git apply huawei_aom-v3.2.0_opt.patch
    ```

3.  获取[libavif-0.9.3](https://github.com/AOMediaCodec/libavif/archive/refs/tags/v0.9.3.tar.gz)源码并进入目录，复制huawei\_libavif-0.9.3\_opt.patch到当前目录，并合入patch。

    ```
    git config --global --add safe.directory /home/software/libavif-0.9.3
    git init && git add . && git commit -m "init"
    git apply huawei_libavif-0.9.3_opt.patch
    ```

4.  切换到“/home/software“目录下，将以下代码保存到build.sh脚本中。

    ```
    #!/bin/bash
    
    JDIMG_PATH="/opt/jdimg" 
    echo "$JDIMG_PATH/lib" > /etc/ld.so.conf.d/jdimg.conf
    echo "$JDIMG_PATH/lib64" > /etc/ld.so.conf.d/jdimg_lib64.conf
    export PKG_CONFIG_PATH="$JDIMG_PATH/lib/pkgconfig:$PKG_CONFIG_PATH"
    pushd libjpeg-turbo-1.5.2 && chmod +x ./configure && rm -rf build && mkdir build && pushd build && \
    ../configure --prefix=$JDIMG_PATH CFLAGS="-O3 -ffp-contract=off" CPPFLAGS="-Wall -ffp-contract=off" && \
    make -j8 && make install && popd && popd && \
    pushd giflib-5.1.4/ && chmod +x ./configure && rm -rf build && mkdir build && pushd build && \
    ../configure --prefix=$JDIMG_PATH CPPFLAGS="-Wall -ffp-contract=off" && \
    make -j8 && make install && popd && popd && \
    pushd zlib-1.2.11 && chmod +x ./configure && rm -rf build && mkdir build && pushd build && \
    ../configure --prefix=$JDIMG_PATH && make -j8 && make install && popd && popd && \
    pushd libpng-1.6.38 && chmod +x ./configure && rm -rf build && mkdir build && pushd build && \
    ../configure --prefix=$JDIMG_PATH LDFLAGS="-L$JDIMG_PATH/lib/ -lz" CFLAGS="-g -O2 -ffp-contract=off -I$JDIMG_PATH/include" CPPFLAGS="-ffp-contract=off" && \
    make -j8 && make install && popd && popd && \
    pushd aom && rm -rf aom_build && mkdir aom_build && pushd aom_build && cmake -DCMAKE_INSTALL_PREFIX:PATH=$JDIMG_PATH -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_INSTALL_FULL_LIBDIR=/lib -DBUILD_SHARED_LIBS=1 -DENABLE_TESTS=ON -DENABLE_EXAMPLES=ON -DENABLE_DOCS=OFF -DCMAKE_C_FLAGS="-Ofast -ffp-contract=off -fPIC"  .. && make -j8 && make install && popd && popd && \
    pushd SVT-AV1-v0.8.7/Build/linux && chmod +x ./build.sh && ./build.sh release shared install prefix=$JDIMG_PATH cc=gcc cxx=g++ && popd  && \
    pushd libyuv && rm -rf build && mkdir build && pushd build && cmake -DCMAKE_INSTALL_PREFIX:PATH=$JDIMG_PATH -DCMAKE_CXX_STANDARD=11 -DBUILD_SHARED_LIBS=1 .. && make -j8 && make install && popd && popd  && \
    mkdir -p $JDIMG_PATH/lib64 && cp $JDIMG_PATH/lib/libaom.so $JDIMG_PATH/lib64/ && pushd libavif-0.9.3 && rm -rf build && mkdir build && pushd build && cmake -DCMAKE_INSTALL_PREFIX:PATH=$JDIMG_PATH -DCMAKE_INSTALL_LIBDIR=lib -DCMAKE_INSTALL_FULL_LIBDIR=/lib -DCMAKE_LIBRARY_ARCHITECTURE=ON -DBUILD_SHARED_LIBS=1 -DAVIF_CODEC_AOM=ON -DAVIF_CODEC_DAV1D=OFF -DAVIF_CODEC_LIBGAV1=OFF -DAVIF_CODEC_RAV1E=OFF -DAVIF_CODEC_SVT=ON -DAVIF_BUILD_EXAMPLES=OFF -DCMAKE_VERBOSE_MAKEFILE=OFF -DAVIF_BUILD_APPS=ON  -DDAV1D_INCLUDE_DIR=$JDIMG_PATH/include  -DCMAKE_C_FLAGS=" -fopenmp" .. && make -j8 && make install && popd && popd
    ```

5.  执行脚本，等待脚本执行完成。

    ```
    sh build.sh
    ```

6.  验证是否安装成功。

    ```
    export LD_LIBRARY_PATH=/opt/jdimg/lib/:/opt/jdimg/lib64/:$LD_LIBRARY_PATH
    /opt/jdimg/bin/avifenc --version
    ```

    如果回显正常显示AVIF的版本号，说明安装成功。

# 快速上手<a name="ZH-CN_TOPIC_0000002475678837"></a>

以下是将JPG格式图片解码再转换成AVIF格式的使用示例。

1.  创建main.cpp文件，写入以下示例代码。

    ```
    #include <avif/avif.h>
    #include <iostream>
    #include <fstream>
    #include <vector>
    #include <turbojpeg.h>
    #include <png.h>
    #include <gif_lib.h>
    #include <vector>
    #include <map>
    #include <algorithm>
    #include <memory>
    #include <stdexcept>
    #include <wand/magick_wand.h>
    
    // JPG文件解码
    static bool decodeJPGtoRGBA(const std::string& inputPath, std::vector<uint8_t>& rgbaData, int& width, int& height) {
        // 打开JPEG文件
        std::ifstream inputFile(inputPath, std::ios::binary | std::ios::ate);
        if (!inputFile) {
            std::cerr << "无法打开文件: " << inputPath << std::endl;
            return false;
        }
        // 获取文件大小并读取数据
        std::streamsize fileSize = inputFile.tellg();
        inputFile.seekg(0, std::ios::beg);
        std::vector<unsigned char> jpegData(fileSize);
        if (!inputFile.read(reinterpret_cast<char*>(jpegData.data()), fileSize)) {
            std::cerr << "读取文件失败: " << inputPath << std::endl;
            return false;
        }
        // 创建TurboJPEG解码器实例
        tjhandle handle = tjInitDecompress();
        if (!handle) {
            std::cerr << "无法初始化TurboJPEG解码器" << std::endl;
            return false;
        }
        // 获取JPEG图片的宽高和像素格式
        int jpegSubsamp;
        if (tjDecompressHeader2(handle, jpegData.data(), jpegData.size(), &width, &height, &jpegSubsamp) != 0) {
            std::cerr << "无法解析JPEG头: " << tjGetErrorStr() << std::endl;
            tjDestroy(handle);
            return false;
        }
        // 分配RGBA数据存储空间
        rgbaData.resize(width * height * 4); // 每个像素4字节 (RGBA)
        // 解码JPEG数据为RGBA格式
        if (tjDecompress2(handle, jpegData.data(), jpegData.size(), rgbaData.data(), width, 0, height, TJPF_RGBA, TJFLAG_FASTDCT) != 0) {
            std::cerr << "JPEG解码失败: " << tjGetErrorStr() << std::endl;
            tjDestroy(handle);
            return false;
        }
        tjDestroy(handle);
        std::cout << "JPEG 文件已成功解码为RGBA格式" << std::endl;
        return true;
    }
    // 将 RGBA 数据编码为AVIF文件
    bool encodeRGBAtoAVIF(const std::string& outputPath, const uint8_t* rgbaData, int width, int height) {
        // 创建AVIF编码器
        avifEncoder* encoder = avifEncoderCreate();
        if (!encoder) {
            std::cerr << "无法创建AVIF编码器" << std::endl;
            return false;
        }
        // 设置编码器参数
        encoder->maxThreads = 8; // 设置最大线程数
        encoder->minQuantizer = 19; // 最小量化器
        encoder->maxQuantizer = 21; // 最大量化器
        encoder->minQuantizerAlpha = 0;
        encoder->maxQuantizerAlpha = 0;
        encoder->tileRowsLog2=3;
        encoder->tileColsLog2=3;
        encoder->speed = 8; // 编码速度
       encoder->codecChoice = AVIF_CODEC_CHOICE_AOM;
        avifImage* image = avifImageCreate(width, height, 8, AVIF_PIXEL_FORMAT_YUV420);
        if (!image) {
            std::cerr << "无法创建AVIF图像" << std::endl;
            avifEncoderDestroy(encoder);
            return false;
        }
        image->yuvFormat = AVIF_PIXEL_FORMAT_YUV420;
        image->depth = 8;
        image->width = width;
        image->height = height;
        avifRGBImage rgbImage;
        avifRGBImageSetDefaults(&rgbImage, image);
        rgbImage.format = AVIF_RGB_FORMAT_RGBA;
        rgbImage.depth = 8;
        rgbImage.width = width;
        rgbImage.height = height;
        rgbImage.rowBytes = width * 4;
        rgbImage.pixels = const_cast<uint8_t*>(rgbaData);
        if (avifImageRGBToYUV(image, &rgbImage) != AVIF_RESULT_OK) {
            std::cerr << "无法将RGBA数据转换为YUV" << std::endl;
            avifImageDestroy(image);
            avifEncoderDestroy(encoder);
            return false;
        }
        avifRWData output = AVIF_DATA_EMPTY;
        if (avifEncoderWrite(encoder, image, &output) != AVIF_RESULT_OK) {
            std::cerr << "编码失败" << std::endl;
            avifImageDestroy(image);
            avifEncoderDestroy(encoder);
            return false;
        }
        std::ofstream outFile(outputPath, std::ios::binary);
        if (!outFile.write(reinterpret_cast<char*>(output.data), output.size)) {
            std::cerr << "无法写入文件" << std::endl;
            avifRWDataFree(&output);
            avifImageDestroy(image);
            avifEncoderDestroy(encoder);
            return false;
        }
        avifRWDataFree(&output);
        avifImageDestroy(image);
        avifEncoderDestroy(encoder);
        std::cout << "AVIF文件已成功生成: " << outputPath << std::endl;
        return true;
    }
    
    int main()
    {
        std::vector<uint8_t> rgbaData;
        int width, height;
        std::string outputPathavif = "./1.avif";
        std::string inputPath = "/home/imgtest/1.jpg";
        bool decode = decodeJPGtoRGBA(inputPath, rgbaData, width, height);
        bool encodeAvif = encodeRGBAtoAVIF(outputPathavif, rgbaData.data(), width, height); // 转换成AVIF格式
        return 0;
    }
    ```

2.  编译执行。

    ```
    g++ -std=c++17 -I/opt/jdimg/include -I/opt/jdimg/include/GraphicsMagick -L/opt/jdimg/lib -L/opt/jdimg/lib64 -lavif -lturbojpeg -lpng -lgif -lGraphicsMagick -lGraphicsMagick++ -lGraphicsMagickWand -Wl,-rpath,/opt/jdimg/lib64  main.cpp -o main && ./main
    ```

# 贡献指南<a name="ZH-CN_TOPIC_0000002475678845"></a>

如果使用过程中有任何问题，或者需要反馈特性需求和bug报告，可以提交issue联系我们，具体贡献方法可参考[这里](https://gitcode.com/boostkit/community/blob/master/docs/contributor/contributing.md)。

# 免责声明<a name="ZH-CN_TOPIC_0000002442159060"></a>

此代码仓基于libavif开源代码提供patch，仅作libavif图片编码性能提升，编码风格遵照原生开源软件，继承原生开源软件安全设计，不破坏原生开源软件设计及编码风格和方式，软件的任何漏洞与安全问题，均由相应的上游社区根据其漏洞和安全响应机制解决。请密切关注上游社区发布的通知和版本更新。鲲鹏计算社区对软件的漏洞及安全问题不承担任何责任。

# 许可证书<a name="ZH-CN_TOPIC_0000002475678841"></a>

本项目采用Apache License 2.0许可证。详见[LICENSE](https://gitcode.com/boostkit/libavif/blob/master/LICENSE)文件。

