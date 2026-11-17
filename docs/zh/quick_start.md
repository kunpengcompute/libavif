
# 快速入门
在执行本文时，请确认已经完成libavif的安装，如果没有安装，请参考libavif的[安装指南](./installation_guide.md)完成libavif的安装。   
以PNG格式图片转AVIF格式为例，介绍命令行调用和C++调用两种方式，帮助用户快速上手。

## 方式一：命令行调用方式

1. 设置环境变量，其中`/home/libavif/install`为安装路径。

    ``` bash
    export LD_LIBRARY_PATH=/home/libavif/install/lib/:/home/libavif/install/lib64/:$LD_LIBRARY_PATH
    export PATH=/home/libavif/install/bin:$PATH
    ```

2. 运行PNG转AVIF程序。

    ``` bash
    avifenc input.png output.avif
    ```

## 方式二：C++调用方式

1. 新建`quick_start.cpp`，并写入下面的内容。

    ``` c++
    #include <avif/avif.h>
    #include <iostream>
    #include <fstream>
    #include <vector>
    #include <png.h>
    #include <stdexcept>
    #include <cstring>
    static bool decodePNGtoRGBA(const std::string& inputPath, std::vector<uint8_t>& rgbaData, int& width, int& height) {
        FILE* fp = fopen(inputPath.c_str(), "rb");
        if (!fp) {
            std::cerr << "无法打开文件: " << inputPath << std::endl;
            return false;
        }

        unsigned char sig[8];
        if (fread(sig, 1, 8, fp) != 8 || png_sig_cmp(sig, 0, 8)) {
            std::cerr << "文件不是有效的 PNG 文件: " << inputPath << std::endl;
            fclose(fp);
            return false;
        }

        png_structp png_ptr = png_create_read_struct(PNG_LIBPNG_VER_STRING, nullptr, nullptr, nullptr);
        if (!png_ptr) {
            std::cerr << "无法创建 png_read_struct" << std::endl;
            fclose(fp);
            return false;
        }

        png_infop info_ptr = png_create_info_struct(png_ptr);
        if (!info_ptr) {
            std::cerr << "无法创建 png_info_struct" << std::endl;
            png_destroy_read_struct(&png_ptr, nullptr, nullptr);
            fclose(fp);
            return false;
        }

        if (setjmp(png_jmpbuf(png_ptr))) {
            std::cerr << "libpng 内部错误" << std::endl;
            png_destroy_read_struct(&png_ptr, &info_ptr, nullptr);
            fclose(fp);
            return false;
        }

        png_init_io(png_ptr, fp);
        png_set_sig_bytes(png_ptr, 8); // 已经读取了8字节签名

        png_read_info(png_ptr, info_ptr);

        width = png_get_image_width(png_ptr, info_ptr);
        height = png_get_image_height(png_ptr, info_ptr);
        png_byte color_type = png_get_color_type(png_ptr, info_ptr);
        png_byte bit_depth = png_get_bit_depth(png_ptr, info_ptr);

        if (bit_depth == 16)
            png_set_strip_16(png_ptr);

        if (color_type == PNG_COLOR_TYPE_PALETTE)
            png_set_palette_to_rgb(png_ptr);

        if (color_type == PNG_COLOR_TYPE_GRAY && bit_depth < 8)
            png_set_expand_gray_1_2_4_to_8(png_ptr);

        if (png_get_valid(png_ptr, info_ptr, PNG_INFO_tRNS))
            png_set_tRNS_to_alpha(png_ptr);

        if (color_type == PNG_COLOR_TYPE_GRAY ||
            color_type == PNG_COLOR_TYPE_GRAY_ALPHA)
            png_set_gray_to_rgb(png_ptr);

        if (png_get_color_type(png_ptr, info_ptr) != PNG_COLOR_TYPE_RGBA) {
            png_set_add_alpha(png_ptr, 0xFF, PNG_FILLER_AFTER);
        }

        png_read_update_info(png_ptr, info_ptr);

        size_t row_bytes = png_get_rowbytes(png_ptr, info_ptr);
        if (row_bytes != static_cast<size_t>(width) * 4) {
            std::cerr << "警告：预期的行字节数 (" << width * 4 << ") 与实际 (" << row_bytes << ") 不符，可能转换未完全按预期进行。" << std::endl;
        }

        rgbaData.resize(width * height * 4);
        
        std::vector<png_bytep> row_pointers(height);
        for (int y = 0; y < height; ++y) {
            row_pointers[y] = rgbaData.data() + y * row_bytes;
        }

        png_read_image(png_ptr, row_pointers.data());
        png_read_end(png_ptr, nullptr);

        png_destroy_read_struct(&png_ptr, &info_ptr, nullptr);
        fclose(fp);

        std::cout << "PNG 文件已成功解码为RGBA格式 (" << width << "x" << height << ")" << std::endl;
        return true;
    }

    // 将 RGBA 数据编码为AVIF文件
    bool encodeRGBAtoAVIF(const std::string& outputPath, const uint8_t* rgbaData, int width, int height) {
        avifEncoder* encoder = avifEncoderCreate();
        if (!encoder) {
            std::cerr << "无法创建AVIF编码器" << std::endl;
            return false;
        }

        encoder->maxThreads = 8;
        encoder->minQuantizer = 19;
        encoder->maxQuantizer = 21;
        encoder->minQuantizerAlpha = 0;
        encoder->maxQuantizerAlpha = 0;
        encoder->tileRowsLog2=3;
        encoder->tileColsLog2=3;
        encoder->speed = 8;
        encoder->codecChoice = AVIF_CODEC_CHOICE_AOM;

        avifImage* image = avifImageCreate(width, height, 8, AVIF_PIXEL_FORMAT_YUV420);
        if (!image) {
            std::cerr << "无法创建AVIF图像" << std::endl;
            avifEncoderDestroy(encoder);
            return false;
        }
        image->yuvFormat = AVIF_PIXEL_FORMAT_YUV420;
        image->depth = 8;

        avifRGBImage rgbImage;
        avifRGBImageSetDefaults(&rgbImage, image);
        rgbImage.format = AVIF_RGB_FORMAT_RGBA;
        rgbImage.depth = 8;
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

    int main() {
        std::vector<uint8_t> rgbaData;
        int width = 0, height = 0;
        
        // 输入和输出文件路径
        std::string inputPath = "input.png"; 
        std::string outputPathavif = "output.avif";

        // 调用 PNG 解码函数
        bool decode = decodePNGtoRGBA(inputPath, rgbaData, width, height);
        
        if (!decode) {
            std::cerr << "PNG 解码失败，程序退出。" << std::endl;
            return 1;
        }

        // 转换成AVIF格式
        bool encodeAvif = encodeRGBAtoAVIF(outputPathavif, rgbaData.data(), width, height); 
        
        if (!encodeAvif) {
            std::cerr << "AVIF 编码失败，程序退出。" << std::endl;
            return 1;
        }

        return 0;
    }
    ```

2. 运行程序。

    ``` bash
    g++ -o simple_convert quick_start.cpp   -Ihome/libavif/install/include   -L/home/libavif/install/lib   -lavif -lpng -lz -lm
    ./quick_start 
    ```

    AVIF文件已成功生成，表示程序运行成功。

   
   ## 修订记录

| 文档版本 | 发布日期 | 修改说明 |
| --- | --- | --- |
| 01 | 2025-09-30 | 第一次正式发布。 |
