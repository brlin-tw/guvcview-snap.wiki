## Maintainence Links ##
* [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant/permalink/2094158587306119/)
* [PTT #Linux](https://www.ptt.cc/bbs/Linux/M.1529405273.A.C60.html)
* [Ubuntu Forums](https://ubuntuforums.org/showthread.php?t=2394624)
* [Snapcraft Forums](https://forum.snapcraft.io/t/guvcview-a-simple-v4l2-full-featured-video-grabber/6005)
* [Ubuntu 正體中文站](https://www.ubuntu-tw.org/modules/newbb/viewtopic.php?topic_id=107694)

## English ##
After weeks of development and testing, I am thrilled to announce that the packaging work of the GTK+ UVC Viewer(a.k.a. Guvcview) has finally done.

https://snapcraft.io/guvcview

Guveview is a USB Video Class(UVC) compatible camera viewer developed by Paulo Assis, aside from fundamental webcam application features like capturing a photo or video Guvcview also supports UVC Dynamic controls of Logitech products.

Unfortunately, the Guvcview distribution provided by the Ubuntu archive is often buggy and crashes a lot, which is the main motivation of the packaging (to allow users to install upstream released recent software).  Currently, we provide the current latest released version(2.0.5) and development revision(2.0.5-8-g9248669) via stable and beta channels and provide Intel x86/AMD64/armhf and ARM64 architecture builds for general desktop and embedded system users.

Although there is no progress as of now, we are working with the upstream to transfer the packaging work to them, this allows the greatest extent of possibility that the users of the feature-freezed GNU+Linux distribution can access the latest release of the upstream software.

### How to Install ###
```
# Install the snap package #
sudo snap install guvcview

# Connect the snap to optional security confinement interfaces #
## Required to enable the H264 Controls tab for cameras supporting H.264 hardware encoding ##
sudo snap connect guvcview:hardware-observe

## If you want to save captured media to `/media` or `/mnt` ##
sudo snap connect guvcview:removable-media
```

### Related Links ###
* Packaging recipe source code  
  https://github.com/Lin-Buo-Ren/guvcview-snap
* Upstream project  
  https://sourceforge.net/projects/guvcview

### Support ###
Please refer our project's issue tracker  
https://github.com/Lin-Buo-Ren/guvcview-snap/issues

or create a new topic under `snap` category in the Snapcraft Forums  
https://forum.snapcraft.io

### Join Snapcrafters ###
https://forum.snapcraft.io/t/join-snapcrafters/1325

## Taiwanese Chinese ##
#成果發表 經過數週的開發與測試，我很高興地宣佈GTK+ UVC Viewer（即 Guvcview）的非官方Snap軟體包的打包工作已經告一段落。

https://snapcraft.io/guvcview

Guvcview為一套由Paulo Assis所開發的USB影像類別(USB Video Class(UVC))相容攝影機的觀看軟體，除支援各種相容Webcam的拍照、錄影等基本功能外還是少數支援Logitech產品UVC動態控制項(UVC Dynamic controls)的應用軟體。

不過Ubuntu軟體庫提供的Guvcview常常會有一些會造成程式崩潰的軟體缺陷（汗），這是這次打包的主要動機之一（更容易安裝上游釋出的較新版本軟體）。目前我們在 stable 與 beta 頻道上提供了目前上游最新釋出版本(2.0.5)與最新開發中版本(2.0.5-8-g9248669)兩種選擇，並且提供了 Intel x86/AMD64/armhf 與 ARM64 處理器架構的建構版本，供一般桌面使用者與嵌入式系統產品使用者使用。

雖然目前尚無進展，但是我們正在嘗試將打包成果轉移給上游，這樣就可以最大程度確保功能凍結GNU+Linux系統散佈版的使用者隨時都能夠存取最新版本的上游軟體。

### 如何安裝 ###
```
# 安裝 Snap 軟體包 #
sudo snap install guvcview

# 將 Snap 軟體連接到選用的資訊安全限縮界面 #
## Required to enable the H264 Controls tab for cameras supporting H.264 hardware encoding ##
sudo snap connect guvcview:hardware-observe

## If you want to save captured media to `/media` or `/mnt` ##
sudo snap connect guvcview:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  https://github.com/Lin-Buo-Ren/guvcview-snap
* 上游專案  
  https://sourceforge.net/projects/guvcview

### 支援 ###
請參閱本專案的議題追蹤系統  
https://github.com/Lin-Buo-Ren/guvcview-snap/issues

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
https://forum.snapcraft.io

### 成為 Snapcrafters 的一份子 ###
https://forum.snapcraft.io/t/join-snapcrafters/1325
