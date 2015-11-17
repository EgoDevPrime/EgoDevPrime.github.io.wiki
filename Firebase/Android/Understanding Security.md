# Understanding Security
Firebase provides a full set of tools for managing the security of your app. These tools make it easy to authenticate your users, enforce user permissions, and validate inputs.

<b style='color:#3385ff'>
파이어베이스는 앱에서 보안을 관리하기 위한 풀 셋 을 제공한다. 이 툴들은 쉽게 유저를 인증하고 유저 권한을 강화하고, 입력의 유효성 검사를 할수 있게 한다.
</b>

## Overview

Security is a really big topic, and it's very important. 

<b style='color:#3385ff'>
보안은 실제로 큰 주제이며 매우 중요하다.
</b>

Traditionally, it has been one of the most difficult parts of app development. 
<b style='color:#3385ff'>
전통적으로 이것은 어플리케이션 개발중 어려운 부분중 하나였다.
</b>

Firebase makes it a whole lot easier to secure your app. We take care of some parts entirely, like managing your users' passwords. 
Where we can't handle something completely, we simplify. 

<b style='color:#3385ff'>
파이어베이스는 쉽게 앱을 보호할 수 있게 만든다. 유저의 암호와 같은 부분들은 완전하게 보호한다. 반면 전체를 처리 할수 없는 것들은 다루지 않고, 심플하게 한다.
</b>

For example, we provide a declarative language for securing your data.

<b style='color:#3385ff'>
예를 들면, 우리는 데이터를 보호하기 위해 선언적 언어를 제공한다.
</b>

This page describes how to build secure apps on Firebase. 

<b style='color:#3385ff'>
이 페이지는 어떻게 파이어베이스 에서 앱의 보안을 구축하는지 설명한다.
</b>

Firebase apps run more client-side code than those with many other technology stacks. 

<b style='color:#3385ff'>
파이어베이스 앱은 다른 기술스택 보다 클라이언트 사이트 코드로 실행된다.
</b>

Therefore, the way we approach security may be a bit different than you're used to.

<b style='color:#3385ff'>
따라서 파이어베이스의 보안접근 방법은 기존 사용했던 다른것들과 조금 다를 수 있다.
</b>

## Authentication

User identity is an important security concept. Different users have different data, and sometimes they have different capabilities. 

<b style='color:#3385ff'>
유저 식별은 중요한 보안 컨셉이다. 다른 유저들은 서로 다른 데이터를 가지고, 때로는 다른 용량을 지니고 있다.
</b>

For example, in a chat program, each message is associated with the user that created it. 

<b style='color:#3385ff'>
예를 들면, 채팅 프로그램에서 각 메세지는 메세지를 생성한 유저와 연관되어져 있다.
</b>
Users may also be able to delete their own messages, but not messages posted by other users. 

<b style='color:#3385ff'>
예를 들면, 채팅 프로그램에서 각 메세지는 메세지를 생성한 유저와 연관되어져 있다.
</b>
The first step in securing your app is often identifying your users. This process is called authentication.

<b style='color:#3385ff'>
앱 보안에서 첫번째 단계에서는 종종 유저를 식별한다. 이를 인증이라고 한다.
</b>

Firebase provides tools for making authentication easy:

<b style='color:#3385ff'>
파이어베이스는 인증을 쉽게 만드는 툴을 제공한다.
</b>

* Integrations with Facebook, GitHub, Google, and Twitter authentication providers
* Email & password login, and account management
* Single-session anonymous login
* Custom login tokens, for integrating with your own authentication server or SSO

<b style='color:#3385ff'>

* Facebook, GitHub, Google, 그리고 트위터와 같은 인증 프로바이더
* Email & Password 로그인, 그리고 관리
* 싱글 세션의 익명 로그인
* 사용자 정의 로그인 토큰, 소유한 인증서버 또는 SSO 와의 통합 
</b>

The next section of this guide, User Authentication, explains how to implement authentication.

<b style='color:#3385ff'>
가이드의 다음 섹션인 User Authentication 에서 어떻게 인증을 구현하는지 설명한다.
</b>

## Authorization

Identifying your user is only part of security. Once you know who they are, you need a way to control their access to data in your Firebase database.

<b style='color:#3385ff'>
사용자를 확인하는 것은 보안의 한부분이다. 사용자 확인이 되면 사용자의 데이터를 Firebase 에서 접근하고 제어할 방법이 필요하다.
</b>

Firebase has a declarative language for specifying rules that live on the Firebase servers and determine the security of your app. You can edit them by selecting a Firebase app in your Account Dashboard and viewing the Security & Rules tab.

<b style='color:#3385ff'>
파이어 베이스는 앱의 보안을 결정하는 룰을 위한 선언적 언어를 가지고 있다. 어카운트 대쉬보드에서 파이어베이스 앱을 선택하고 Security & Rules 탭에서 편집이 가능하다.
</b>

These Security and Firebase Rules allow you to control access to each part of your database. Rules applied to a node in your database cascade to all of its children.

<b style='color:#3385ff'>
이 보안과 파이어베이스 룰은 데이터베이스의 각부분에 대한 접근을 제어한다. 룰들은 데이터베이스의 노드와 자식 노드에 함께 적용된다. 
</b>

```json
{
  "rules": {
    "foo": {
      ".read": true,
      ".write": false
    }
  }
}
```

This example allows anyone to read /foo/ and its children, but prevents anyone from writing to it.

<b style='color:#3385ff'>
이 예제는 모든 사용자가 /foo/ 노드와 그 자식노드에 read 를 허용하였지만 모든 유저에 대해 write 권한은 금지하였다.
</b>

The Security and Firebase Rules include a number of built-in variables and functions. You can use these variables and functions to build expressive rules. These variables and functions give your rules power and flexibility. They allow you to refer to other paths, server-side timestamps, and more.

<b style='color:#3385ff'>
파이어베이스 룰은 상수와 내장된 변수 그리고 함수를 포함한다. 이 변수들과 함수를 사용하여 구축도 가능하다. 이 변수들은 보안 룰을 유연하고 강력하게 해준다. 그것들은 다른 경로, 서버단의 타임스탬프 또는 다른것들도 참조 할수 있도록 한다.
</b>

The most important built-in variable is auth. This variable is populated after your user authenticates. It contains data about them and auth.uid, a unique, alphanumeric identifier that works across providers. The auth variable is the foundation of many rules.

<b style='color:#3385ff'>
빌트인 된 변수중 가장 중요한 건 auth 이다. 이 변수는 유저인증후 값을 가지게 된다. 이것은 auth.uid 데이터와 고유한 숫자 외부 프로바이더에서 작동하는 식별자에 대한 데이터를 가진다. auth 변수는 많은 룰들의 기초이다.
</b>

```json
{
  "rules": {
    "users": {
      "$user_id": {
        ".write": "$user_id === auth.uid"
      }
    }
  }
}
```

This rule grants a user write access on /users/<auth.uid>/ to the user whose unique ID matches the dynamic path, $user_id.

<b style='color:#3385ff'>
이 룰은 유저에 대한 쓰기 권한을  /users/<auth.uid> 같은 동적 경로에 포함된 $user_id 와 auth.uid 를 매치하여 허용하는 룰이다.
</b>

## Data Validation

Every Firebase application includes a schema-less database. This makes it easy to change things as you develop, but once your app is ready to distribute, it's important for data to stay consistent. The rules language includes a .validate rule. Use it to specify declarative validation rules just like .read and .write rules. The only difference is that validation rules do not cascade.

<b style='color:#3385ff'>
모든 파이어페이브 어플리케이션은 스키마가 없는 데이터베이스를 포함한다. 이것은 개발에서 변경을 보다 쉽게 하지만, 앱을 배포할 준비가 되었다면 데이터의 일관성을 유지하는 것이 중요하다. 룰 랭귀지는은 .validate 룰을 포함한다. 이것은 마치 .read, .write 처럼 특정 노드에서 검사 규칙을 지정하는데 사용한다. 한가지 다른점은 validation 룰은 자식 노드에 cascade 적용되지 않는다는 점이다.
</b>

```json
{
  "rules": {
    "foo": {
      ".validate": "newData.isString() && newData.val().length < 100"
    }
  }
}
```

This rule enforces that data written to /foo/ must be a string less than 100 characters

<b style='color:#3385ff'>
이 룰은 /foo/ 데이터에 데하여 문자열이 100자 미만인 경우에만 쓰기를 허용한다.
</b>

Validation rules have access to all of the same built-in functions and variables as .read and .write rules. You can use these to create validation rules that are aware of data elsewhere in your database, your user's identity, server time, and much more.

<b style='color:#3385ff'>
유효성 검사 룰은 .read .write 처럼 내장된 함수와 변수에 모두 접근이 가능하다. 유효성 검사룰을 내장 변수 함수를 이용하여 만들수 있다. 알고 있는 데이터 데이터베이스의 데이터, 유저 인증정보, 서버 시간, 그외에 것들로
</b>

```json
{
  "rules": {
    "user": {
      ".validate": "auth != null && newData.val() === auth.uid"
    }
  }
}
```
This rule enforces that only the currently logged in user's unique ID is written to /user/.

<b style='color:#3385ff'>
이 룰은 현재 로그인된 유저에게만 접근을 허용한다.
</b>

If a data validation rule is violated, the Firebase client rolls back the change and notifies your app through a callback.

<b style='color:#3385ff'>
데이터 유효성검사에서 실패하면 파이어베이스 클라이언트는 변경점을 롤백하고 컬백을 통해 앱에 알리게 된다. 
</b>

Validation rules are not meant to completely replace data validation code in your app. You must still validate input for best performance, and to provide the best experience when your users are offline.

<b style='color:#3385ff'>
유효성 검사 룰은 코드에서 사용하는 유효성 검사룰을 완전히 대체하지는 않는다. 반드시 입력전에 검사를 하는것이 가장 효율적이며 유저가 오프라인일 때 최고의 경험을 제공할 수 있다.
</b>

## Learning More

At this point you should have a rough idea of how to build secure apps on Firebase.

<b style='color:#3385ff'>
여기서는 앱의 보안을 파이어베이스에서 어떻게 구축하는지 러프하게 살펴보았다.
</b>

The Security and Firebase Rules are a powerful and flexible way to control access in your app. This guide covered a small set of their broad capabilities. The security guide covers them in greater detail. The guide includes all of the built-in functions, variables, and features. It also includes examples to put them into context.

You can continue working through this guide without writing comprehensive rules for your app, but it's absolutely critical that you write them before launching your app. It's also a good idea to have a plan for security before getting too far along building your app. You may need to restructure your data slightly to accommodate effective rules.
