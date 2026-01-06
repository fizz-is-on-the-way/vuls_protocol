# sipp SendingMessage() Buffer Overflow Vulnerability
## Description


sipp were discovered to contain a Buffer Overflow vulnerability. This vulnerability allows an attacker to availability via local input manipulation via SendingMessage function.


## sipp Version Information

- Version: v3.7.3
- Source: https://github.com/SIPp/sipp
- Vendor: sipp
- environment: ubuntu22.04

## Vulnerability information

1. Build the Binary:
   
	git submodule update –init

	mkdir build && cd build && cmake .. 

	make -j4
   
    ​    
2. Reproduction cmd:
	run server: valgrind sipp 127.0.0.1  -sf ./docs/uac.xml  -i 127.0.0.1 -p 5099 -m 100 -d 1000
	send poc: aflnet-replay poc SIP 5099

3. message from valgrind: 

![1.jpg](imgs/1.jpg)

![2.jpg](imgs/2.jpg)



## POC

  We will not publish the POC. Vendor can leave email address on Git to obtain the POC
