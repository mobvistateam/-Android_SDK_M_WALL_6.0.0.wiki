###Mobvista SDk M

###V6.0.0

The "M" version of MobvistaSDK.
    
## SDK功能简介
* 1.native接入形式，即通过sdk的接口获取数据并且由开发者自行选择如何显示广告
* 2.appwall接入形式，即开发者不需要关心如何展示广告，只需要提供appwall的入口，点击之后直接进入广告墙的展示
* 3.聚合FaceBook广告功能

## 接入前的准备
* 1.导入sdk_mobvista_360.jar到项目libs中
* 2.导入AudienceNetwork.jar到项目libs中（如果不希望展示facebook广告可以忽略此步骤）
* 3.配置sdk所需相关权限，如下：
Under the main manifest tag, add the following permissions:
```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
* 3.配置sdk使用广告墙所需声明，如下：
And in application tag, add the following activity:'
```xml
    <!-- MobvistaSDK *begin* -->
    <activity
        android:name="com.mobvista.sdk.m.core.AdMobvistaAct"
        android:screenOrientation="portrait">
    </activity>
    <!-- MobvistaSDK *end* -->
```
    
    
## FaceBook聚合功能特殊说明
**FaceBook 需要 安卓API版本在 9 或者 9以上**
**FaceBook 需要导入AudienceNetwork.jar到项目libs中**

## SDK的初始化和销毁
* 1.建议开发者在Application中初始化sdk，即调用MobvistaAd.init(Context context,String appId, String appKey) ，初始化中没有任何网络等操作在后台执行，只是需要初始化sdk必要类
* 2.建议开发者在app需要完全退出的时候销毁sdk,MobvistaAd.release()；

## Native数据接口接入方法  
1.确保sdk已经初始化   
2.初始化MobvistaAdNative    
3.通过MobvistaAdNative的loadAd(AdListener listener)方法加载数据   
4. 通过registerView(View view, AdTrackingListener listener)注册广告显示的view到sdk，后续会在这个view点击的时候直接跳转广告展示  
5. 在Activity的ondestroy方法中，通过MobvistaAdNative的release()方法释放MobvistaAdNative
    
Sample：
```java
 //STEP1: Initialization the SDK
  MobvistaAd.init(this, APPID, APPKEY);
 //STEP2: new nativeController
  nativeAd = MobvistaAd.newNativeController(this, UNITID, FACEBOOKID);
 //STEP3: Load native ad
  nativeAd.loadAd(new AdListener() {
      @Override
      public void onAdLoaded(Campaign campaign) {
          // Here you get the campaign, use the data & establish your UI stuff.
      }

       @Override
      public void onAdLoadError(String msg) {
         
      }

      @Override
      public void onAdClick(Campaign campaign) {
          
      }
  });

 //STEP4: when UI is ready, register your view to SDK and Let SDK to handle the tracking.
 nativeAd.registerView(mBtn3, null);

 //Or with AdTrackingListener
 //nativeAd.registerView(mBtn3, new AdTrackingListener() {
 //    //hide the methods here...
 //});

  //STEP5: release the nativeController
  nativeAd.release();
 

```
    
## AppWall接入方法
1.确保sdk已经初始化   
2.初始化MobvistaAdWall    
3.通过MobvistaAdWall的preloadWall()方法在初始化的时候先预加载数据，提高数据显示速度
4.在需要展示广告墙的时候通过调用MobvistaAdWall的clickWall()方法展示墙，如果开发者需要选择墙里面优先展示某个页面，可以选择调用clickWall(int tab)
5.在Activity的ondestroy方法中，通过MobvistaAdWall的release()方法释放MobvistaAdNative

Sample：
```java
 //STEP1: new wallController
  wallAd = MobvistaAd.newAdWallController(this, UNITID, FACEBOOKID);
 //STEP2: preload data
 wallAd.preloadWall();//预加载墙的数据
 
 //STEP3: In some cases, you need to set your icon with remote image from SDK, you can get drawable like this:
 Drawable drawable = wallAd.loadWallIcon(new WallIconCallback() {
			
	@Override
	public void loaded(Drawable drawable) {
            //myWallIcon is the view which click to show the adWall in your project.
            myWallIcon.setImageDrawable(drawable);
	}
	
	@Override
	public void failed() {
		
	}
 });
 //myWallIcon is the view which click to show the adWall in your project.
 myWallIcon.setImageDrawable(drawable);

 //STEP4: when user click your icon, show appwall.
 wallAd.clickWall();
 or
 wallAd.clickWall(0); set the first show tab by this method
 
 //Normally you should call clickWall() in onClick().
 //public void onClick(View v) {
 //   if(v.getId() == R.id.my_icon){
 //   	  wallAd.clickWall();
 //   }
 //}

//STEP5: release the nativeController
  wallAd.release();

```

**Entity Detail: Campaign**
```java

    private long id;

    private String packageName;   //package name of this Campaign

    private String appName;       //app name of this Campaign

    private String appDesc;       //app description

    private String iconUrl;       //icon url

    private String imageUrl;      //image url
	
    public String adCall;        //the string to show in the clickbutton


```

## 混淆sdk
建议开发者在混淆代码的时候添加如下代码到混淆规则中： 
```
-keep class com.mobvista.** {*; } 
-keep interface com.mobvista.** {*; } 
```
