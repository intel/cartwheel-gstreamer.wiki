Welcome to the cartwheel-gstreamer wiki!

[**GStreamer**](https://gstreamer.freedesktop.org/)

Link various media-processing systems to complete complex workflows with this pipeline-based multimedia framework. This popular open source framework is a collection of libraries and tools to process multimedia content: audio, video, subtitles, and related metadata.
![image](https://github.com/intel/cartwheel-gstreamer/assets/7791504/a068ac55-eab8-4da4-a407-1f1e0afd32df)
Figure 1. Intel GPU video acceleration


[**Intel® Media SDK for GStreamer**](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gst-plugins-bad/html/)

Currently found in gst-plugins-bad for GStreamer plug-ins, this resource takes advantage of the Intel® Media SDK to run hardware acceleration for video decode and encode, and post-processing on Intel GPUs.

Intel VPL Repository on GitHub
* [Intel® oneAPI Video Processing Library (oneVPL)](https://github.com/oneapi-src/oneVPL)
* [Intel® oneVPL GPU Runtime](https://github.com/oneapi-src/oneVPL-intel-gpu)

Intel Media SDK Repository on GitHub
* [Intel Media SDK Repository on GitHub*](https://github.com/Intel-Media-SDK/MediaSDK)


[**VAAPI for GStreamer**](https://gstreamer.freedesktop.org/data/doc/gstreamer/head/gstreamer-vaapi-plugins/html/)

This GStreamer plug-in is based on a low-level VAAPI interface. It takes advantage of the industry-standard VAAPI to run hardware acceleration for video decode, encode, and post-processing on GPUs through Libva. [Git Repository](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi.git)


**Gstreamer-VA/VAAPI/MSDK reference link**
* [Gstreamer official website](https://gitlab.freedesktop.org/gstreamer)
* GStreamer Issue Tracking
       GStreamer-VAAPI issue are tracking [here](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi/issues)
       GStreamer-MSDK relative Issues are monitored and listed [here](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad/issues?scope=all&utf8=%E2%9C%93&state=opened&search=msdk)
* [GStreamer official document](https://gitlab.freedesktop.org/gstreamer/gst-docs/)
       [GStreamer-VAAPI wiki](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi)
       [GStreamer-MSDK wiki](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad/)


**Distributed License**
LGPLv2.1


how to build cartwheel gstreamer
[git clone and apply patch](https://github.com/intel/cartwheel-gstreamer/blob/main/README.cartwheel)
Gstreamer build configure: 
`#meson -Dprefix=$ROOT_INSTALL_DIR -Dlibdir=$ROOT_INSTALL_DIR/lib -Dbase=enabled -Dgood=enabled -Dugly=enabled -Dbad=enabled -Dvaapi=enabled -Dgst-plugins-bad:va=enabled -Dgst-plugins-bad:msdk=enabled build`
`#ninja -C build`
`#ninja -C build install`


**history release**
[Link](https://github.com/intel/cartwheel-gstreamer/wiki/history-release)