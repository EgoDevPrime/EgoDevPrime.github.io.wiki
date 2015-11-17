# Installation & Setup

In this document, we'll guide you though adding the Firebase Java/Android SDK to your project.

이 문서는 Firebase 를 자바/안드로이드 SDK 에 추가하는 가이드이다.

## Create An Account

First sign up for a free account.

최초 무료게정으로 가입한다. 

A new Firebase app will be created for you with a unique URL ending in firebaseio.com. You'll use this URL to store and sync data.

새 Firebase 앱은 firebaseio.com 으로 끝나는 고유한 URL 을 생성할 것이다. 당신은 이 URL 을 이용하여 데이터를 저장하고 동기화한다.

Within the App Dashboard you can create, manage and delete Firebases. Clicking on a specific Firebase lets you view and modify your app's data in realtime. 

앱 대시보드 에서 Firebase 들을 생성, 관리, 삭제가 가능하다. 특정 파이어 베이스를 선택하면 앱의 데이터를 리얼타임으로 수정한다.

In your app dashboard, you can also set Security and Firebase Rules, manage your app's authentication, deploys, and view analytics.

앱 대시보드에서 또한 파이어베이스의 보안 룰을 설정하고, 앱의 인증정보를 관리하며, 배포하고, 분석 할수 있다.

## Install Firebase

To use Firebase in your Android application you can add a dependency to Gradle or Maven in your project or download the latest SDK.

안드로이드 어플리케이션에서 파이어베이스를 사용하기 위하여 Gradle 또는 Maven 에 의존성을 추가하여 최신 SDK 를 받을 수 있다.

With version 1.1, Firebase has different SDKs for Android and the JVM. This sections handles Firebase for Android. If you are developing on the JVM please add a dependency to firebase-client-jvm instead.

1.1 버전에서, Firebase 는 안드로이드 와 JVM 에서 다른 SDK 들을 가진다. 이 섹션은 안드로이드를 위한 Firebase 를 다룬다.

### Using Gradle or Maven
We publish builds of our Java SDK to the Maven central repository. To install the library inside Android Studio, you can simply declare it as dependency in your build.gradle file:

우리는 Maven central 저장소에 우리의 빌드를 배포한다. 안드로이드 스튜디오에서 라이브러리를 설치하기 위하여 간단하게 의존성을 정의한다.

```gradle
dependencies {
    compile 'com.firebase:firebase-client-android:2.4.0+'
}
```

If you are getting a build error complaining about duplicate files you can choose to exclude those files by adding the packagingOptions directive to your build.gradle file:

만일 빌드시 duplicate 파일 에러가 나온다면 패키징 옵션에 exclude 를 추가한다.

```gradle
android {
    ...
    packagingOptions {
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/LICENSE-FIREBASE.txt'
        exclude 'META-INF/NOTICE'
    }
}
```

If you use Maven to build your application, you can add the following dependency to your pom.xml:

메이븐 프로젝트에서는 pom.xml 에 다음을 추가한다.

```gradle
<dependency>
    <groupId>com.firebase</groupId>
    <artifactId>firebase-client-android</artifactId>
    <version>[2.4.0,)</version>
</dependency>
```

### Download and Install

You can grab the latest Firebase SDK for Android here:

[Download Firebase Android SDK](https://cdn.firebase.com/java/firebase-client-android-2.4.0.jar)

After downloading the JAR, place it on your application's classpath. Typically, this is in your libs folder. Depending on your IDE, you may need to explicitly add the library to your project as a dependency.

## Add Internet Permission

The Firebase library requires the android.permission.INTERNET permission to operate. Your app will not work unless you add this permission to your AndroidManifest.xml file:

파이어베이스 라이브러리는 **android.permission.INTERNET** 을 요구한다. 이 권한을 AndroidManifest.xml 에 추가하지 않는다면 동작하지 않게 된다.

```xml
<uses-permission android:name="android.permission.INTERNET" />
``` 

That's it! Now we're ready to start reading and writing data to the Firebase database, which we'll cover in the next parts of the guide.

이제 Firebase 데이터베이스에서 데이터를 읽고 쓸 준비가 되었다. 다음 파트에서 커버한다.

## Setup Firebase on Android

The Firebase library must be initialized once with an Android context. This must happen before any Firebase app reference is created or used. You can add the setup code to your Android Application's or Activity's onCreate method.

If your Android app has multiple activities, add this code to your Application Class. Otherwise add it in your main activity.

```java
@Override
public void onCreate() {
    super.onCreate();
    Firebase.setAndroidContext(this);
    // other setup code
}
```


