

#FBloginSDK v2.2 接入
本文分两部分，前半部分为IOS，后半部分andoird ，附录列出了fb sdk 官方文档地址

####提纲

* FacebookSDK
* 登录
* 附录

##IOS

	
####接入步骤：
配置环境 

第一步: 前提条件  开发环境
运行OSx的mac，IDE为xcode 

第二步: 安装Facebook SDK for iOS

下载 IOS SDK，双击pkg以安装
默认安装路径为 ~/Documents/FacebookSDK.

[下载 IOS SDK](https://developers.facebook.com/resources/facebook-ios-sdk-current.pkg)

第三步: 获得 Facebook App ID

***注意：我们会创建Facebook app 提供Facebook App ID ***


![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851563_216692428513581_869169514_n.png)

需要填写的Bundle Identifier 在xcode的 project 页可以找到。`你们提供` 
![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851582_513311175399624_1454431613_n.png)

第四步: 配置你的 Xcode工程

从~/Documents/FacebookSDK 拖动 FacebookSDK.framework 目录到你工程的Frameworks下

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xpa1/t39.2178-6/851586_194883800659422_820904260_n.png)
![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851559_474331895971007_1155327784_n.png)


去掉‘Copy items into destination group's folder (if needed)’前边的勾，
，选中‘Create groups for any added folders’
![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xpa1/t39.2178-6/851576_660566167290594_1931798381_n.png
)

好了，facebook SDK会自动加载其中的资源和框架。
#####配置.plist
1.创建key  FacebookAppID，String类型，值为对应的Facebook appID。

2 创建key FacebookDisplayName，String类型，值为Facebook app name（在Facebook App Dashboard所配置的）。`我们提供`

3 创建URL types，Array类型，子节点URL Schemes，唯一string类型的item元素填写'fbxxx'。xxx是facebook appid。


plist配置后的如下

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xpa1/t39.2178-6/851559_148282688685691_1981352615_n.png)

第五步: 开始编码 （第六到第十步）

SDK已经加入到工程，在实现文件的头部加入如下代码来引用Facebook SDK头文件，就可以进行相关编码。
	
		#import <FacebookSDK/FacebookSDK.h>
		


完成了前边的工作，我们先来运行示例代码看看效果。

第六步：下载fb login示例代码，运行示例

第七步：开始编码，复制粘贴

第八步：运行代码，发现问题

第九步：对比与示例代码的区别

第十步：重复第八步和第九步 直到搞定

	复制粘贴？？！！
	没错，复制粘贴！！
	复制粘贴通常能够避免你手工写代码的语法错误，加快进度


	那岂不 知其然不知其所以然？！
	
	接入fb登录后，你查看这份文章的目的达到，任务完成。
	如果有兴趣也有时间，可以把示例工程另存为一个小的测试工程。
	在这个测试工程这里改改，那里改改，看看会发生生么，参考fb官方文档，那里介绍了原理。
	
	这份说明旨在让您能够尽快接入fb登录，这是唯一目的。所以，本文很糙很直白。
	作为合作伙伴，我们觉得，应该让一切简单明了，没有必要在文档里故作高深，那样只会浪费大家的时间。
	行文仓促，我们会不断改进。


###下载fblogin示例代码
		git clone https://github.com/facebookarchive/ios-howtos
		
###运行示例
		
###1.使用login按钮

参见示例目录中的工程FBLoginUIControlSample
顾名思义，他使用了fb提供的外观 FBLoginUIControl

####概述
login按钮外观

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851580_650602211663185_74135741_n.png)

未登录时，按钮显示如上方左图，点击后进入fb登录流程。
若设备上安装了facebook apk，出现fb app的登录画面，若没有安装，出现web版fb登录画面
登录后显示Log out字样，如上方右图。`

点击logout，处于登出状态。整个示例演示了登入登出状态的变化。
![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851553_1464810057080144_1176714674_n.png)

点击logout，设备出现下图外观，

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851554_269369339894608_997990263_n.png)
<!--这个logout有点坑，要点后要在还要再点一个Logout按钮，但竖屏时，不容易找到下方那个红色的Logout 按钮，他在屏幕最下方-->

####前提条件：
1.配置环境

2.工程里添加Facebook SDK

3.配置链接到你ios app的facebook app，****开启 Single Sign On****

4.plist文件里添加Facebook app ID和display name
####代码实现
参见示例代码

###2.自定义外观
不使用fb提供的按钮，绑定你自己的登录按钮。
参见示例目录中的工程FBLoginUIControlSample


####概述

示例里，登录绑定在如下按钮的点击事件上。
![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xpa1/t39.2178-6/851563_425568637549163_1806661384_n.png)


运行示例，登录后显示下方画面，示例代码里要求的用户权限仅仅为公开信息public profile。如果仅仅使用fb登录，不想因为索要太多权限导致用户流失，只需要mail权限即可。

![image](https://fbcdn-dragon-a.akamaihd.net/hphotos-ak-xap1/t39.2178-6/851545_184234875094321_821113717_n.png)


####前提条件：
1.配置环境

2.工程里添加Facebook SDK

3.配置链接到你ios app的facebook app，****开启 Single Sign On****

4.plist文件里添加Facebook app ID和display name

####代码实现
参见示例代码


#####附：[FacebookSDK for IOS 官方文档](https://developers.facebook.com/docs/facebook-login/ios/v2.2?locale=zh_TW)
	  
	   
	

            
            
            
            