facetimehd-objs := fthd_ddr.o fthd_hw.o fthd_drv.o fthd_ringbuf.o fthd_isp.o fthd_v4l2.o fthd_buffer.o fthd_debugfs.o
obj-m := facetimehd.o

ifneq ($(KERNELRELEASE),)
# Kernel 7.0 removed vb2_ops.wait_prepare/wait_finish and RHEL/AlmaLinux
# 10.3 backported that removal into 6.12. Detect it from the header rather
# than relying on LINUX_VERSION_CODE alone.
ifneq ($(wildcard $(srctree)/include/media/videobuf2-core.h),)
ifeq ($(shell grep -Fq '(*wait_prepare)' $(srctree)/include/media/videobuf2-core.h || echo no),no)
ccflags-y += -DFTHD_NO_VB2_WAIT_OPS
endif
endif
endif

KVERSION := $(KERNELRELEASE)
ifeq ($(origin KERNELRELEASE), undefined)
KVERSION := $(shell uname -r)
endif
KDIR := /lib/modules/$(KVERSION)/build
PWD := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean

install:
	$(MAKE) -C $(KDIR) M=$(PWD) modules_install
