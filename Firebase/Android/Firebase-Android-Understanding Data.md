# Understanding Data

## It's a JSON TREE

All Firebase database data is stored as JSON objects. 

파이어베이스 데이터베이스는 모든 데이터를 JSON 객체로 저장한다.

There are no tables or records. 

테이블 또는 레코드가 없다.

When we add data to the JSON tree, it becomes a key in the existing JSON structure. 

JSON 트리에 데이터가 추가 될때, 기존 JSON 구조에서 키가 된다.

For example, if we added a child named widgets under users/mchen/, our data looks as follows:

예를 들어, child 의 이름으로 widgets 를 users/mchen/ 아래에 추가하면, 우리의 데이터는 다음과 같이 보이게 된다.

```json
{
  "users": {
    "mchen": {
      "friends": { "brinchen": true },
      "name": "Mary Chen",
      // our child node appears in the existing JSON tree
      "widgets": { "one": true, "three": true }
    },
    "brinchen": { ... },
    "hmadi": { ... }
  }
}
``` 

In Java this JSON tree is translated into one of several types of objects:

* String
* Boolean
* Long
* Double
* Map\<String, Object>
* List\<Object>

This list is recursive; the possible types for Object in the above list is given by the same list (that is, Object can be a Boolean, Long, Double, Map, or List). These types correspond to the types available in JSON.


## Creating a Firebase database Reference

To read and write database data, we first create a reference to the Firebase database. This data to be loaded is specified with a URL.

데이터베이스 에서 데이터를 읽고 쓰기 위하여, Firebase 의 레퍼런스를 생성한다.

```java
Firebase rootRef = new Firebase("https://docs-examples.firebaseio.com/web/data");
```

Creating a reference does not create a connection to the server or begin downloading data. 

레퍼런스를 생성하는 것은 서버와의 연결 또는 데이터를 다운로드 시작하는 것이 아니다.

Data is not fetched until a read or write operation is invoked. 

읽기 또는 쓰기 작업을 할때까지 데이터는 fetched 되지 않는다. 

Once it is retrieved, it stays cached locally until the last event listener is removed.

이 검색되면 마지막 이벤트 리스너가 제거 될 때까지, 이는 로컬 캐시 된 상태로 유지.

Firebase provides an application which displays a visual representation of the database data and provides tools for simple administrative tasks. 

파이어 베이스는 데이터베이스의 데이터를 시각적으로 표시하고 간단한 관리작업이 가능하게 하는 응용프로그램을 제공한다 

We refer to this as the app dashboard. 
앱 대시보드를 참조하자.

All the data in this guide is stored in the docs-examples Firebase database; a read-only version of the app dashboard can be viewed by going to the Firebase URL in a browser.

이 설명서에 있는 모든 데이터는 docs-examples 파이어베이스 데이터베이스에 저장된다; 앱 대시보드의 읽기전용 버전은  브라우저에서 파이어베이스 URL 로 볼 수 있다.

It's possible to directly access child nodes in the data as well. 

그것은 자식노드 데이터로 바로 접근이 가능하다.

For example, to point to Mary Chen's name, simply append users/mchen/name to the URL:

예를 들면 Mary Chen' 의 이름은 단지 users/mchen/name URL 로 가리킨다.

```java
Firebase rootRef = new Firebase("https://docs-examples.firebaseio.com/web/data/users/mchen/name");
```

We can achieve the same result from an existing parent reference by using the child() API call:
또 child() API 를 호출하여 동일한 결과를 얻을 수 있다.

```java
Firebase rootRef = new Firebase("https://docs-examples.firebaseio.com/web/data");
rootRef.child("users/mchen/name");
```

In a similar fashion, it's possible to drill down directly to the database data in the application Dashboard by simply adding the child path to the URL.

> Data Limits  
A child node's key cannot be longer than 768 bytes, nor deeper than 32 levels. It can include any unicode characters except for . $ # [ ] / and ASCII control characters 0-31 and 127.





