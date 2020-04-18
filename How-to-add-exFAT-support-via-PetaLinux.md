- Add ``IMAGE_INSTALL_append = " fuse-exfat"`` to __petalinux/project-spec/meta-user/recipes-core/images/petalinux-image-full.bbappend__

- Enable __fuse-exfat__ via ``petalinux-config -p ${PRJ} -c rootfs`` command

- Enable __FS_FUSE__ option in Linux Kernel