Welcome to the EasyUtils wiki!

* The EasyUtils contains some tools:

   * CrashHandler android程序崩溃日志记录类

   * LogUtil android 日志记录类，可根据日志level控制日志输出

   * DisplayUtil 显示参数工具类

   * CollectionUtil 集合操作类

   * ToastUtil 吐司工具类

   * PermissionsHelper 简单的权限封装

   * CustomProgressDialog 自定义dialog

   * TitleView 自定义titleView对ToolBar进行封装

   * NoticeAngle 角标View

* Using the tools
   
   * gradle the the project with: 

        `'com.bncggle:easyutil:last.version'`

   * Application Init

        `E.init(this)` 

     or
 
        `E.init(this).setDebug(true) //开启日志记录`

     or 
  
         `E.init(this).setCrashHandler("project Name").setDebug(true) //开启日志记录和奔溃日志保存`
       
   
