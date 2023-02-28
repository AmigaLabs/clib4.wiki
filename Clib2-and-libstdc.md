While using libgcc ***should*** not raise errors on link, using libstdc++ can cause undefined errors if you are using the current AmigaOS4 SDK.  
That's because libstdc++ is created using the original clib2 that doesn't have a lot of features that this version has.  
So the solution is to recompile gcc with this clib2 version.  
If you have already compiled gcc and don't want to recompile the entire project you can remove some files to force libstdc++ (and not only) recompilation.  
  
This is an example of a script you can use to force libstdc++ recompilation:  


```
cd /opt/adtools/

rm -f ./native-build/gcc-cross-done-11.3.0

find ./native-build/gcc-cross-build-11.3.0/ppc-amigaos/clib2 -name *.la -exec rm -f {} +
find ./native-build/gcc-cross-build-11.3.0/ppc-amigaos/clib2 -name *.lo -exec rm -f {} +
find ./native-build/gcc-cross-build-11.3.0/ppc-amigaos/clib2 -name *.o -exec rm -f {} +
find ./native-build/gcc-cross-build-11.3.0/ppc-amigaos/clib2 -name *.so -exec rm -f {} +
find ./native-build/gcc-cross-build-11.3.0/ppc-amigaos/clib2 -name *.a -exec rm -f {} +

make -C native-build gcc-cross CROSS_PREFIX=/opt
```


Of course you have to use the correct cross compiler path (in this case installed in /usr)  
  
After **make** you should have a working libstdc++ library