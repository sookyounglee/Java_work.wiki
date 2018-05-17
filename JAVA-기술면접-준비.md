### 1. class와 object
```
class: 소스 코드(설계도)
object(instance): class의 내용을 메모리에 생성한 것(제품)
                  object를 생성하기 위해서는 new 연산자를 사용함
                  new 자료형 - 동적 메모리 할당
```

### 2. Overloading VS Overriding
```
Overloading(오버로딩) -> 상속과 관련없다.
- 한 클래스에서 같은 이름의 method를 여러개 정의하는 것(method 중복)
- 매개변수의 타입이 다르거나 개수가 달라야 한다.
- 매개변수 순서가 달라야 한다.
* return type과 접근 제어자는 영향을 주지 않음.

Overriding(오버라이딩)
- 상속에서 나온 개념
- 상위 클래스(부모 클래스)의 method를 하위 클래스(자식 클래스)에서 상속
  받은 상태에서 본문 내용만 수정하는 것(method 재정의)
```
### 3. 접근제어자
```
- private
접근 관련 modifier 중에서 가장 권한 범위가 좋은 modifier로 자기 자신 클래스 내에서만 이용할 수 있는 멤버를 선언할 때 사용한다.

- (default)
접근 관련 modifier를 지정하지 않은 경우이다. 이는 동일 패키지에 속하는 클래스만 접근할 수 있는 멤버이다.

- protected
동일 패키지와 동일 패키지에 포함되지는 않지만 하위 클래스 관계에 있는 클래스도 접근할 수 있다.

- public
모든 클래스에 의해 접근할 수 있다.  즉, 접근 제약이 없다.
```
### 4. Servlet, JSP
```
Web Server
- Web Client(웹 브라우저)에게 컨텐츠를 제공하는 서버
- 정적인 HTML이나 jpeg, gif 같은 이미지를 HTTP 프로토콜을 통해
```