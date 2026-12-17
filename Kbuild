KBUILD_EXTRA_SYMBOLS += $(wildcard $(obj)/../platform-drivers/drivers/foundation/*Module.symvers) $(wildcard $(obj)/../platform-drivers/drivers/mm_prereqs/*Module.symvers) $(wildcard $(obj)/../platform-drivers/*Module.symvers) $(wildcard $(obj)/../synx-kernel/*Module.symvers) $(wildcard $(obj)/../platform-drivers/drivers/subsys_fastrpc/*Module.symvers)
ccflags-y += -I$(abspath $(src)/../platform-drivers/drivers/mm_prereqs/pub_inc) -I$(abspath $(src)/../platform-drivers/drivers/mm_prereqs/pub_inc/uapi)
# SPDX-License-Identifier: GPL-2.0-only
ccflags-y += -I$(src)/../platform-drivers/include/shared_compat/include \
	-I$(src)/include/uapi/eva \
	-I$(src)/../synx-kernel \
	-DCONFIG_MSM_MMRM=1 -DCONFIG_EVA_KALAMA=1 \
	-DCONFIG_MSM_ADSPRPC_MODULE=1

CFLAGS_msm_cvp_dsp.o += -DCONFIG_QCOM_SECURE_BUFFER_MODULE=1

obj-m += msm-eva.o
msm-eva-y := cvp.o \
	msm_cvp_ioctl.o \
	msm_cvp_platform.o \
	msm_cvp_common.o \
	msm_cvp_core.o \
	msm_cvp.o \
	cvp_smem.o \
	msm_cvp_debug.o \
	msm_cvp_res_parse.o \
	cvp_dump.o \
	cvp_hfi.o \
	hfi_response_handler.o \
	hfi_packetization.o \
	cvp_core_hfi.o \
	msm_cvp_clocks.o \
	msm_cvp_dsp.o \
	msm_cvp_buf.o \
	msm_cvp_synx.o \
	cvp_fw_load.o \
	vm/cvp_vm_main.o \
	vm/cvp_vm_msgq.o \
	vm/cvp_vm_resource.o
