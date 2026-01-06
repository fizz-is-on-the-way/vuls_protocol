# live555 increaseBufferTo() Buffer Overflow Vulnerability
## Description


Live555 were discovered to contain a Buffer Overflow vulnerability. This vulnerability allows an attacker to availability via local input manipulation via increaseBufferTo function.


## Live555 Version Information

- Version: 
commit f4a4e8fb053bbe53143b6405c047f4d3e3967463 (HEAD -> master, origin/master, origin/HEAD)
Author: Roman Gaufman <roman@tetherit.io>
Date:   Wed Aug 13 12:26:14 2025 +1000

- Source: https://github.com/rgaufman/live555
- Vendor: live555
- environment: ubuntu22.04

## Vulnerability information

1. Build the Binary:
   
    ​	./genMakefiles linux 
    
    ​	make -j4
    
    ​    
2. Reproduction cmd:
	run server: valgrind ./testProgs/testOnDemandRTSPServer 
	send poc: aflnet-replay poc RTSP 8554

3. message from valgrind: 

![1.jpg](imgs/1.jpg)

![2.jpg](imgs/2.jpg)



## POC

  We will not publish the POC. Vendor can leave email address on Git to obtain the POC
