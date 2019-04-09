## Maintenance
* [x] [The Snapcraft Forum](https://forum.snapcraft.io/t/call-for-testing-guvcview-based-on-core18/10851)
* [x] [Reddit r/ubuntu subreddit](https://www.reddit.com/r/Ubuntu/comments/bbaqyq/call_for_testing_the_unofficial_gtk_uvc_viewer/)

## Call for testing: The unofficial GTK+ UVC Viewer snap
I would like to announce a call of testing for the core18 base guvcview snap.  GTK+ UVC Viewer is a simple v4l2 full-featured video grabber.

![view-image-control|690x334](upload://gaSyyKeWZvA9TyxWkGBkRrpVRVU.png)

## How to install
    # Install the snap package
    sudo snap install --channel=edge guvcview

    # For capturing photo and video to `/mnt` or `/media`
    sudo snap connect guvcview:removable-media

    # Enable the "H264 Controls" tab, for the webcams that support H.264 hardware encoding
    sudo snap connect guvcview:hardware-observe

## What to test
* Can you properly launch the application?
* Can you properly capture a photo with the application?
* Can you properly capture a video with the application?
* If you have a non-AMD64 hardware, can you properly launch the application on it?
* Do you notice any problems during running the application?

## How to contribute
Here's the source repository of the snap: https://github.com/Lin-Buo-Ren/guvcview-snap
