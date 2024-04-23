Welcome to the cartwheel-gstreamer wiki!

[**GStreamer**](https://gstreamer.freedesktop.org/)

GStreamer is a flexible, fast and multiplatform multimedia framework. It links various media-processing systems to complete complex workflows with this pipeline-based multimedia framework. This popular open source framework is a collection of libraries and tools to process multimedia content: audio, video, subtitles, and related metadata.

<img width="1138" alt="ffmpeggstreamer media stack call diagram slide3" src="https://github.com/intel/cartwheel-gstreamer/assets/7791504/a2a41259-2923-40bb-9e8f-c60d0e4a55b8">

Figure 1. GStreamer Linux on Intel GPU video acceleration
<img width="1124" alt="ffmpeggstreamer media stack call diagram slide4" src="https://github.com/intel/cartwheel-gstreamer/assets/7791504/5d206df7-a828-43d5-ab5d-82f13efc4ef4">

Figure 2. GStreamer Windows on Intel GPU video acceleration

[**Intel® Media SDK for GStreamer**](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad)

Currently found in gst-plugins-bad for GStreamer plug-ins, this resource takes advantage of the Intel® Media SDK to run hardware acceleration for video decode and encode, and post-processing on Intel GPUs.

Intel VPL Repository on GitHub
* [Intel® oneAPI Video Processing Library (LibVPL)](https://github.com/intel/libvpl)
* [Intel® oneVPL GPU Runtime](https://github.com/oneapi-src/oneVPL-intel-gpu)

Intel Media SDK Repository on GitHub
* [Intel Media SDK Repository on GitHub*](https://github.com/Intel-Media-SDK/MediaSDK)


[**VAAPI for GStreamer**](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi)

This GStreamer plug-in is based on a low-level VAAPI interface. It takes advantage of the industry-standard VAAPI to run hardware acceleration for video decode, encode, and post-processing on GPUs through Libva. [Git Repository](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi.git)

**Gstreamer-VA/VAAPI/MSDK reference link**
1.  [Gstreamer official website](https://gstreamer.freedesktop.org)
2.  GStreamer Issue Tracking
* GStreamer-VAAPI issue are tracking [here](https://gitlab.freedesktop.org/gstreamer/gstreamer-vaapi/issues)
* GStreamer-MSDK relative Issues are monitored and listed [here](https://gitlab.freedesktop.org/gstreamer/gst-plugins-bad/issues?scope=all&utf8=%E2%9C%93&state=opened&search=msdk)

3. [GStreamer official document](https://gstreamer.freedesktop.org/documentation/?gi-language=c)
* [GStreamer-VA wiki](https://gstreamer.freedesktop.org/documentation/va/index.html?gi-language=c)
* [GStreamer-VAAPI wiki](https://gstreamer.freedesktop.org/documentation/vaapi/index.html?gi-language=c)
* [GStreamer-MSDK wiki](https://gstreamer.freedesktop.org/documentation/msdk/index.html?gi-language=c)

**Distributed License**

LGPLv2.1


**[how to build cartwheel gstreamer](https://github.com/intel/cartwheel-gstreamer/wiki/how-to-build)**


**history release**
[Link](https://github.com/intel/cartwheel-gstreamer/wiki/history-release)