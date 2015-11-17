# User Authentication

Firebase makes authentication easy. It can integrate with your existing login server, or authenticate users with only client-side code. It has built-in functionality for email & password, and third-party providers such as Facebook, Twitter, GitHub, and Google.

<b style='color:#038CFF'>
파이어베이스는 인증을 쉽게 만들어준다. 그것은 기존의 서버 로그인과 통합을 가능하게 하고, 또는 유저의 인증을 단지 클라이언트 측면에서 가능하게 한다. 이메일 & 패스워드, 서드파티 프로바이더인 페이스북, 트위터, 깃허브, 구글을 위한 기능들이 내장되어 있다.
</b>

## Overview

Most applications need to know the identity of a user. Knowing a user's identity allows an app to provide a customized experience and grant them permissions to access their data. The process of proving a user's identity is called authentication. Firebase provides a full set of authentication options out-of-the-box.

<b style='color:#038CFF'>
대부분의 앱들은 유저의 아이디를 알 필요가 있다. 유저 아이디를 알게 되면 커스토마이즈된 겨험과 허용된 권한과 그들의 데이터를 앱에서 허용하게 된다.
유저 아이디를 얻는것은 인증 프로세스를 호출하게 된다. 파이어베이스는 인증 옵션으로 out-of-the-box 의 풀셋을 제공한다.
</b>


When a user authenticates to a Firebase app, three things happen:

<b style='color:#038CFF'>
파이어베이스 앱에서 유저 인증을 할때 다음 세가지 일이 일어난다.
</b>

* Information about the user is returned in callbacks on the client device. This allows you to customize your app's user experience for that specific user.
* The user information returned contains a uid (a unique ID), which is guaranteed to be distinct across all providers, and to never change for a specific authenticated user.
* The value of the auth variable in your app's Security and Firebase Rules becomes defined. This variable is null for unauthenticated users, but for authenticated users it is an object containing the user's unique (auth.uid) and potentially other data about the user. This allows you to securely control data access on a per-user basis.

<b style='color:#038CFF'>

* 유저와 관련된 정보는 클라이언트 장치의 컬백으로 리턴된다. 이것은 특정 유저에게 유저에게 맞춰진 유저 경험을 허용한다.
* 유저정보는 고유한 아이디인 uid 를 포함하여 리턴된다. 이것은 다른 프로바이더와 구별되는것이 보장되고 인증된 특정 유저에 대하여 변경되지 않는다.
* 이 값은 파이어베이스에 정해진 규칙에 의해 정의된다. 이 값은 인증되지 않은 유저에 경우 null 을 가지지만, 인증된 유저는 고유한 아이디와 유저에 관한 잠재적 정보를 포함한다. 이것은 유저마다 안전하게 데이터 접근 제어를 할수 있게 한다.
</b>


Firebase apps have built-in support for logging in with email & password, social login providers such as Facebook, Google, Twitter, and GitHub, and single-session anonymous login. Apps that use Firebase's built-in auth services can handle user login entirely with client-side code, saving you time and the headache of operating your own backend.

<b style='color:#038CFF'>
파이어베이스 앱은 eamil & password 와 페이스북, 구글, 트위터, 깃허브와 같은 소셜 로그인 제공자, 그리고 하나의 세션으로 하는 익명 로그인의 지원을 내장하고 있다.
앱은 파이어베이스의 내장된 서비스로 유저 로그인을 전체적으로 클라이언트 측면 코드로 처리할 수 있고, 시간을 절약하고 백엔드 운영의 고민들 줄일 수 있다.
</b>


If you have existing server-side authentication or single sign-on, you can also easily integrate it with Firebase. Download one of our helper libraries to generate authentication tokens on your own servers.

<b style='color:#038CFF'>
기존의 서버 측면 인증이나 SSO 를 가지고 있다면 또한 쉽게 파이어베이스와 통합하는것이 가능하다. 헬퍼 라이브러리를 다운받고 소유한 서버에서 인증 토큰을 받을수 있다.

</b>

> Login is now a core feature of Firebase clients. Simple Login has been deprecated and documentation for this client is now available on Github.

<b style='color:#038CFF'>

> 로그인은 파이어베이스클라이언트의 핵심 기능이다. Simple Login 은 디프리케이트 되었고 이 클라이언트를 위한 문서는 깃허브에서 가능하다.
</b>


## Setup an Authentication Provider

Here is a list of the providers that Firebase applications support. Select the one that fits your needs, and follow the provider-specific steps to set it up.

<b style='color:#038CFF'>
이것이 파이어베이서 어플리케이션이 제공하는 프로바이더에 목록이다. 필요한것을 선택하고 프로바이더에 해당하는 스텝으로 셋업한다. 
</b>

|Platform|Description|
|:--|:--|
|Custom|Generate your own login tokens. Use this to integrate with existing authentication systems. You can also use this to authenticate server-side workers.|
|Email & Password|Let Firebase manage passwords for you. Register and authenticate users by email & password.| 
|Anonymous|Build user-centric functionality without requiring users to share their personal information. Anonymous authentication generates a unique identifier for each user that lasts as long as their session.|
|Facebook|Authenticate users with Facebook by writing only client-side code.|
|Twitter|Authenticate users with Twitter by writing only client-side code.|
|GitHub|Authenticate users with GitHub by writing only client-side code.|
|Google|Authenticate users with Google by writing only client-side code.|

<b style='color:#038CFF'>

|Platform|Description|
|:--|:--|
|Custom|로그인 토큰을 생성한다. 이것을 사용하여 기존 인증 시스템과 통합한다. 또한 이것을 이용하서 서버 측면 워커들과 인증을 위해 이것을 사용한다. |
|Email & Password|파이어베이스는 비밀번호 관리를 할 수 있다. 유저를 이메일과 비밀번호로 등록하고 인증한다.|
|Anonymous|유저의 개인정보를 공유할 필요가 없는 경우 구성한다. 익명 이증은 각 유저에 대해 고유 식별자를 생성한다.|
|Facebook|페이스북과 함께하는 유저 인증은 오직 클라이언트 측면 코드만을 사용한다.|
|Twitter|트위터와 함께하는 인증은 오직 클라이언트 측면 코드만을 사용한다.|
|Github|깃허브와 함께하는 인증은 오직 클라이언트 측면 코드만을 사용한다.|
|Google|구글과 함께하는 인증은 오직 클라이언트 측면 코드만을 사용한다.|

</b>


## Enabling Providers

Next, you need to enable the provider for your Firebase app.

<b style='color:#038CFF'>
다음은  파이어베이스 앱을 위해 프로바이더를 활성화 시킬 필요가 있다
</b>

1. Go to the Account Dashboard.
2. Select your Firebase app.
3. Choose the Login & Auth tab.
4. Find the Authentication Providers section.
5. Select a tab for a provider and enable authentication.
6. If you're using a social login provider, like Facebook, copy your client ID and secret into the form.

<b style='color:#038CFF'>

1. 어카운트 대시보드로 간다.
2. 파이어베이스 앱을 선택한다.
3. 로그인과 인증 탭을 선택한다.
4. 인증 프로바이더 섹션을 찾는다.
5. 프로바이더 탭을 선택해 활성화한다.
6. 페이스북과 같은 소셜 로그인 프로바이더를 사용한다면 클라이언트 아이디를 secret 폼에 복사한다.

</b>

The Firebase app is all set up for your provider. It's time to code.

<b style='color:#038CFF'>

파이어베이스 앱은 프로바이더 제공자를 위한 모든 셋업이다. 코드를 위한 시간이다. 
</b>

## Monitoring Authentication

To listen for changes in the authentication state, add an AuthStateListener.

<b style='color:#038CFF'>
인증 상태의 변화를 리슨하기 위하여 AuthStateListener 를 추가한다.
</b>

```java
Firebase ref = new Firebase("https://<YOUR-FIREBASE-APP>.firebaseio.com");
ref.addAuthStateListener(new Firebase.AuthStateListener() {
    @Override
    public void onAuthStateChanged(AuthData authData) {
        if (authData != null) {
            // user is logged in
        } else {
            // user is not logged in
        }
    }
});
```

You can also check the user's authentication state by calling the synchronous getAuth() function:

<b style='color:#038CFF'>
또한 유저의 getAuth() 함수를 호출하여 인증상태를 체크 가능하다.
</b>


```java
AuthData authData = ref.getAuth();
if (authData != null) {
  // user authenticated
} else {
  // no user authenticated
}
```

To stop listening to authentication state changes, you can use removeAuthEventListener().

인증 상태를 리스닝하는것을 멈추기 위하여 removeAuthEventListener() 함수를 사용할수 있다.

```json
ref.removeAuthStateListener(authStateListener);
```

## Logging Users In

The code to authenticate a user varies by provider, but they all have a similar signature. They all accept an implementation of Firebase.AuthResultHandler. Use its callbacks to handle errors and process the results of a successful login.

<b style='color:#038CFF'>

사용자 인증 코드는 제공자에 따라 다르지만 유사한 점을 가진다. 그것들은 모두 Firebase.AuthResultHandler 를 구현하고 있다. 이 핸들러는 에러, 프로세스, 성공적으로 로그인한 결과를 컬백받는다.

</b>

```java
Firebase ref = new Firebase("https://<YOUR-FIREBASE-APP>.firebaseio.com");

// Create a handler to handle the result of the authentication
Firebase.AuthResultHandler authResultHandler = new Firebase.AuthResultHandler() {
    @Override
    public void onAuthenticated(AuthData authData) {
        // Authenticated successfully with payload authData
    }

    @Override
    public void onAuthenticationError(FirebaseError firebaseError) {
        // Authenticated failed with error firebaseError
    }
};

// Authenticate users with a custom Firebase token
ref.authWithCustomToken("<token>", authResultHandler);

// Alternatively, authenticate users anonymously
ref.authAnonymously(authResultHandler);

// Or with an email/password combination
ref.authWithPassword("jenny@example.com", "correcthorsebatterystaple", authResultHandler);

// Or via popular OAuth providers ("facebook", "github", "google", or "twitter")
ref.authWithOAuthToken("<provider>", "<oauth-token>", authResultHandler);
```

Tokens issued to the authenticated users are valid for 24 hours by default. You can change this from the Login & Auth tab on your App Dashboard.

<b style='color:#038CFF'>

인증된 사용자에게 발급되는 토큰은 기본적으로 24시간 유효하다. 앱 대시보드 Login & Auth 탭에서 이 인증시간을 변경 가능하다. 

</b>

## Logging Users Out

Calling unauth() invalidates your user's token, and logs them out of your app:

<b style='color:#038CFF'>
unauth() 함수는 유저의 토큰을 무효화하고 유저를 로그아웃 시킨다.
</b>

```java
ref.unauth();
```

## Storing User Data

Internally, Firebase generates JWT[^1] auth tokens and creates authenticated sessions by calling authWithOAuthToken() with those tokens. Each user is assigned a uid (a unique ID), which is guaranteed to be distinct across all providers, and to never change for a specific authenticated user.

<b style='color:#038CFF'>
내부적으로 파이어베이스는 JWT 인증 토큰을 생성하고 토큰을 파라미터로 authWithOAuthToken() 함수를 호출하여 인증된 세션을 생성한다. 각 유저는 프로바이더마다 다른 uid 가 보장되고 특정 유저의 권한이 변경되지 않도록 한다. 
</b>

When you authenticate a user, no profile or user state is stored in your Firebase database. If you would like this data to be persisted into the database you must do so explicitly. The AuthResultHandler will return an AuthData object. This AuthData object contains unique information about the logged in user.

<b style='color:#038CFF'>
유저 인증을 할때 어떤 사용자 정보도 파이어베이스 데이터베이스에 저장되지 않는다. 유저 정보를 저장하는 것을 원한다면 명시적으로 수행해야한다. AuthResultHandler 는 AuthData 객체를 리턴한다. AuthData 객체는 유니크한 로그인된 유저에 정보를 포함하고 있다.
</b>

In the code sample below, we authenticate the user, and then store user data in the path https://<YOUR-FIREBASE-APP>.firebaseio.com/users/<uid>, where users/ is any arbitrary path to store user data, and <uid> represents the unique id obtained from the authentication data. 

<b style='color:#038CFF'>
아래의 코드 샘플에서, 우리는 유저를 인증하고 유저 데이터를 https://<YOUR-FIREBASE-APP>.firebaseio.com/users/<uid> 에 저장하고, URL 에서 users/ 는 저장된 유저 데이터를 나타내고, uid 는 인증 데이터로부터 얻은 고유한 아이디를 나타낸다.
</b>

```java
final Firebase ref = new Firebase("https://<YOUR-FIREBASE-APP>.firebaseio.com");

ref.authWithPassword("jenny@example.com", "correcthorsebatterystaple",
    new Firebase.AuthResultHandler() {

    @Override
    public void onAuthenticated(AuthData authData) {
        // Authentication just completed successfully :)
        Map<String, String> map = new HashMap<String, String>();
        map.put("provider", authData.getProvider());
        if(authData.getProviderData().containsKey("displayName")) {
            map.put("displayName", authData.getProviderData().get("displayName").toString());
        }

        ref.child("users").child(authData.getUid()).setValue(map);
    }

    @Override
    public void onAuthenticationError(FirebaseError error) {
        // Something went wrong :(
    }
});
```

A users node will be created in your database that looks something like this:

<b style='color:#038CFF'>
users 노드는 데이터베이스에서 다음과 같이 생성된다.
</b>

```json
{
  "users": {
    "6d914336-d254-4fdb-8520-68b740e047e4": {
      "displayName": "alanisawesome",
      "provider": "password"
    },
    "002a448c-30c0-4b87-a16b-f70dfebe3386": {
      "displayName": "gracehop",
      "provider": "password"
    }
  }
}
```

Since the user's uid property is unique, it is the recommended key for storing users.

<b style='color:#038CFF'>
유저의 uid 는 고유하므로 유저를 저장하는 키로 권장한다.
</b>

## Handling Errors

When your app calls an authentication method, you pass it an implementation of AuthResultHandler. Its onAuthenticationError() method is called if there are any errors during the authentication process.

<b style='color:#038CFF'>
앱에서 인증 메소드를 호출할때 AuthResultHandler 를 구현한 메소드로 전달된다.  onAuthenticationError() 메소드는 인증과정에서 에러가 발생하는 경우 호출된다. 
</b>


In some cases you may want to explicitly check for specific errors to notify your user, or prompt them to login again. For example, if you're using email & password authentication, you would want to check for an invalid email or password:

<b style='color:#038CFF'>
일부 케이스에서 유저에게 에러를 알러거나 로그인을 재시도하기 위하여 명시적으로 체크를 원할수 있다. 예를 들면 email & password 인증을 사용할때 이메일 또는 비밀번호가 잘못되었는지 체크하는 것을 원할 수 있다.
</b>

```java
Firebase ref = new Firebase("https://<YOUR-FIREBASE-APP>.firebaseio.com");
ref.authWithPassword("jenny@example.com", "correcthorsebatterystaple",
    new Firebase.AuthResultHandler() {
    @Override
    public void onAuthenticated(AuthData authData) { /* ... */ }

    @Override
    public void onAuthenticationError(FirebaseError error) {
        // Something went wrong :(
        switch (error.getCode()) {
            case FirebaseError.USER_DOES_NOT_EXIST:
                // handle a non existing user
                break;
            case FirebaseError.INVALID_PASSWORD:
                // handle an invalid password
                break;
            default:
                // handle other errors
                break;
        }
    }
});
```

## Full Error Listing

|Error Code|Description|
|:--|:--|
|AUTHENTICATION_PROVIDER_DISABLED|The requested authentication provider is disabled for this Firebase app. It can be enabled by going into the Login & Auth tab in your app dashboard.|
|EMAIL_TAKEN|The new user account cannot be created because the specified email address is already in use.|
|INVALID_AUTH_ARGUMENTS|The specified credentials are malformed or incomplete. Please refer to the error message, error details, and Firebase documentation for the required arguments for authenticating with this provider.|
|INVALID_CONFIGURATION|The requested authentication provider is misconfigured, and the request cannot complete. Please confirm application configuration.|
|INVALID_CREDENTIALS|The specified authentication credentials are invalid. This may occur when credentials are malformed or expired.|
|INVALID_EMAIL|The specified email is not a valid email.|
|INVALID_ORIGIN|A security error occurred while processing the authentication request. The web origin for the request is not in your list of approved request origins. To approve this origin, visit the `Authentication` tab in your App Dashboard.|
|INVALID_PASSWORD|The specified user account password is incorrect.|
|INVALID_PROVIDER|The requested authentication provider does not exist. Please consult the Firebase Authentication documentation for a list of supported providers.|
|INVALID_TOKEN|The specified authentication token is invalid. This can occur when the token is malformed, expired, or the secret that was used to generate it has been revoked.|
|NETWORK_ERROR|An error occurred while attempting to contact the authentication server.|
|PREEMPTED|The current request was aborted by a new, incoming authentication request.|
|PROVIDER_ERROR|A third-party provider error occurred. Please refer to the error message and error details for more information.|
|UNKNOWN_ERROR|An unknown error occurred. Please refer to the error message and error details for more information.|
|USER_DENIED_AUTH|The user did not authorize the application. This error can occur when the user has cancelled an OAuth authentication request.|
|USER_DOES_NOT_EXIST|The specified user account does not exist.|


<b style='color:#038CFF'>


|Error Code|Description|
|:--|:--|
|AUTHENTICATIONPROVIDERDISABLED|요청한 인증 프로바이더가 파이어베이스에서 disable 된 경우. 앱 대시보드에 Login & Auth 탭에서 활성이가능하다.|
|EMAIL_TAKEN|새로운 유저를 생성할때 이미 사용하고 있는 이메일 주소여서 생성할 수 없음을 나타낸다.|
|INVALIDAUTHARGUMENTS|특정 credentials 가 잘못된 데이터거나 사용할수 업슨ㄴ 경우이다. 에러메세지를 참고하여 에러 상세정보와 파이어베이스 문서에서 프로바이더가 요구하는 아규멘트를 참고한다.|
|INVALID_CONFIGURATION|요청된 인증 프로바이더 설정이 되지 않고, 요청이 완료되지 않은 것. 어플리케이션 설정을 확인하라.|
|INVALID_CREDENTIALS|특정 인증 credential 이 잘못된 경우. 이것은 아마도 credential 이 잘못되거나 만료된 때이다.|
|INVALID_EMAIL|잘못된 이메일.|
|INVALID_ORIGIN|인증 요청 과정에서 발생하는 에러. 허용된 웹주소 리스트에 없는 경우. Authentication 탭에서 확인 |
|INVALID_PASSWORD|잘못된 비밀번호|
|INVALID_TOKEN|잘못된 토큰. 만료되거나 잘못된 형식, 또는 거부 당한 경우.|
|NETWORK_ERROR|인증서버와 접속 실패|
|PREEMPTED|현재 요청이 새요청에 의해 취소되고 인증 요청을 한경우|
|UNKNOWN_ERROR|알 수 없는 에러 발생. 상세 메세지로 더 많은 정보를 참조.|
|USERDENIEDAUTH|유저가 어플리케이션에서 인증을 하지 않은경우. 이 에러는 OAuth 인증요청이 취소되는 경우에 발생할 수 있다.|
|USERDOESNOT_EXIST|유저가 존재하지 않는 경우|

</b>



[^1]: JWT: JSON Web Token. 












