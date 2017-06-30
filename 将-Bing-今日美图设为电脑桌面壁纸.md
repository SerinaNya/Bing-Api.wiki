![Example](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-2.png)

( 壁纸为 2017 年儿童节当天的 Bing 今日美图 )

所以说...你想这么玩吗？自动把每日的 Bing 今日美图设为你的电脑桌面壁纸？

## 所需工具

Wallpaper Engine ( Steam 有售，国区价格￥18，商店页面[戳这里](http://store.steampowered.com/app/431960/Wallpaper_Engine/))

一个已经部署好的辣鸡 Bing 今日美图 API

###### 就这些。

## 如何部署？

首先，新建一个文件夹（名称随意），在里面新建一个无格式文本文件（即「文本文档」）

![新建无格式文本文件](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-5.png)

改名 ```index.html```

![改名](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-6.png)

使用 **[Notepad++](https://notepad-plus-plus.org) ** 或其他**代码编辑器**打开，将以下内容输入并保存：

```
<html>
<head>
<meta http-equiv="refresh" content="0; url= http://your-domain.com/bingpic.php" />
</head>
</html>
```

然后打开 Wallpaper Engine，右键 Wallpaper Engine 的托盘图标，选择「制作壁纸」

![制作壁纸](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-8.png)

选择「新网页壁纸」

![新网页壁纸](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-11.png)

「工程名称」可以按个人喜好输入，「导入文件夹」则导入你刚才新建的那个包含 ```index.html``` 的文件夹

![导入文件夹](https://www.littleqiu.net/wp-content/uploads/2017/06/图像-13.png)

![导入后](https://www.littleqiu.net/wp-content/uploads/2017/06/QQ截图20170601201141.png)

点击「确认」，此时右边的「预览」窗口应该就会显示出当日的 Bing 今日美图。

这个时候，左上角「文件」「保存」即可。

然后右键 Wallpaper Engine 的托盘图标，选择「更改壁纸」，此时你的壁纸列表里应该已经出现了你刚刚制作的壁纸。选择你的壁纸，点击右下角的确认即可。

### So Easy!