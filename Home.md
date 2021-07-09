Welcome to the GreenShell wiki!

qemu内存：
https://abelsu7.top/2019/07/07/kvm-memory-virtualization/#3-3-%E5%AE%9E%E9%99%85%E5%86%85%E5%AD%98%E7%9A%84%E5%88%86%E9%85%8D


android display框架与数据流
https://blog.csdn.net/honour2sword/article/details/38265879

掌握Android图像显示原理
https://blog.csdn.net/tyuiof/article/details/108911079

Bitmap到底占用多大内存
http://www.52im.net/thread-147-1-1.html
http://www.52im.net/thread-148-1-1.html


https://github.com/wbo4958/jianshu/blob/master/docs/android-hwui/SurfaceFlinger%E4%B8%ADBuffer%E7%9A%84%E5%88%9B%E5%BB%BA%E4%B8%8E%E6%98%BE%E7%A4%BA/SurfaceFlinger%E4%B8%ADBuffer%E7%9A%84%E5%88%9B%E5%BB%BA%E4%B8%8E%E6%98%BE%E7%A4%BA.md

https://blog.csdn.net/yangwen123/article/details/22647255


https://blog.csdn.net/honour2sword/article/details/38265879








Vsync信号被称为图形引擎的心跳。



VSync信号由硬件产生时钟信号，当屏幕刷新率为60FPS时，VSync信号周期为16.666ms。

硬件产生的VSync信号由SurfaceFlinger转化为 Android系统使用的VSync，提供给App和SurfaceFlinger使用。

[1]App需要执行刷新动作时，先申请VSync，得到VSync信号后再执行测量，布局和绘制。

[2]SurferFlinger需要执行图层合成操作时，也需要先申请VSync，得到VSync信号后再执行后续操作。

[3]LCD按照16.666ms向系统请求内容刷新

这样App，SurfaceFlinger和LCD和谐地按照VSync指示的节奏进行绘制，合成和显示。



【1】VSync信号在安卓系统中的流程概要图

![avatar](d:\Doc\android\vsync\vysnc.png)

【2.1】VSync的硬件来源和 屏幕TE作为VSync源的时序示意


【2.2】 VSync PhaseOffset的设定和作用


