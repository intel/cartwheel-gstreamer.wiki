how to build cartwheel gstreamer

1, [git clone and apply patch](https://github.com/intel/cartwheel-gstreamer/blob/main/README.cartwheel)

2, Gstreamer build configure: 
* `#meson -Dprefix=$ROOT_INSTALL_DIR -Dlibdir=$ROOT_INSTALL_DIR/lib -Dbase=enabled -Dgood=enabled -Dugly=enabled -Dbad=enabled -Dvaapi=enabled -Dgst-plugins-bad:va=enabled -Dgst-plugins-bad:msdk=enabled -Dgst-plugins-bad:mfx_api=oneVPL build`
* `#ninja -C build`
* `#ninja -C build install`
