## 1 <a name="Overview"></a>概述

PLDroidCameraStreaming 是一个适用于 Android 的 RTMP 直播推流 SDK，可高度定制化和二次开发。特色是同时支持 H.264 软编／硬编和 AAC 软编／硬编。支持 Android Camera 画面捕获，并进行 H.264 编码，以及支持 Android 麦克风音频采样并进行 AAC 编码；还实现了一套可供开发者选择的编码参数集合，以便灵活调节相应的分辨率和码率；同时，SDK 提供数据源回调接口，用户可进行 Filter 处理。借助 PLDroidCameraStreaming ，开发者可以快速构建一款类似 [Meerkat](https://meerkatapp.co/) 或 [Periscope](https://www.periscope.tv/) 的 Android 直播应用。

## 2 <a name="Audience"></a>阅读对象

本文档为技术文档，需要阅读者：

  - 具有基本的 Android 开发能力
  - 准备接入七牛云直播

## 3 <a name="SDK-min-requirement"></a>SDK 最低要求

Android 4.0.3(API 15) 及其以上