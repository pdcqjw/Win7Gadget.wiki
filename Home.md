Welcome to the Win7Gadget wiki!
html FULL SCREEN
*http://robnyman.github.io/fullscreen/ 
1. How to use the Jquery in win gadget development
* http://www.360doc.com/content/14/0613/17/2443267_386332615.shtml
* https://wenku.baidu.com/view/1c84f12c453610661ed9f4ac.html

2.Save the project to C:\Users\%user profile%\AppData\Local\Microsoft\Windows Sidebar\Gadgets\
* \MyWeather.Gadget
* \MyWeather2.Gadget
* \MyWeather2.Gadget
3.Common setting
 http://xuzhensh.blog.163.com/blog/static/13927161920118895019569/
http://www.cnblogs.com/netWild/archive/2010/11/30/1892373.html
http://blog.csdn.net/piaolingzxh/article/details/6387889
1.1     文件设置

System.Gadget.Flyout.file = "flyout.html";//若需要flyout其他page，可以随时设置此属性
System.Gadget.settingsUI = "setting.html";
1.2     调试

//可以使用DebugView查看输出信息
System.Debug.outputString("update error: " + e.message);
1.3     数据传输

//将数据传递到Flyout.Htm页面
System.Gadget.Settings.writeString('sfid', this.sfid);
System.Gadget.Flyout.file = "flyout.html";
System.Gadget.Flyout.show = true;
//在Flyout.Htm页面接受数据
var id=System.Gadget.Settings.readString('sfid');
 
//从Gadget窗体访问flyout窗体:
System.Gadget.Flyout.document.parentWindow.<id/function/variable>
//从Flyout/Settings窗体访问Gadget窗体：
System.Gadget.document.parentWindow.<id/function/variable>
1.4     常见事件

//常常在main page中使用
System.Gadget.onSettingsClosed = function () {
    System.Debug.outputString("Setting Closed ...");
};
System.Gadget.Flyout.onHide = function () {
    System.Debug.outputString("Flyout Hide ...");
};
System.Gadget.onUndock = function () {
    System.Debug.outputString("Gadget undock ...");
};
System.Gadget.onDock = function () {
    System.Debug.outputString ("Gadget Dock");
};
//常在flyout page中使用
System.Gadget.Flyout.onShow=function() {
         System.Debug.outputString("Flyout Show");
}
