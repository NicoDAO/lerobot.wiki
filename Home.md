Welcome to the lerobot wiki


* how to compile
in the root directory , launch sh compilesimone.sh 

* how to transfert to target
scp -r -p projRb/ nicolas@10.0.0.11:/home/nicolas

10.0.0.11 is the IP address of my target, /home/nicolas is the destination folder on my target

* how to create boot.bin
https://www.xilinx.com/support/documentation/sw_manuals/xilinx2019_2/ug1283-bootgen-user-guide.pdf

* how to copy root to sd card after bitbake 
sudo tar x -C /mnt/mmcblk0p2/ -f core-image-minimal-zybo-zynq7.tar.gz 

* how to create embedded linux for Zybo card and zynq 7000
https://blog.mbedded.ninja/programming/embedded-linux/zynq/building-linux-for-the-zynq-zc702-eval-kit-using-yocto/#&gid=1&pid=1




