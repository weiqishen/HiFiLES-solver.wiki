To add new source files

1) Open CMakeLists.txt
2) Find ```set(SRCLIST ...```
3) Add new source files between the first and the last source file in the list
4) Run ```cmake .``` and ```make```