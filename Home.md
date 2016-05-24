## 1 <a name="Overview"></a>概述

PLDroidCameraStreaming 是一个适用于 Android 的 RTMP 直播推流 SDK，可高度定制化和二次开发。特色是同时支持 H.264 软编／硬编和 AAC 软编／硬编。支持 Android Camera 画面捕获，并进行 H.264 编码，以及支持 Android 麦克风音频采样并进行 AAC 编码；还实现了一套可供开发者选择的编码参数集合，以便灵活调节相应的分辨率和码率；同时，SDK 提供数据源回调接口，用户可进行 Filter 处理。借助 PLDroidCameraStreaming ，开发者可以快速构建一款类似 [Meerkat](https://meerkatapp.co/) 或 [Periscope](https://www.periscope.tv/) 的 Android 直播应用。

## 2 <a name="Audience"></a>阅读对象

本文档为技术文档，需要阅读者：

  - 具有基本的 Android 开发能力
  - 准备接入七牛云直播

## 3 <a name="SDK-requirement"></a>SDK 要求

### 3.1 <a name="SDK-min-requirement"></a>最低版本要求

Android 4.0.3(API 15) 及其以上

## 4 <a name="Special-Note"></a>升级版本的特别说明
### 4.1 <a name="v1.6.0"></a> v1.6.0
从 [v1.6.0](https://github.com/pili-engineering/PLDroidCameraStreaming/releases/tag/v1.6.0) 开始，在使用 SDK 之前，需要保证 `StreamingEnv` 被正确初始化 ，否则在构造核心类 `CameraStreamingManager` 的阶段会抛出异常。具体可参看 [Demo](https://github.com/pili-engineering/PLDroidCameraStreaming/blob/master/PLDroidCameraStreamingDemo/app/src/main/java/com/pili/pldroid/streaming/camera/demo/StreamingApplication.java)。
```
StreamingEnv.init(getApplicationContext());
```

### 4.1 <a name="v1.6.1"></a> v1.6.1
从 [v1.6.1](https://github.com/pili-engineering/PLDroidCameraStreaming/releases/tag/v1.6.1) 开始，为了便于用户更好地定制化，将 TransformMatrix 信息加入到 `SurfaceTextureCallback#onDrawFrame`。因此更新到 v1.6.1 版本之后，若实现了 `SurfaceTextureCallback` 接口，需要将
```
int onDrawFrame(int texId, int texWidth, int texHeight);
```
更改为：
```
int onDrawFrame(int texId, int texWidth, int texHeight, float[] transformMatrix);
```