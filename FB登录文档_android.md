

#FBloginSDK v2.2 接入_安卓
本文档的目的在于辅助Cp方技术人员一步步完成fblogin接入。
附录列出了fb sdk 官方地址

####提纲
* 安卓SDK
* FB登录
* 附录

##安卓SDK

	
fbsdk2.2版本提供了最新的方式供开发者接入。总的来说，接口更加封闭，不灵活，好处是接入更简单。所有的登录操作，登录状态都封装为一个名叫LoginButton的控件，只要把这个控件包含的UI里就可以，当用户没登陆时，它显示为“Login with facebook”,用户登录后，按钮显示为“Logout”。我们也提供了不使用LoginButton，自定义外观的例子。

#####下载SDK

[下载SDK](https://developers.facebook.com/resources/facebook-android-sdk-current.zip)

#####安装FacebookSDK for Android

解压下载的SDK到工作区，按照以下的步骤导入 SDK 到 IDE (ex: Eclipse)


1.打开 Eclipse菜单 File > Import 

2.选择 "General > Existing Projects into Workspace"

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xpa1/t39.2178-6/10734295_1374280356204885_1322396351_n.png)


1. 选择解压缩SDK的目录
2. 去掉勾选“Copy projects into workspace”。这样示例代码的引用关系不会错。
3. 点击完成导入SDK

####给你的工程引用Facebook SDK

(fb SDK是个library工程)

1.选择你的工程工程 右键属性 Andoird Add library.

2.选择已存在的FacebookSDK工程，添加

这样，你的工程就已经引用了fb sdk，可以开始相应编码。



####修改Android Manifest

1.添加权限`android.permission.INTERNET`

	    <!-- FaceBook 相关权限 開發FaceBook App一定要開啟網路的使用權限 -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <!-- FaceBook 相关权限 -->

添加 `meta-data`
name为 `com.facebook.sdk.ApplicationId` 
value为 `facebook_app_id`
		
		<meta-data android:name="com.facebook.sdk.ApplicationId" android:value="\ 707699942681418"/>
	
meta-data这行，com.facebook.sdk.ApplicationId的value替换为我们的运行人员提供的appid,***注意，只替换数字部分,保留‘\ ’***。	
		
至此，你的工程已经可以集成fb sdk的具体功能。



####生成安卓开发者 Key Hash
对于你的facebook app，使用以下代码打印出keyhash

***把com.facebook.samples.loginhowto替换为你的包名***

		@Override
	public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    try {
        PackageInfo info = getPackageManager().getPackageInfo(
                "com.facebook.samples.loginhowto", 
                PackageManager.GET_SIGNATURES);
        for (Signature signature : info.signatures) {
            MessageDigest md = MessageDigest.getInstance("SHA");
            md.update(signature.toByteArray());
            Log.d("KeyHash:", Base64.encodeToString(md.digest(), Base64.DEFAULT));
            }
    } catch (NameNotFoundException e) {

    } catch (NoSuchAlgorithmException e) {

    }
    ...

####创建/配置Facebook app
`由我们的运营人员完成。`
*** KeyHash***：`cp技术提供`
***Single Sign On***:务必开启


![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851567_184194185113095_1131519201_n.png)




##FB 登录

#####概述

fb sdk提供了LoginButton，在游戏里使用这个按钮就可以实现fb login。LoginButton 维持着session状态，当认证状态发生变化时，按钮显示相应的文字。

你可能有这样的需求，想像LoginButton一样，在用户认证状态发生变化时，控制其他UI组件做出响应。Facebook SDK里使用UiLifecycleHelper和Session.StatusCallback这两个Class，来处理大部分关于ssison状态变化管理的复杂性。
只要在你的activity或者fragment里创建一个UiLifecycleHelper的实例，传入Session.StatusCallback listener，就可以增加基于认证状态变化的功能。这些方法在创建，打开，保存，恢复active Facebook session时被调用。实现Session.StatusCallback listener时，通过override的call（）方法， 在登入登出时做出定制化的响应。


FBLoginButtongSample 是按照官方文档写成:

* 在res/layout/main.xml里添加fb组件LoginButton，***注意，新建的工程里这个文件使用RelativeLayout，要改成LinearLayout***

		<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    	xmlns:tools="http://schemas.android.com/tools"
    	android:layout_width="match_parent"
    	android:layout_height="match_parent"
    	android:orientation="vertical">
    	<com.facebook.widget.LoginButton
        android:id="@+id/authButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="30dp"
        />
		</LinearLayout>



* 封装loginbutton到MainFragment。隐藏对fbsession的管理细节以及具体回调

* 在MainActivity中集成按钮



####运行示例
FacebookSDK包含很多其他示例，不赘述。这里单说登录。
导入工程后，eclipse里增加了很多工程，其中包括3个本文涉及的部分。
一是FacebookSDK工程，以及两个示例，演示了使用LoginButton和自定义外观的登录。

示例概述

1）使用FBLoginButton，运行FBLoginButtonSample。

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xaf1/t39.2178-6/10173504_747059372004917_1281001803_n.png)




2）不使用facebok提供的按钮，自定义外观的例子，请运行FBCustomLoginSample。


#####4.开始编码

#####配置 AndroidManifest.xml


1）配置权限

    ...
    <!-- FaceBook 相关权限 開發FaceBook App一定要開啟網路的使用權限 -->
    <uses-permission android:name="android.permission.INTERNET"/>
    <!-- FaceBook 相关权限 -->
    ...


2）配置 Activity

		...
        <!-- Facebook登录-->
        <activity android:name="com.facebook.LoginActivity"
                  android:theme="@android:style/Theme.Translucent.NoTitleBar"
                  android:label="@string/app_name" />
        ...



***此时可能jar包冲突，编译不过，删除你的android工程下lib目录里的android-support-v4.jar，项目清理 自动编译，就好了，有时需要关闭elipse重新打开***


3）代码逻辑

覆盖 Session.StatusCallback的call方法，完成自己的特定功能，比如获得用户的facebook userId。调用UiLifecycleHelper的相应方法，来管理seesion的生命周期。

* 使用FBLoginButton 参见 FBLoginButtonSample。

* 不使用facebok提供的按钮，自定义外观，参见FBCustomLoginSample。


#####附：官方文档
[FacebookSDK For Android v2.2 官方文档](https://developers.facebook.com/docs/android/login-with-facebook/v2.2?locale=zh_TW)
	  
	 

            
            
            
            