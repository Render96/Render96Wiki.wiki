To add to the presentation of this wiki I've been adding little animations to the pages that are often just the animations recorded from the games themselves with editing as needed. I'll be using this page as a guide on my process to keep myself reminded in the future how to do so and help other people interested in animation extraction for their own needs.

Keep in mind this guide assumes you have some understanding of the programs being used and the technical side of games such as knowing pixel resolutions and frames per second. If you don't this may be hard to follow.

#### Tools Used:
> OBS Studio

* https://obsproject.com/

> VLC media player

* https://www.videolan.org/

> Photoshop

> Premiere Pro or After Effects

There should be alternative programs that work for this but this is what works for me currently. If anyone knows alternatives or a better process I will list them here.


***

## Lossless recording in OBS

To start I'll show the settings needed for this.

Go to **File > Settings > Output**.
 
Now set the **Recording Quality to Lossless Quality**. This will only appear if "Output Mode: Simple" is selected at the top

![](https://i.imgur.com/d8pQd2W.png)

Now go to **File > Settings > Advanced**.

Set **Color Format to RGB** then set **Color Range to Full**. If this isn't done there will be a tiny amount of artifacting in your recordings.

![](https://i.imgur.com/yGmiSYo.png)

![](https://i.imgur.com/rPbAZTr.png)

Now you need to know the exact resolution and FPS your gameplay footage is. Once you know this go to **File > Settings > Video** and type in what it is.

![](https://i.imgur.com/620nPy5.png)
>Example 

Now you're all set to record the cleanest footage you possibly can. Your video filesizes will be ungodly bloated now but it's perfect for ripping out clean assets you need for .gif's or videos.

## Using VLC to create a .png sequence

Adobe programs have issues with the lossless .avi files OBS creates. The only current method I know to get these videos into Adobe programs is to convert the video to a .png sequence which OBS cannot do. Luckily VLC has the ability to take screenshots of every frame in your video files which then can be used as a .png sequence. There may be an easier method than this so feel free to let me know if there is.

Now to get started in VLC go to **Tools > Preferences**. In the bottom left corner you will see **Show Settings** which needs to be set to **All**.

![](https://i.imgur.com/fPiEen2.png)

In this menu scroll down to **Video** and open the **Filters** dropdown then scroll down to **Scene filter** and click it.

![](https://i.imgur.com/weOewL9.png)

![](https://i.imgur.com/xpp2waa.png)

In this tab do this:

![](https://i.imgur.com/hrEtNw7.png)

* **Image Format:** type in "png"

* **Image Width/Height:** set to what your resolution is

* **Filename prefix:** can be whatever name you want your image sequence

* **Directory path prefix:** copy/paste the folder location you want your images to appear in

* **Recording ratio:** put "1". 

>The number in **Recording ratio** means how many frames will play before a screenshot it taken. Setting to 1 means a screenshot every frame while for example 60 would mean a screenshot every 60 frames.

Now that this is all set make sure to click **save** on the bottom right. Scroll back up to the **Filters** dropdown and click on that name itself. This will bring up a menu where on the top right corner you will have to checkmark *Scene video filter* to turn this on.

![](https://i.imgur.com/j5XX97y.png)

**Make sure you turn this off when using VLC normally. Having this checkmarked on will mean it will create images every single time you watch a video inside VLC.**

**VLC is weird and will not make these changes work unless you exit the program after saving.** Now that everything is set simply find the video file you want and open it in VLC which will spam images into your selected folder for every frame of the video you watch. You can now use the images in this folder to import as a .png sequence in Adobe programs.