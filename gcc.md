#### To find out gcc include path
`$ gcc -x c -v -E /dev/null` 

`$ gcc -x c++ -v -E /dev/null` 

`$ echo | cpp -Wp, -v`


#### To find out preprocessor defines
`$ gcc -dM -E - < /dev/null`
    
#### Generate intermixed source and assemby
`$ g++ -g -c -Wa,-alh foo.cpp`