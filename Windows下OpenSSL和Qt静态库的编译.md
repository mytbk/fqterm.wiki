**OpenSSL:**    
安装make,diffutils.在MSYS2 SHELL中执行

> ./Configure mingw --prefix=/c/openssl-1.0.1l    
> make    
> make test    
> make install    

其后还要生成libeay32.a和ssleay32.a等文件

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
