# SPDX-License-Identifier: GPL-2.0

# The shipped ologk.h, olog.pb.h and perflog.h already live in this directory.
# Do not copy generated headers into the read-only kernel source during builds.
ifeq ($(CONFIG_KPERFMON),y)
obj-$(CONFIG_KPERFMON_BUILD) += kperfmon.o
endif
