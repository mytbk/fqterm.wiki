**OpenSSL:**    
安装make,diffutils.在MSYS2 SHELL中执行

> ./Configure no-shared --prefix=/c/openssl --openssldir=/c/openssl mingw    
> make    
> make test    
> make install_sw    

其后还要生成libeay32.a和ssleay32.a等文件。

CMake中自带openssl的dll,会被cmake(1)识别，但最终链接时会链接正确的静态库。

**Qt:**    
-release 
-opensource 
-static 
-ltcg 
-fast 
-no-dsp 
-no-vcproj 
-no-webkit 
-no-openssl 
-no-phonon 
-no-phonon-backend 
-no-declarative 
-saveconfig 
Qt_static 
