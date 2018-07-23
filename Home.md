<h2>Android SDK for in-app advertising with SmartyAds SSP</h2>
                <p>This is a free Software Development Kit for the Android application developers and publishers to monetize
                    digital
                    mobile inventory faster than the blink of an eye.
                    SmartyAds integrates with <a href="http://ssp.smartyads.com/login">SmartyAds SSP</a>, one single source of offerings tailored to
                    publishers' needs.</p>
                    
<h2>Table of contents</h2>
<ul>
    <li><a href="#supported-ad-formats">Supported Ad formats</a></li>
    <li><a href="#getting-started">Getting Started</a></li>
    <li><a href="#requirements">Requirements</a></li>
    <li><a href="#installation">Installation</a></li>
    <li><a href="#setup-app-permissions-optional">Setup App Permissions (optional)</a></li>
    <li><a href="#initializing-smartyads-sdk">Initializing SmartyAds SDK</a></li>
    <li><a href="#setting-gdpr-requirement">Setting GDPR (Requirement)</a></li>
    <li><a href="#show-banners">Show Banners</a></li>
    <li><a href="#show-interstitial">Show Interstitial</a></li>
    <li><a href="#show-vast-video-ad">Show Vast(Video ad)</a></li>
    <li><a href="#show-native">Show Native</a></li>
    <li><a href="#ads-caching-configuration">Ads caching configuration</a></li>
    <li><a href="#adding-targeting-params">Adding targeting params</a></li>
    <li><a href="#rendering-problems-in-android-studio">Rendering Problems in Android Studio</a></li>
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
<p>In accordance with the IAB specification:</p>

<table class="bordered">
    <thead>
    <tr>
        <th class="center">Field</th>
        <th class="center">Scope</th>
        <th class="center">Type</th>
        <th class="center">Default</th>
        <th class="center">Description</th>
    </tr>
    </thead>
    <tbody>
    <tr>
        <td class="center">ver</td>
        <td class="center">optional</td>
        <td class="center">string</td>
        <td class="center">1.2</td>
        <td>Version of the Native Markup version in use</td>
    </tr>
    <tr>
        <td class="center">context</td>
        <td class="center">recommended</td>
        <td class="center">integer</td>
        <td class="center">-</td>
        <td>The context in which the ad appears. See Table of Context IDs below for a list of supported context types.
        </td>
    </tr>
    <tr>
        <td class="center">contextsubtype</td>
        <td class="center">optional</td>
        <td class="center">integer</td>
        <td class="center">-</td>
        <td>A more detailed context in which the ad appears.<br>
            <b>Supported SubType IDs:</b>
            <ul>
                <li>10 General or mixed content.</li>
                <li>11 Primarily article content (which of course could include images, etc as part of the article)
                </li>
                <li>12 Primarily video content</li>
                <li>13 Primarily audio content</li>
                <li>14 Primarily image content</li>
                <li>15 User-generated content - forums, comments, etc</li>
                <li>20 General social content such as a general social network</li>
                <li>21 Primarily email content</li>
                <li>22 Primarily chat/IM content</li>
                <li>30 Content focused on selling products, whether digital or physical</li>
                <li>31 Application store/marketplace</li>
                <li>32 Product reviews site primarily (which may sell product secondarily)</li>
                <li>500+ To be defined by the exchange</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td class="center">plcmttype</td>
        <td class="center">recommended</td>
        <td class="center">integer</td>
        <td class="center">-</td>
        <td>
            <b>The design/format/layout of the ad unit being offered. Supported Placement Type IDs:</b>
            <ul>
                <li>1 In the feed of content - for example as an item inside the organic feed/grid/listing/carousel.
                </li>
                <li>2 In the atomic unit of the content - IE in the article page or single image page</li>
                <li>3 Outside the core content - for example in the ads section on the right rail, as a banner-style
                    placement near the content, etc.
                </li>
                <li>4 Recommendation widget, most commonly presented below the article content.</li>
                <li>500+ To be defined by the exchange</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td class="center">plcmtcnt</td>
        <td class="center">optional</td>
        <td class="center">integer</td>
        <td class="center">1</td>
        <td>The number of identical placements in this Layout.</td>
    </tr>
    <tr>
        <td class="center">seq</td>
        <td class="center">optional</td>
        <td class="center">integer</td>
        <td class="center">0</td>
        <td><b>0</b> for the first ad,<br> <b>1</b> for the second ad, and so on. <br>Note this would generally NOT be used in combination with plcmtcnt - either you are auctioning multiple identical placements (in which case <b>plcmtcnt &gt; 1</b>, <b>seq = 0</b>) or you are holding separate auctions for distinct items in the feed (in which case <b>plcmtcnt = 1</b>, <b>seq =&gt;= 1</b>)</td>
    </tr>
    <tr>
        <td class="center">assets</td>
        <td class="center">required</td>
        <td class="center">array of objects</td>
        <td class="center">-</td>
        <td>An array of Asset Objects. Any bid response must comply with the array of elements expressed in the bid request.</td>
    </tr>
    <tr>
        <td class="center">aurlsupport</td>
        <td class="center">optional</td>
        <td class="center">integer</td>
        <td class="center">0</td>
        <td>0 Whether the supply source / impression supports returning an assetsurl instead of an asset object. <br><br> 0 or the absence of the field indicates no such support</td>
    </tr>
    <tr>
        <td class="center">durlsupport</td>
        <td class="center">optional</td>
        <td class="center">integer</td>
        <td class="center">0</td>
        <td>Whether the supply source / impression supports returning a dco url instead of an asset object. 0 or the absence of the field indicates no such support.</td>
    </tr>
    <tr>
        <td class="center">eventtrackers</td>
        <td class="center">optional</td>
        <td class="center">array of objects</td>
        <td class="center">-</td>
        <td>Specifies what type of event tracking is supported - see Event Trackers Request Object</td>
    </tr>
    <tr>
        <td class="center">privacy</td>
        <td class="center">recommended</td>
        <td class="center">integer</td>
        <td class="center">0</td>
        <td>Set to 1 when the native ad supports buyer-specific privacy notice. Set to 0 (or field absent) when the native ad doesn’t support custom privacy links or if support is unknown.</td>
    </tr>
    <tr>
        <td class="center">ext</td>
        <td class="center">optional</td>
        <td class="center">object</td>
        <td class="center">-</td>
        <td>This object is a placeholder that may contain custom JSON agreed to by the parties to support flexibility beyond the standard defined in this specification</td>
    </tr>
    </tbody>
</table>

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
<pre class="prettyprint">repositories {
   jcenter()
   // SmartyAds Maven dependepcies
   mavenCentral()
   mavenLocal()
   flatDir {
      dirs '../libs'
   }
   maven { url "https://jitpack.io" }
   maven { url "https://s3.amazonaws.com/moat-sdk-builds" }
   maven { url "https://dl.bintray.com/smartyads/maven/" }
   maven {
      url 'https://maven.google.com/'
      name 'Google'
   } 
}
</pre>

<ul>
    <li>Include sdk dependency into your Module gradle.build:</li>
</ul>

<pre class="prettyprint">compile('com.smartyads:ad-container:0.4.6') {
   transitive = true
}
</pre>
<ul>
    <li>Synchronize project with Gradle files (Gradle sync)</li>
</ul>
<h3><b>OR</b></h3>

<ul>
    <li>Download aar lib from latest release:&nbsp;<a target="_blank" href=":link">ad-container-0.4.6-release.zip</a></li>
    <li>In Android studio: <b>File</b> -&gt; <b>New</b> -&gt; <b> New Module and choose Import .jar/.aar</b> Package, press next</li>
    <li>File name: path to aar</li>
    <li><b>File</b> -&gt; <b>Project Structure</b> -&gt; <b>{your_module_tab}</b> -&gt; dependencies and add just imported module as dependency</li>
</ul>

<p>You also need to add the following dependencies in your build.gradle file for proper SDK performance.</p>
<pre class="prettyprint">compile 'com.android.support:appcompat-v7:26.0.1'
compile 'com.google.code.gson:gson:2.8.0'
compile 'io.reactivex.rxjava2:rxandroid:2.0.1'
compile 'io.reactivex.rxjava2:rxjava:2.1.0'
compile 'com.squareup.retrofit2:retrofit:2.3.0'
compile 'com.squareup.retrofit2:converter-gson:2.3.0'
compile 'com.squareup.picasso:picasso:2.5.2'
compile "android.arch.persistence.room:runtime:1.0.0-alpha9"
compile "android.arch.persistence.room:rxjava2:1.0.0-alpha9"
annotationProcessor "android.arch.persistence.room:compiler:1.0.0-alpha9"
compile 'com.google.android.gms:play-services-ads:+'
</pre>
</div>
<h3 style="color: red;">* Important!</h3>
<p>Enable&nbsp;<a href="https://developer.android.com/studio/build/multidex.html" target="_blank">Multidex</a>&nbsp;for your app.</p>

<ul class="collapsible" style="padding-left: 0; margin-left: 0;">
<li style="list-style-type: none !important;">
<div class="collapsible-header">Example Multidex</div>
<div class="collapsible-body">
<pre class="prettyprint">	
apply plugin: 'com.android.application'
apply plugin: 'me.tatarka.retrolambda'
android {
    compileSdkVersion 26
    buildToolsVersion "26.0.1"
    defaultConfig {
        applicationId "com.smartyads.testapplication"
        minSdkVersion 16
        targetSdkVersion 26
        versionCode 11
        versionName "1.0"
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
        <b>multiDexEnabled true</b>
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
        <b>compile 'com.android.support:multidex:1.0.1'</b>
        compile('com.smartyads:ad-container:0.4.6') {
            transitive = true
        }
    }
}
</pre>
</div>
</li>					    
</ul>
          
<div id="Setup-App-Permissions-optional">
<h2>Setup App Permissions (optional)</h2>
<p>Edit your Android manifest to include the following (optional but recommended) permissions:</p>

<pre class="prettyprint">    &lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smartyads.sampleapp"&gt;

    &lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Grants the SDK permission to access a more accurate location based on GPS --&gt;
    &lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Grants the SDK permission to access approximate location based on cell tower --&gt;

    &lt;!-- your app description --&gt;
&lt;/manifest&gt;
</pre>

<p>SmartyAds SDK already has the following normal permissions required by the SDK:</p>

<ul>
    <li>
        <pre class="prettyprint">   &lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;;</pre>
    </li>
    <li>
        <pre class="prettyprint">   &lt;uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/&gt;</pre>
    </li>
    <li>
        <pre class="prettyprint">   &lt;uses-permission android:name="android.permission.INTERNET" /&gt;</pre>
    </li>
</ul>

<ul class="collapsible" style="padding-left: 0; margin-left: 0;">
<li style="list-style-type: none !important;">
<div class="collapsible-header">Example AndroidManifest.xml</div>
<div class="collapsible-body">
<pre class="prettyprint">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.smartyads.testapplication"&gt;
    <b>&lt;uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/&gt;</b>
    <b>&lt;uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/&gt;</b>
    <b>&lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/&gt;[</b>
    <b>&lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/&gt;</b>
    &lt;!-- required for video ads --&gt;
    <b>&lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/&gt;</b>
    &lt;application
        <b>android:name="android.support.multidex.MultiDexApplication"</b> // for MultiDex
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
&lt;/manifest/&gt;
</pre>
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
<pre class="prettyprint"> &lt;integer name="distribution_type"&gt;{0|1}&lt;/integer&gt;</pre>
<p>Where:</p>
<ul>
    <li>0 - app is free</li>
    <li>1 - the app is a paid version</li>
</ul>
<p>Now, add the banner_placement_id to&nbsp;strings.xml</p>
<pre class="prettyprint"> &lt;string name="banner_placement_id"&gt;{your_banner_placement_id_here}&lt;/string&gt;</pre>

<h3 style="color: red;" id="Important">Important!</h3>
<p>Do not forget to replace the&nbsp;<b>your_banner_placement_id_here</b>&nbsp;with the placement ID from the Platform</p>
<pre class="prettyprint"> &lt;string name="banner_placement_id"&gt;{1234}&lt;/string&gt;
</pre>
</div>
                                
<div id="Initializing-SmartyAds-SDK">
<h2>Initializing SmartyAds SDK</h2>
<p>Call <b>com.smartyads.Ads#init(Context)</b> method as shown below:</p>
<p><b>Recommend</b> to invoke this initialization routine at least 10-15 seconds before you intend to load your first ad. </p>
<pre class="prettyprint">public class MainActivity extends AppCompatActivity {
        @Override 
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            Ads.init(getApplicationContext());
        }
}
</pre>
</div>
<div id="Gdpr-SmartyAds-SDK">
<h2>Setting GDPR (Requirement)</h2>
<p>To make your <a href="https://ssp.smartyads.com/help/gdpr">Android SDK GDPR</a> compliant please set one of the following options:</p>
<p>- SdkConfig.GDPRconsentflag(boolean flag) - set a new value for GDPR user consent. GDPR user consent is a boolean value, where true = user consent given &amp; false = user consent denied or no information provided.</p>
<p>- SdkConfig.getGdprConsentFlag() - get current GDPR value.</p>
<pre class="prettyprint">public class MainActivity extends AppCompatActivity {
        @Override 
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            SdkConfig.GDPRconsentflag(true);
            boolean currentGdprFlag = SdkConfig.getGdprConsentFlag();
        }
}
</pre>
</div>
          
<h2 id="Show-Banners">Show Banners</h2>
<p>You can configure your banner ad view using XML:</p>
<pre class="prettyprint"><code class="language-xml">&lt;?xml version="1.0" encoding="utf-8"?&gt;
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
        smartyads:refreshTime="20"/&gt;

&lt;/LinearLayout&gt;</code></pre>
<p>Where</p>
<ul>
  <li><code>smartyads:adContainerId="@string/banner_id"</code> - the <strong>placement ID</strong> you received</li>
  <li><code>smartyads:banner_width="300dp"</code> - placement width</li>
  <li><code>smartyads:banner_height="250dp"</code> - placement height</li>
  <li><code>smartyads:refreshTime="20"</code> - Optional. Time in seconds after which the banner will expire and will be reloaded automatically. By default 20 sec.</li>
</ul>
<p>Make sure that <code>xmlns:smartyads="http://schemas.android.com/apk/res-auto"</code> was added to your root layout</p>
<p>Finally, call <code>BannerContainer#loadAd()</code></p>
<pre class="prettyprint"><code class="language-java">BannerContainer bannerContainer = (BannerContainer) findViewById(R.id.banner_container);
bannerContainer.loadAd();</code></pre>

<p>There is an alternative method <code>BannerContainer#loadAd(BannerOnLoadListener)</code> that would be useful if you want to know whether the banner was loaded successfully or not.</p>
<pre class="prettyprint"> public class MainActivity extends AppCompatActivity {
    private Button showAdButton;
    private BannerContainer bannerContainer;
    private int bannerWidth  = 300; // dp
    private int bannerHeight = 250; // dp
    private int refreshTime  =  20; // sec
    private String placementId = getString(R.string.banner_placement_id);
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        bannerContainer = new BannerContainer(this, bannerWidth, bannerHeight, refreshTime, placementId);
        bannerContainer.loadAd(new BannerOnLoadListener() {
            @Override
            public void onSuccess() {
                Log.d("YOUR_TAG","Banner succesfully loaded");
            }
            @Override
            public void onFailure(Exception e) {
                Log.e("YOUR_TAG","Cannot load ad: " + e.getMessage());
            }
        });
     }
 }
</pre>

<h2 id="Interstitial">Show Interstitial</h2>
<p>To show interstitial you just need to initialize ad container and call InterstitialAdContainer#loadAd() method as shown in example below</p>
<pre class="prettyprint"><code class="language-java">public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        if(savedInstanceState == null){//activity first time showing condition
            new InterstitialAdContainer(this, getString(R.string.banner_id))
                    .interstitial.loadAd();//interstitial will be shown as soon as ad will be loaded
        }
    }
}</code></pre>
<p>where <strong>R.string.banner_id</strong> - your interstitial id(see <a href="#Important">#important</a>)
  <strong>Note:</strong></p>
<p>Also, you can use <code>InterstitialAdContainer#loadAd(BannerOnLoadListener)</code> method if you want to show interstitial manually at specific time.</p>
<pre class="prettyprint"><code class="language-java">public class MainActivity extends AppCompatActivity {
    private Button showAdButton;
    private InterstitialAdContainer interstitial;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        showAdButton = (Button) findViewById(R.id.show_ad);
        showAdButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if(interstitialContainer.isLoaded())
                    interstitialContainer.showAd();
            }
        });
        interstitial = new InterstitialAdContainer(this, getString(R.string.banner_id));
        interstitial.loadAd(new InterstitialListener() {
            @Override
            public void onSuccess() {
                Log.e("YOUR_TAG", "Ad loaded");
            }
            @Override
            public void onFailure(Exception e) {
                Log.e("YOUR_TAG", "Cannot load interstitial, reason: " + e.getMessage());
            }
            @Override
            public void closed() {
                Log.d("YOUR_TAG", "Interstitial closed");
            }
        });
    }
}</code></pre>

<h2 id="show-vast-video-ad">Show Vast(Video ad)</h2>
<p>Update your <code>AndroidManifest.xml</code> with new permission <code>WRITE_EXTERNAL_STORAGE</code></p>
<pre class="prettyprint"><code class="language-xml">&lt;?xml version="1.0" encoding="utf-8"?&gt;
&lt;manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.smartyads.sampleapp"&gt;

&lt;uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" /&gt; &lt;!-- Required. Allows an application to write to external storage. --&gt;

&lt;uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" /&gt;  &lt;!-- Optional. Grants the SDK permission to access a more accurate location based on GPS --&gt;
&lt;uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" /&gt; &lt;!-- Optional. Grants the SDK permission to access approximate location based on cell tower --&gt;

&lt;!-- your app description --&gt;
&lt;/manifest&gt;</code></pre>
<p>The usage of VideoContainer exactly the same as the usage of <a href="#show-interstitial">InterstitialAdContainer</a>):</p>
<pre class="prettyprint"><code class="language-java">public class MainActivity extends AppCompatActivity {
    private Button showAdButton;
    private VideoContainer videoContainer;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        showAdButton = (Button) findViewById(R.id.show_ad);
        showAdButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                if(videoContainer.isLoaded())
                    videoContainer.showAd();
            }
        });
        videoContainer = new VideoContainer(this, getString(R.string.video_container_id));
        videoContainer.loadAd(new InterstitialListener() {
            @Override
            public void onSuccess() {
                Log.e("YOUR_TAG", "Ad loaded");
            }
            @Override
            public void onFailure(Exception e) {
                Log.e("YOUR_TAG", "Cannot load interstitial, reason: " + e.getMessage());
            }
            @Override
            public void closed() {
                Log.d("YOUR_TAG", "Interstitial closed");
            }
        });
    }
}</code></pre>

<h2 id="Show-Native">Show Native</h2>
<p>To show native you just need to initialize ad container through <em>Builder</em> and call NativeAdContainer#loadAd(loadListener) method as shown in example below. You should give to a Builder all fields that you specified while creating native placement on <a href="http://ssp.smartyads.com/login"><strong>SmartyAds Supply Side Platform</strong></a>.</p>
<pre class="prettyprint"><code class="language-java">NativeAdContainer native = NativeAdContainer.Builder(getContext(),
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
    });</code></pre>
<p>where <strong>R.string.native_placement_id</strong> - your native placement id(see <a href="#important">#important</a>)</p>
          
<h2 id="Ads-caching-configuration">Ads caching configuration</h2>
<p>By default caching allowed for all containers(recommended option).
              If you want to disable ads caching use SdkConfig class as shown below:</p>
              
<pre class="prettyprint">    public class MainActivity extends AppCompatActivity {
        @Override 
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            SdkConfig.getConfigBuilder(base)
                            .setCacheEnabled(true)
                            .excludeCachingFor(
                                    getString(R.string.banner_placement_id)
                            ).apply();
            Ads.init(base);
        }
    }
</pre>
<p>To disable caching for separate containers use <em>SdkConfig.Builder#excludeCachingFor(Collection<string>)</string></em></p>
<p>To disable caching for all containers use <em>SdkConfig.Builder#setCacheEnabled(false)</em></p>

<h2 id="Adding-targeting-params">Adding targeting params</h2>
<p>Targeting params are data that are provided for the SDK that will improve ad targeting.
  The params are not required and can be provided if your application has such data.
  There are three targeting parameters types:</p>
<ul>
  <li>Gender: male, female, other - user gender</li>
  <li>Year of birth - year of a user birthday</li>
  <li>Keywords - user interests or intents</li>
</ul>
<p>Usage:</p>
<pre class="prettyprint"><code class="language-java">AdContainer adContainer = new InterstitialAdContainer(this, getString(R.string.banner_id));
...
UserKeywords userKeywords = new UserKeywords()
                .addKeywords("interest 1", "interest 2")
                .addKeywords(Collections.singletonList("interest 3"));

adContainer.addTargetingData(Gender.MALE)
        .addTargetingData(new YearOfBirth(1990))
        .addTargetingData(userKeywords);

...

adContainer.loadAd();
</code></pre>

<h2 id="Rendering-Problems-in-Android-Studio">Rendering Problems in Android Studio</h2>
<p>In case you got rendering problems(VerifyError) in Preview mode, add <code>-noverify</code> VM option to Android Studio:</p>
<ul>
  <li>Menu <em>Help</em> -&gt; <em>Edit Custom VM Options...</em></li>
  <li>Add <em>-noverify</em> key</li>
  <li>Restart Android Studio</li>
</ul>
<h3>Contact Us</h3>
<p>Repo maintainer: support@smartyads.com</p>
<p>Partnership, legal issues, other inquiries: publishers@smartyads.com</p>
<p><a href="https://smartyads.com">https://smartyads.com</a></p>