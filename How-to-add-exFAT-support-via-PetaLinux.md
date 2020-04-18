- Add ``DISTRO_FEATURES_append = " fuse-exfat"`` to __petalinux/project-spec/meta-user/conf/petalinuxbsp.conf__

- Enable __fuse-exfat__ via ``petalinux-config -p ${PRJ} -c rootfs`` command

- Enable __FS_FUSE__ option in Linux Kernel