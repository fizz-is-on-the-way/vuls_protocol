# librtsp rtsp_parse_request() Buffer Overflow Vulnerability
## Description


librtsp were discovered to contain a Buffer Overflow vulnerability. This vulnerability allows an attacker to availability via local input manipulation via rtsp_parse_request function.


## librtsp Version Information

- Version: 
commit 2ec1a81ad65280568a0c7c16420d7c10fde13b04 (HEAD -> master, origin/master, origin/HEAD)
Author: cijliu <cijliu@qq.com>
Date:   Sun Mar 14 17:00:39 2021 +0800

- Source: https://github.com/cijliu/librtsp
- Vendor: librtsp
- environment: ubuntu22.04

## Vulnerability information

1. Build the Binary:
   
    ​	make -j4
    
    ​    
2. Reproduction cmd:
	run server: valgrind ./example/demo 
	send poc: aflnet-replay poc RTSP 8554

3. message from valgrind: 

![1.jpg](imgs/1.jpg)

![2.jpg](imgs/2.jpg)



## POC

  We will not publish the POC. Vendor can leave email address on Git to obtain the POC