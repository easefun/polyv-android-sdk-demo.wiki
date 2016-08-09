#SDK更新说明

## 2016-7-26 polyv-android-sdk v1.0.27
### 新增功能
* 增加对x86_64的支持。
* 增加Android6 的动态权限功能。功能在NewTestActivity类中。
* 增加倍速播放功能。暂时只支持Android6.0，api23，接口在IjkVideoView.setSpeed，传1表示正常速度，在视频播放后设置才有效。
* 增加home键离开播放，然后回到播放，继续从上次的播放点继续播放的功能。

### 新增接口
* IJKVideoView 增加 destroy 方法。销毁IjkVideoView请调用这个方法，释放资源。
* PolyvQOSAnalytics中增加setQOSAnalyticsParam静态方法。当播放错误或者异常，下载错误或者异常，会自动携带setQOSAnalyticsParam的参数，提交到服务器，能更好的定位错误。请设置学员id，ip或者能更好定位错误参数，多个变量请组合成字符串然后设置。
* IjkVideoView增加setViewerId方法。设置学员id，发送播放统计会自动携带此参数。

### 修改接口
* PolyvSDKClient.setConfig 增加两个参数：解密密钥，解密向量（与服务器端加密匹配）
* PolyvMThreadUploadManager 修改为 PolyvUploaderManager
* PolyvMTUpoloadVideo 修改为 PolyvUploader
* PolyvUDBService.addDownloadFile() 修改为 PolyvUDBService.addUploadFile()

### 删除接口
* PolyvUploader.UploadListener 中删除start()和pause()两个方法

### 功能完善&bug修复
* 升级播放器。
* 优化了jni中一个可能会导致播放崩溃的问题。
* 优化网络播放请求逻辑。打开视频更快。
* 下载逻辑修改为，当某个TS文件下载失败，当前下载停止。放弃以前的当某个TS下载，会跳过这个TS继续下载的逻辑。
* 优化了错误捕捉和错误发送。

### 删除jar包
* httpclient-4.5.jar
* httpcore-4.4.1.jar

### 增加jar包
* httpclient19.jar
* httpcore19.jar
* blockupload1.0.jar

### 更新jar包
* jikmediaplayer.jar

### 更新so包
* 所有so文件

## 2016-6-24 polyv-android-sdk v1.0.26
### 新增功能
* 增加logo功能
* 增加预览图功能
* 增加问答功能
* 增加片头功能
  	只支持视频片头，支持的视频类型：*.flv;*.mp4
* 增加广告功能
  	片头和片尾广告支持视频类型和图片类型，支持的视频类型：*.flv;*.mp4	支持的图片类型：*.jpg;*.png;*.gif
  	暂停广告只支持图片类型，并且只能显示一张图片，支持的图片类型：*.jpg;*.png;*.gif
* 增加字幕功能
* 增加手势功能
* 增加获取观看时长和停留时长的功能
* 增加设置音量获取音量的功能
* 增加关闭开启声音的功能
* 增加设置亮度获取亮度的功能

### 功能完善&bug修复
* 修改使用SDK加密串，替换以前的4个用户参数，提高安全性。
* 优化了视频播放逻辑，增加了视频播放稳定性，解决几个libpolyvModule.so JNI 中导致崩溃的问题 (SDK内部)
* 优化切换视频逻辑 (SDK内部)
* 完善下载功能和界面功能
  	多线程断点续传
  	增加屏蔽扫描文件.nomedia创建
  	增加下载问答，语音问答不下载，问答中的图片不下载
  	增加下载字幕和缩略图，失败不影响视频下载
* 完善上传功能和界面功能
  	单线程断点续传
  	可同时上传多个文件
  	提供暂停开始功能
  	提供错误回调监听
  	支持上传多种类型视频文件，支持视频类型：*.avi;*.f4v;*.mpg;*.mp4;*.flv;*.wmv;*.mov;*.3gp;*.rmvb;*.mkv;*.asf;*.264;*.ts;*.mts;*.dat;*.vob;*.mp3;*.wav;*.m4v;*.webm
* videojson缓存到数据库1小时 (SDK内部)
* 视频播放之前验证是否设置SDK加密串 (SDK内部)
* 视频播放和下载验证是否是当前用户视频 (SDK内部)
* 完善保存目录的逻辑
* 所有提交到服务器的日志添加版本号，能更好的定位问题 (SDK内部)
* 修复HTTPD无法启动的问题 (SDK内部)
* HTTPD增加启动失败发送Broadcast
* 修复下载目录变更后找不到文件的问题 (SDK内部)
* 完善混淆文件逻辑
* 集成bugly

_[jar更新详细](https://github.com/easefun/package)_

# 欢迎
###欢迎来到Polyv-android-sdk-demo 的Wiki
###文档内容中的代码都可以从项目中找到
###如果本内容与代码不符，以代码为准
###如果发现内容不符，请好心的提醒我们，我们将马上修改，thanks