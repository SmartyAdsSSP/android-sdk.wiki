<h2>Android SDK for in-app advertising with SmartyAds SSP</h2>
<p>This is a free Software Development Kit for the Android application developers and publishers to monetize
    digital
    mobile inventory faster than the blink of an eye.
    SmartyAds integrates with <a href="/">SmartyAds SSP</a>, one single source of offerings tailored to
    publishers' needs.</p>
    
<h2>Table of contents</h2>
<ul>
    <li><a href="#Supported-Ad-Formats">Supported Ad formats</a></li>
    <li><a href="#Getting-Started">Getting Started</a></li>
    <li><a href="#Requirements">Requirements</a></li>
    <li><a href="#Installation">Installation</a></li>
    <li><a href="#SempleApp">Semple Test App</a></li>
    <li><a href="#Setup-App-Permissions-optional">Setup App Permissions (optional)</a></li>
    <li><a href="#Initializing-SmartyAds-SDK">Initializing SmartyAds SDK</a></li>
    <li><a href="#Gdpr-SmartyAds-SDK">Setting GDPR (Requirement)</a></li>
    <li><a href="#Show-Banners">Show Banners</a></li>
    <li><a href="#Interstitial">Show Interstitial</a></li>
    <li><a href="#Show-Vast-Video-ad">Show Vast(Video ad)</a></li>
    <li><a href="#Show-Rewarded-Video-ad">Show Rewarded video ad</a></li>
    <li><a href="#Show-Audio-ad">Show Audio Ad </a></li>
    <li><a href="#Show-Native">Show Native</a></li>
    <li><a href="#Adding-targeting-params">Adding targeting params</a></li>
    <li><a href="#Rendering-Problems-in-Android-Studio">Rendering Problems in Android Studio</a></li>
</ul>

<div id="Supported-Ad-Formats">
    <h2>Supported Ad formats</h2>
    <h3>Banner and rich media ads:</h3>

    <table class="bordered centered">
        <thead>
        <tr>
            <th>Size, DPI</th>
            <th>Type</th>
            <th>SmartyAdsSDK Size Constant</th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>320x50</td>
            <td>Standard Banner</td>
            <td>kSmartyAdSizeBanner</td>
        </tr>
        <tr>
            <td>320x100</td>
            <td>Large Banner</td>
            <td>kSmartyAdSizeLargeBanner</td>
        </tr>
        <tr>
            <td>300x250</td>
            <td>IAB Medium Rectangle</td>
            <td>kSmartyAdSizeIABMediumRectangle</td>
        </tr>
        <tr>
            <td>468x60</td>
            <td>IAB Full-Size Banner</td>
            <td>kPSmartyAdSizeIABFullSizeBanner</td>
        </tr>
        <tr>
            <td>728x90</td>
            <td>IAB Leaderboard</td>
            <td>kSmartyAdSizeIABLeaderBoard</td>
        </tr>
        </tbody>
    </table>

    <h3>Video ads:</h3>
    <p>Orientation: Landscape or Portrait</p>

    <h3>Native ads:</h3>
    <p>Recommended to use ListView and RecylerView</p>

    <h3>Interstitial ads:</h3>

    <table class="centered bordered">
        <thead>
        <tr>
            <th>Size, DPI</th>
            <th>Type</th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Custom size</td>
            <td>Full screen</td>
        </tr>
        </tbody>
    </table>

</div>
    
<div id="Getting-Started">
  <h2>Getting Started</h2>
  <p>Just a few steps to start:</p>
  <ol>
      <li>
          <p>Register your account on <a href="http://ssp.smartyads.com/login"><strong>SmartyAds Supply Side Platform</strong></a>.</p>
      </li>
      <li>
          <p>Confirm your registration by following the confirmation link sent via email</p>
      </li>
      <li>
          <p>Create your first mobile inventory, it should be reviewed and approved.</p>
      </li>
      <li>
          <p>After this, you will be granted access to create placements for your inventory, Add Placement button should become clickable.</p>
      </li>
      <li>
          <p>Click on Add Placement, add the targeting options, floor price and size of your placement, then save your changes.</p>
      </li>
      <li>Please note the <em><strong>Placement ID</strong>(e.g., ID#1234)</em> below it's title. It will be used later in your code to initialize the ad container.</li>
  </ol>
</div>
    
<div id="Requirements">
    <h2>Requirements</h2>
        <ul>
        <li> <p>Android 4.0+ (Jelly Bean, API 16) and higher. MRAID ads require API 19 and higher. Older Android versions will work, but are not officially supported. Recommended API version - 26.</p></li>

        <li><p>Google Play Services - for users ad tracking preferences. For more information, please see Google's Playstore support regarding Google Advertising ID (ADID)</p></li>
        <li><p><b>Recommended</b> Google Play Services 11.4.0</p></li>
        <li><p>android-support-v4.jar, r26 </p></li>
        <li><p>android-support-annotations.jar, r26 </p></li>
        <li><p>android-support-v7-recyclerview.jar, r26</p></li>
        <li><p>Android SDK:</p></li>
        <table class="bordered">
        <thead>
        <tr>
            <th class="center">Package</th>
            <th class="center">Minimum Version</th>
        </tr>
        </thead>
        <tbody>
        <tr>
            <td>Android SDK Tools</td>
            <td class="center">23</td>
        </tr>
        <tr>
            <td>Android SDK Platform-tools/Build-tools</td>
            <td class="center">23</td>
        </tr>
        <tr>
            <td>Android SDK</td>
            <td class="center">For Android modules, you need to install Android SDK 6.0.x (API 23) and SDK 6.0.0+.</td>
        </tr>
        </tbody>
        </table>
        </ul>
</div>
                
<div id="Installation">
    <h2>Installation</h2>

    <ul>
        <li>Provide Maven dependency into your Project gradle.build:</li>
    </ul>
    <pre class="prettyprint">allprojects {
    repositories {
        jcenter()
        google()
        // SmartyAds Maven dependepcies
        mavenCentral()
        mavenLocal()
        flatDir {
            dirs '../libs'
        }
        maven { url "https://jitpack.io" }
        maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
        maven { url "https://dl.bintray.com/smartyads/maven/" }
    }
}</pre>
<ul>
    <li>Include sdk dependency into your Module gradle.build:</li>
</ul>
<pre class="prettyprint">implementation('com.smartyads:ad-container:0.4.9') {
    transitive = true
}</pre>
<ul>
    <li>Synchronize project with Gradle files (Gradle sync)</li>
</ul>
<div>
<h3 style="color: red;">* Important!</h3>
<p>Enable&nbsp;<a href="https://developer.android.com/studio/build/multidex.html" target="_blank">Multidex</a>&nbsp;for your app.</p>

<ul class="collapsible" style="padding-left: 0; margin-left: 0;">
    <li style="list-style-type: none !important;">
    	 <div class="collapsible-header">Example Multidex</div>
	      <div class="collapsible-body">
	      	<pre class="prettyprint">apply plugin: 'com.android.application'
apply plugin: 'me.tatarka.retrolambda'
android {
    compileSdkVersion 28
    buildToolsVersion "28.0.3"
    defaultConfig {
        applicationId "com.smartyads.testapplication"
        minSdkVersion 16
        targetSdkVersion 28
        versionCode 11
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        [b]multiDexEnabled true[/b]
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'

        }
    }
    compileOptions {
        targetCompatibility JavaVersion.VERSION_1_8
        sourceCompatibility JavaVersion.VERSION_1_8
    }
    dependencies {
        compile fileTree(include: ['*.jar'], dir: 'libs')
        androidTestCompile('com.android.support.test.espresso:espresso-core:2.2.2', {
            exclude group: 'com.android.support', module: 'support-annotations'
        })

        compile 'com.android.support:appcompat-v7:26.+'
        compile 'com.android.support:design:26.+'
        compile 'com.android.support:cardview-v7:26.+'

        testCompile 'junit:junit:4.12'
        [b]compile 'com.android.support:multidex:1.0.1'[/b]

        compile('com.smartyads:ad-container:0.4.9') {
            transitive = true
        }
    }
}</pre>
	      </div>
    </li>					    
</ul> </div>

<div id="SempleApp">
<h2>Semple Test App</h2>
<p>You can download the application and test your creatives in it:&nbsp;<a target="_blank" href=":link_app">Test App</a></p>
</div>
          
<div id="Setup-App-Permissions-optional">
<h2>Setup App Permissions (optional)</h2>
<p>Edit your Android manifest to include the following (optional but recommended) permissions:</p>

<pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smartyads.sampleapp"&gt;

    &lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Grants the SDK permission to access a more accurate location based on GPS --&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Grants the SDK permission to access approximate location based on cell tower --&gt;

    &lt;!-- your app description --&gt;
&lt;/manifest&gt;</pre>

<p>SmartyAds SDK already has the following normal permissions required by the SDK:</p>

<ul>
    <li>
        <pre class="prettyprint">&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;;</pre>
    </li>
    <li>
        <pre class="prettyprint">&lt;uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/&gt;</pre>
    </li>
    <li>
        <pre class="prettyprint">&lt;uses-permission android:name="android.permission.INTERNET" /&gt;</pre>
    </li>
</ul>

<ul class="collapsible" style="padding-left: 0; margin-left: 0;">
<li style="list-style-type: none !important;">
      <div class="collapsible-header">Example AndroidManifest.xml</div>
      <div class="collapsible-body">
      	<pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.smartyads.testapplication"&gt;

    [b]&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;[/b]
    [b]&lt;uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/&gt;[/b]

    [b]&lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/&gt;[/b]
    [b]&lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/&gt;[/b]
    &lt;!-- required for video ads --&gt;
    [b]&lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/&gt;[/b]

    &lt;application
        [b]android:name="android.support.multidex.MultiDexApplication"[/b] // for MultiDex
        android:allowBackup="true"
        android:icon="@mipmap/pw_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme"&gt;
        &lt;activity android:name=".MainActivity"&gt;
            &lt;intent-filter&gt;
                &lt;action android:name="android.intent.action.MAIN" /&gt;

                &lt;category android:name="android.intent.category.LAUNCHER" /&gt;
            &lt;/intent-filter&gt;
        &lt;/activity&gt;
        &lt;activity android:name=".AdActivity"&gt;&lt;/activity&gt;
    &lt;/application&gt;
&lt;/manifest/&gt;</pre>
      </div>
      </li>
</ul>
       
 <h3>Working with Android 6.0 Runtime Permissions</h3>
 <p>If your app's target SDK is 23 or higher and the user's device is running Android 6.0 or higher, you are responsible for supporting &nbsp;<a href="https://developer.android.com/training/permissions/requesting" target="_blank">runtime permissions</a>&nbsp;, one of the &nbsp;<a href="https://developer.android.com/about/versions/marshmallow/android-6.0-changes" target="_blank">changes</a>&nbsp; introduced in Android 6.0 (API level 23). In addition to listing any dangerous permissions your app needs in the manifest, your app also has to explicitly request the dangerous permission(s) during runtime by calling method requestPermissions() in the &nbsp;<a href="https://developer.android.com/reference/android/support/v4/app/ActivityCompat" target="_blank">ActivityCompat</a>&nbsp; class.</p>
 <ul>
    <li><p>Dangerous permission &nbsp;<a href="https://developer.android.com/reference/android/Manifest.permission#ACCESS_COARSE_LOCATION" target="_blank">ACCESS_COARSE_LOCATION</a>&nbsp;is needed to pass network location data to MoPub.</p></li>
    <li><p>Dangerous permission &nbsp;<a href="https://developer.android.com/reference/android/Manifest.permission#ACCESS_FINE_LOCATION" target="_blank">ACCESS_FINE_LOCATION</a>&nbsp;ACCESS_FINE_LOCATION is needed to pass GPS location data to MoPub. Granting ACCESS_FINE_LOCATION also allows network location data to be passed to PW without the need to also grant ACCESS_COARSE_LOCATION.</p></li>
    <li><p>Dangerous permission &nbsp;<a href="https://developer.android.com/reference/android/Manifest.permission#WRITE_EXTERNAL_STORAGE" target="_blank">WRITE_EXTERNAL_STORAGE</a>&nbsp;WRITE_EXTERNAL_STORAGE is optional and only required for MRAID 2.0 storePicture ads.</p></li>
    <li><p><b>Note:</b> The user can deny granting any dangerous permissions during runtime, so please make sure your app can handle this properly.</p></li>
    <li><p><b>Note:</b> The user can revoke any permissions granted previously by going to your app's Settings screen, so please make sure your app can handle this properly.</p></li></ul>

<h3>Setting up required parameters in&nbsp;strings.xml</h3>

<p>Set the app distribution type<b>(required by SDK)</b> in your&nbsp;<i>strings.xml</i>&nbsp;file:</p>
<pre class="prettyprint">&lt;integer name="distribution_type"&gt;{0|1}&lt;/integer&gt;</pre>
<p>Where:</p>
<ul>
    <li>0 - app is free</li>
    <li>1 - the app is a paid version</li>
</ul>
<p>Now, add the banner_placement_id to&nbsp;strings.xml</p>
<pre class="prettyprint">&lt;string name="banner_placement_id"&gt;{your_banner_placement_id_here}&lt;/string&gt;</pre>
<h3 style="color: red;" id="Important">Important!</h3>
<p>Do not forget to replace the&nbsp;<b>your_banner_placement_id_here</b>&nbsp;with the placement ID from the Platform</p>
<pre class="prettyprint">&lt;string name="banner_placement_id"&gt;{1234}&lt;/string&gt;</pre>
</div>
                                
<div id="Initializing-SmartyAds-SDK">
<h2>Initializing SmartyAds SDK</h2>
<p>Call <b>com.smartyads.Ads#init(Context)</b> method as shown below:</p>
<p><b>Recommend</b> to invoke this initialization routine at least 10-15 seconds before you intend to load your first ad. </p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#init_java">JAVA</a></li>
        <li class="tab col s3"><a href="#init_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="init_java" class="col s12"><pre class="prettyprint">Ads.init(getApplicationContext());</pre></div>
    <div id="init_kotlin" class="col s12"><pre class="prettyprint">Ads.init(baseContext)</pre></div>
</div></div>

<div id="Gdpr-SmartyAds-SDK">
    <h2>Setting GDPR (Requirement)</h2>
    <p>To make your <a href="https://ssp.smartyads.com/help/gdpr">Android SDK GDPR</a> compliant please set one of the following options:</p>
    <p>- SdkConfig.GDPRconsentflag(boolean flag) - set a new value for GDPR user consent. GDPR user consent is a boolean value, where true = user consent given &amp; false = user consent denied or no information provided.</p>
    <p>- SdkConfig.getGdprConsentFlag() - get current GDPR value.</p>
        <div class="row">
        <div class="col s12">
          <ul class="tabs">
            <li class="tab col s3"><a href="#gdpr_java">JAVA</a></li>
            <li class="tab col s3"><a href="#gdpr_kotlin">KOTLIN</a></li>
          </ul>
        </div>
        <div id="gdpr_java" class="col s12"><pre class="prettyprint">SdkConfig.GDPRconsentflag(true);
boolean currentGdprFlag = SdkConfig.getGdprConsentFlag();</pre></div>
        <div id="gdpr_kotlin" class="col s12"><pre class="prettyprint">SdkConfig.GDPRconsentflag(true)
val currentGdprFlag  = SdkConfig.getGdprConsentFlag();</pre></div>
        </div> 
</div>
  
<div id="Show-Banners">      
<h2>Show Banners</h2>
<p>You can configure your banner ad view using XML:</p>
<pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;LinearLayout
   xmlns:android="http://schemas.android.com/apk/res/android"
   xmlns:smartyads="http://schemas.android.com/apk/res-auto"&gt;

   &lt;com.smartyads.adcontainer.BannerContainer
        android:id="@+id/banner_container"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"

        smartyads:adContainerId="@string/banner_id"
        smartyads:banner_width="300dp"
        smartyads:banner_height="250dp"
        smartyads:refreshTime="20"
        /&gt;

&lt;/LinearLayout&gt;</pre>
<p>Where</p>
<ul>
  <li>smartyads:adContainerId="@string/banner_id" - the <strong>placement ID</strong> you received</li>
  <li>smartyads:banner_width="300dp" - placement width</li>
  <li>smartyads:banner_height="250dp" - placement height</li>
  <li>smartyads:refreshTime="20" - Optional. Time in seconds after which the banner will expire and will be reloaded automatically. By default 20 sec.</li>
</ul>
<p>Make sure that xmlns:smartyads="http://schemas.android.com/apk/res-auto" was added to your root layout</p>
<p>Finally, call BannerContainer#loadAd()</p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#banner_xml_java">JAVA</a></li>
        <li class="tab col s3"><a href="#banner_xml_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="banner_xml_java" class="col s12"><pre class="prettyprint">BannerContainer bannerContainer = (BannerContainer) findViewById(R.id.banner_container);
bannerContainer.loadAd(new BannerOnLoadListener() {
    @Override
    public void onSuccess() {
        Log.d("YOUR_TAG","Banner succesfully loaded");
    }

    @Override
    public void onFailure(Exception e) {
        Log.e("YOUR_TAG","Cannot load ad: " + e.getMessage());
    }
});</pre></div>
    <div id="banner_xml_kotlin" class="col s12"><pre class="prettyprint">banner_container.loadAd(object : BannerOnLoadListener {
    override fun onSuccess() {
        Log.d("YOUR_TAG", "BannerOnLoadListener : onSuccess")
        banner.showAd(object : OnCacheListener{
        	override fun noAdCache(){
        	    Log.d("YOUR_TAG", "BannerOnLoadListener : noAdCache")
        	}
        })
    }
    override fun onFailure(p0: Exception?) {
        Log.d("YOUR_TAG", "BannerOnLoadListener : onFailure: " + p0)
    }
})</pre></div></div>

<p>There is an alternative method <code>BannerContainer#loadAd(BannerOnLoadListener)</code> that would be useful if you want to create request parameters programmatically.</p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#banner_java">JAVA</a></li>
        <li class="tab col s3"><a href="#banner_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="banner_java" class="col s12"><pre class="prettyprint">private FrameLayout mAdContainer;
private BannerContainer bannerContainer;

private int bannerWidth  = 300; // dp
private int bannerHeight = 250; // dp
private int refreshTime  =  20; // sec
private String placementId = getString(R.string.banner_placement_id);
    
mAdContainer = (FrameLayout) findViewById(R.id.ad_container);
bannerContainer = new BannerContainer(this, bannerWidth, bannerHeight, refreshTime, placementId);
mAdContainer.addView(bannerContainer);
bannerContainer.loadAd(new BannerOnLoadListener() {
    @Override
    public void onSuccess() {
        Log.d("YOUR_TAG","Banner succesfully loaded");
        bannerAdContainer.showAd(new OnCacheListener() {
             @Override
             public void noAdCache() {
                Log.d("YOUR_TAG","No any ad in cache");
             }
        });
    }

    @Override
    public void onFailure(Exception e) {
        Log.e("YOUR_TAG","Cannot load ad: " + e.getMessage());
    }
});</pre></div>
<div id="banner_kotlin" class="col s12"><pre class="prettyprint">private lateinit var bannerContainer : BannerContainer
private lateinit var mAdContainer : FrameLayout

private val bannerWidth = 300
private val bannerHeight = 250
private val refreshTime = 20
private val placementId = getString(R.string.banner_id)

mAdContainer = findViewById(R.id.ad_cntainer)
bannerContainer = BannerContainer(this, bannerWidth, bannerHeight, refreshTime, placementId)
mAdContainer.addView(bannerContainer)

banner.loadAd(object : BannerOnLoadListener {
    override fun onSuccess() {
        Log.d("YOUR_TAG", "BannerOnLoadListener : onSuccess")
        banner.showAd(object : OnCacheListener{
            override fun noAdCache(){
                Log.d("YOUR_TAG", "BannerOnLoadListener : noAdCache")
            }
        })
    }
    override fun onFailure(p0: Exception?) {
        Log.d("YOUR_TAG", "BannerOnLoadListener : onFailure: " + p0)
    }
})</pre></div></div></div>  

<div id="Interstitial">
<h2>Show Interstitial</h2>
<p>To show interstitial you just need to initialize ad container and call  <code>InterstitialAdContainer#loadAd(BannerOnLoadListener)</code> method as shown in example below</p>
 <div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#interstitial_java">JAVA</a></li>
        <li class="tab col s3"><a href="#interstitial_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="interstitial_java" class="col s12"> <pre class="prettyprint">private InterstitialAdContainer interstitial;

interstitial = new InterstitialAdContainer(this, getString(R.string.interstitial_placement_id));
interstitial.loadAd(new InterstitialListener() {
    @Override
    public void onSuccess() {
        Log.e("YOUR_TAG", "Ad loaded");
        interstitial.showAd(new OnCacheListener() {
             @Override
             public void noAdCache() {
                Log.d("YOUR_TAG","No any ad in cache");
             }
        });
    }

    @Override
    public void onFailure(Exception e) {
        Log.e("YOUR_TAG", "Cannot load interstitial, reason: " + e.getMessage());
    }

    @Override
    public void onClosed() {
        Log.d("YOUR_TAG", "Interstitial closed");
    }
});</pre></div>
<div id="interstitial_kotlin" class="col s12"><pre class="prettyprint">lateinit var interstitialAdContainer: InterstitialAdContainer	

interstitialAdContainer = InterstitialAdContainer(this,  getString(R.string.interstitial_placement_id))

interstitialAdContainer.loadAd(object : InterstitialListener {
    override fun onClosed() {
        Log.d("YOUR_TAG", "interstitialAdContainer : Closed")
    }
    
    override fun onSuccess() {
        interstitialAdContainer.showAd(object : OnCacheListener{
    	override fun noAdCache(){
    	    Log.d("YOUR_TAG", "interstitialAdContainer : noAdCache")
    	}
        })
        Log.d("YOUR_TAG", "interstitialAdContainer : onSuccess")
    }
    
    override fun onFailure(p0: Exception?) {
        p0?.printStackTrace()
        Log.d("YOUR_TAG", "interstitialAdContainer : onFailure " + p0)
    }
})</pre></div></div></div>

<div id="Show-Vast-Video-ad">
<h2>Show Vast(Video ad)</h2>
<p>Update your <code>AndroidManifest.xml</code> with new permission <code>WRITE_EXTERNAL_STORAGE</code></p>
<pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smartyads.sampleapp"&gt;

    &lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt; &lt;!-- Required. Allows an application to write to external storage. --&gt;

    &lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Optional. Grants the SDK permission to access a more accurate location based on GPS --&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Optional. Grants the SDK permission to access approximate location based on cell tower --&gt;

    &lt;!-- your app description --&gt;
&lt;/manifest&gt;</pre>
          <p>The usage of VideoContainer exactly the same as the usage of <a href="#show-interstitial">InterstitialAdContainer</a>):</p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#video_java">JAVA</a></li>
        <li class="tab col s3"><a href="#video_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="video_java" class="col s12"><pre class="prettyprint">private VideoContainer videoContainer;
videoContainer = new VideoContainer(this, getString(R.string.video_placement_id));
videoContainer.loadAd(new InterstitialListener() {
    @Override
    public void onSuccess() {
        Log.e("YOUR_TAG", "Ad loaded");
        videoContainer.showAd(new OnCacheListener() {
            @Override
            public void noAdCache() {
                Log.d("YOUR_TAG","No any ad in cache");
            }
        });
    }

    @Override
    public void onFailure(Exception e) {
        Log.e("YOUR_TAG", "Cannot load video, reason: " + e.getMessage());
    }

    @Override
    public void onClosed() {
        Log.d("YOUR_TAG", "Video closed");
    }
});</pre></div>
<div id="video_kotlin" class="col s12"><pre class="prettyprint">lateinit var videoContainer: VideoContainer

videoContainer = VideoContainer(this, getString(R.string.video_placement_id))

videoContainer.loadAd(object : InterstitialListener {
    override fun onClosed() {
	Log.d("YOUR_TAG", "videoContainer : Closed")
    }

    override fun onSuccess() {
	videoContainer.showAd(object : OnCacheListener{
	    override fun noAdCache(){
		Log.d("YOUR_TAG", "videoContainer : noAdCache")
	    }
	})
	Log.d("YOUR_TAG", "videoContainer : onSuccess")
    }

    override fun onFailure(p0: Exception?) {
	p0?.printStackTrace()
	Log.d("YOUR_TAG", "videoContainer : onFailure " + p0)
    }
})</pre></div></div></div>

                   <div id="Show-Rewarded-Video-ad">
                        <h2>Show Rewarded video ad</h2>
                        Update your&nbsp;<b>AndroidManifest.xml</b>&nbsp;with new permission&nbsp;<b>WRITE_EXTERNAL_STORAGE</b>
                        <pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smarty.sampleapp"&gt;

    &lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt; &lt;!-- Required. Allows an application to write to external storage. --&gt;

    &lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Optional. Grants the SDK permission to access a more accurate location based on GPS --&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Optional. Grants the SDK permission to access approximate location based on cell tower --&gt;

    &lt;!-- your app description --&gt;
&lt;/manifest&gt;
                        </pre>
                        <p>The usage of RewardedVvideoContainer exactly the same as the usage of&nbsp;<a href="#interstitial">InterstitialAdContainer</a>:</p>

                        <p>	You could give REWARD and AMOUNT fields to RewardedVideoContainer. They will be changed to macros, if those were indicated in the links when creating rewarded video placement  on <a href="/login"><strong>Smarty Supply Side Platform</strong></a> </p>
                        
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#rewarded_java">JAVA</a></li>
        <li class="tab col s3"><a href="#rewarded_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="rewarded_java" class="col s12"><pre class="prettyprint">private RewardedVideoContainer rewardedVideoContainer;

rewardedVideoContainer = new RewardedVideoContainer(this, getString(R.string.rewarded_video_placement_id));
rewardedVideoContainer.loadAd(new InterstitialListener() {
    @Override
    public void closed() {
        // Rewarded video closed. Nothing to do here in example case
    }

    @Override
    public void onSuccess() {
        Toast.makeText(AdActivity.this, R.string.success_load, Toast.LENGTH_SHORT).show();
    }

    @Override
    public void onFailure(Exception e) {
        showResult(e.getMessage());
    }
});</pre></div>

    <div id="rewarded_kotlin" class="col s12"><pre class="prettyprint">lateinit var rewardedVideoContainer : RewardedVideoContainer
    
rewardedVideoContainer = RewardedVideoContainer(this, getString(R.string.rewarded_video_placement_id))
rewardedVideoContainer.loadAd(object : InterstitialListener {
    override fun onClosed() {
        Log.d("YOUR_TAG", "rewardedVideoContainer : Closed")
    }
    
    override fun onSuccess() {
        rewardedVideoContainer.showAd(object : OnCacheListener{
    	override fun noAdCache(){
    	    Log.d("YOUR_TAG", "rewardedVideoContainer : noAdCache")
    	}
        })
        Log.d("YOUR_TAG", "rewardedVideoContainer : onSuccess")
    }
    
    override fun onFailure(p0: Exception?) {
        p0?.printStackTrace()
        Log.d("YOUR_TAG", "rewardedVideoContainer : onFailure " + p0)
    }
})</pre></div></div></div> 

                   <div id="Show-Audio-ad">
                        <h2>Show Audio ad</h2>
                        Update your&nbsp;<b>AndroidManifest.xml</b>&nbsp;with new permission&nbsp;<b>WRITE_EXTERNAL_STORAGE</b>
                        <pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smarty.sampleapp"&gt;

    &lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt; &lt;!-- Required. Allows an application to write to external storage. --&gt;

    &lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Optional. Grants the SDK permission to access a more accurate location based on GPS --&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Optional. Grants the SDK permission to access approximate location based on cell tower --&gt;

    &lt;!-- your app description --&gt;
&lt;/manifest&gt;
                        </pre>
                        
                        <div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#audio_java">JAVA</a></li>
        <li class="tab col s3"><a href="#audio_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="audio_java" class="col s12"><pre class="prettyprint">AudioContainer audioContainer;
    
int companionWidth = 300; // width of companion
int companionHeight = 250; // height of companion

audioContainer = new AudioContainer(this, companionWidth, companionHeight, getString(R.string.audio_placement_id));

audioContainer.loadAd(new AudioOnLoadListener() {

            @Override
            public void onSuccess() {
                Log.d("YOUR_TAG", "audioContainer : onSuccess");
            }

            @Override
            public void onFailure(Exception e) {
                Log.d("YOUR_TAG", "audioContainer : onFailure - " + e.getMessage());
            }
            @Override
            public void onStarted() {
                Log.d("YOUR_TAG", "audioContainer : onStarted");
            }

            @Override
            public void onCompanionShowed() {
                Log.d("YOUR_TAG", "audioContainer : onCompanionShowed");
            }

            @Override
            public void onPaused() {
               Log.d("YOUR_TAG", "audioContainer : onPaused");
            }

            @Override
            public void onResumed() {
                Log.d("YOUR_TAG", "audioContainer : onResumed");
            }

            @Override
            public void onClosed() {
                Log.d("YOUR_TAG", "audioContainer : onClosed");
            }

            @Override
            public void onVolumeChanged(float leftVolume, float rightVolume) {
                Log.d("YOUR_TAG", "audioContainer : onVolumeChanged - " + leftVolume + " : " + rightVolume);
            }

            @Override
            public void onCompanionClosed() {
                Log.d("YOUR_TAG", "audioContainer : onCompanionClosed");
            }

            @Override
            public void onCompletedWithReward(Map&lt;String, String&gt; rewardList) {
                showResult(getString(R.string.completed_ad));
                for ( Map.Entry&lt;String, String&gt;entry : rewardList.entrySet()) {
                    String reward = entry.getKey();
                    String amount = entry.getValue();
                    Log.d("YOUR_TAG", "Check reward: " + reward + " and amount: " + amount);
                }
            }

            @Override
            public void onClicked() {
                 Log.d("YOUR_TAG", "audioContainer : onClicked");
            }

            @Override
            public void onCompleted() {
                Log.d("YOUR_TAG", "audioContainer : onCompleted");
            }
        });</pre></div>

    <div id="audio_kotlin" class="col s12"><pre class="prettyprint">lateinit var audioContainer : AudioContainer
    
val companionWidth = 300; // width of companion
val companionHeight = 250; // height of companion    
    
audioContainer = AudioContainer(this, companionWidth, companionHeight, getString(R.string.audio_placement_id))

audioContainer.loadAd(object : AudioOnLoadListener {
            
            override fun onSuccess() {
                Log.d("YOUR_TAG", "audioContainer : onSuccess")
            }
            
            override fun onFailure(p0: Exception?) {
                p0?.printStackTrace()
                Log.d("YOUR_TAG", "audioContainer : onFailure " + p0)
            }    
            
            override fun onStarted() {
                Log.d("YOUR_TAG", "audioContainer : onStarted")
            }
            
            override fun onCompanionShowed() {
                Log.d("YOUR_TAG", "audioContainer : onCompanionShowed")
            }

            override fun onPaused() {
                Log.d("YOUR_TAG", "audioContainer : onPaused")
            }
            
            override fun onResumed() {
                Log.d("YOUR_TAG", "audioContainer : onResumed")
            }
            
            override fun onClosed() {
                Log.d("YOUR_TAG", "audioContainer : onClosed")
            }
            
            override fun onVolumeChanged(leftVolume:Float, rightVolume:Float) {
                Log.d("YOUR_TAG", "audioContainer : onVolumeChanged: " + " - " + leftVolume + ": " + rightVolume)
            }
            
            override fun onCompanionClosed() {
                Log.d("YOUR_TAG", "audioContainer : onCompanionClosed")
            }
            
            override fun onCompletedWithReward(rewardList : Map&lt;tString, String&gt; rewardList) {
                for (entry in rewardList) {
                    val reward = entry.getKey()
                    val amount = entry.getValue()
                    Log.d("YOUR_TAG", "audioContainer : onCompletedWithReward: " + " - " + reward + ": " + amount)
                }
            }

            override fun onClicked() {
                Log.d("YOUR_TAG", "audioContainer : onClicked")
            }
            
            override fun onCompleted() {
                Log.d("YOUR_TAG", "audioContainer : onCompleted")
            }
        });



rewardedVideoContainer.loadAd(object : InterstitialListener {
    override fun onClosed() {
        Log.d("YOUR_TAG", "interstitialAdContainer : Closed")
    }
    
    override fun onSuccess() {
        interstitialAdContainer.showAd(object : OnCacheListener{
    	override fun noAdCache(){
    	    Log.d("YOUR_TAG", "interstitialAdContainer : noAdCache")
    	}
        })
        Log.d("YOUR_TAG", "interstitialAdContainer : onSuccess")
    }
    
    override fun onFailure(p0: Exception?) {
        p0?.printStackTrace()
        Log.d("YOUR_TAG", "interstitialAdContainer : onFailure " + p0)
    }
})</pre></div></div></div> 

<div id="Show-Native">
<h2>Show Native</h2>
<p>To show native you just need to initialize ad container through <em>Builder</em> and call NativeAdContainer#loadAd(loadListener) method as shown in example below. You should give to a Builder all fields that you specified while creating native placement on <a href="http://ssp.smartyads.com/login"><strong>SmartyAds Supply Side Platform</strong></a>.</p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#shownative_java">JAVA</a></li>
        <li class="tab col s3"><a href="#shownative_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="shownative_java" class="col s12">          <pre class="prettyprint">NativeAdContainer native = NativeAdContainer.Builder(getContext(),
  getContext().getString(R.string.native_placement_id))
  .setTitleView(myTitleView)
  .setDescriptionView(myDescriptionView)
  .setSponsoredTextView(mySponsoredTextView)
  .setPriceView(myPriceView)
  .setImageView(myImageView)
  .setCtaView(myActionButton)
  // Another specified fields
  .build();
  
native.loadAd(new NativeOnLoadListener() {
  @Override public void onSuccess() {
    switchLoadingState(false);
    showResult("success");
  }

  @Override public void onFailure(Exception e) {
    switchLoadingState(false);
    showResult("Failure: " + e.getMessage());
  }
});</pre></div>
<div id="shownative_kotlin" class="col s12"><pre class="prettyprint">lateinit var nativeAdContainer: NativeAdContainer
nativeAdContainer = NativeAdContainer.Builder(nativeAdContainer)
  .setTitleView(myTitleView)
  .setDescriptionView(myDescriptionView)
  .setSponsoredTextView(mySponsoredTextView)
  .setPriceView(myPriceView)
  .setImageView(myImageView)
  .setCtaView(myActionButton)
  // Another specified fields
  .build();

nativeAdContainer.loadAd(object : NativeOnLoadListener{
    override fun onSuccess() {
        Log.d("YOUR_TAG", "nativeAdContainer : onSuccess")
    }

    override fun onFailure(p0: Exception?) {
        Log.d("YOUR_TAG", "nativeAdContainer : onFailure: " + p0)
    }

})</pre></div></div></div>
         
<p>where <strong>R.string.native_placement_id</strong> - your native placement id(see <a href="#important">#important</a>)</p>

<div id="Adding-targeting-params">
<h2>Adding targeting params</h2>
<p>Targeting params are data that are provided for the SDK that will improve ad targeting.
  The params are not required and can be provided if your application has such data.
  There are three targeting parameters types:</p>
<ul>
  <li>Gender: male, female, other - user gender</li>
  <li>Year of birth - year of a user birthday</li>
  <li>Keywords - user interests or intents</li>
</ul>
<p>Usage:</p>
<div class="row">
    <div class="col s12">
      <ul class="tabs">
        <li class="tab col s3"><a href="#targeting_java">JAVA</a></li>
        <li class="tab col s3"><a href="#targeting_kotlin">KOTLIN</a></li>
      </ul>
    </div>
    <div id="targeting_java" class="col s12"><pre class="prettyprint">UserKeywords userKeywords = new UserKeywords()
                .addKeywords("interest 1", "interest 2")
                .addKeywords(Collections.singletonList("interest 3"));

interstitialAdContainer.addTargetingData(Gender.MALE)
        .addTargetingData(new YearOfBirth(1990))
        .addTargetingData(userKeywords);</pre></div>
<div id="targeting_kotlin" class="col s12"><pre class="prettyprint">val userKeywords = UserKeywords()
        .addKeywords("interest 1", "interest 2")
        .addKeywords(Collections.singletonList("interest 3"))

interstitialAdContainer.addTargetingData(Gender.MALE)
        .addTargetingData(YearOfBirth(1990))
        .addTargetingData(userKeywords);</pre></div></div></div>

<div id="Rendering-Problems-in-Android-Studio">
<h2>Rendering Problems in Android Studio</h2>
<p>In case you got rendering problems(VerifyError) in Preview mode, add <code>-noverify</code> VM option to Android Studio:</p>
<ul>
  <li>Menu <em>Help</em> -&gt; <em>Edit Custom VM Options...</em></li>
  <li>Add <em>-noverify</em> key</li>
  <li>Restart Android Studio</li>
</ul>
</div></div>