# 제네릭
### 불변성 (invariance)
- Double 은 Number를 상속하여 Double의 수퍼 클래스는 Number입니다.
- 하지만 some<Double>의 수퍼 클래스는 some<Number>가 아닙니다.
- 두개의 타입은 상속 관계이지만 , 제네릭 클래스는 상속관계가 아닌것을 불변성이라고 하고
- 코틀린의 제네릭의 모든 타입은 불변성 입니다.
### 공변성 (Convariance)
- 불변성의 반대는 공변성입니다.
- Number가 Double의 수퍼클래스 이면서, some<Number>가 some<Double> 수퍼클래스이면 이것을 공변성 이라고 합니다.
#### out 키워드
- out 키워드는 두개의 타입이 불변성일 경우 공변성으로 만들어 줍니다.
- some<Number>가 some<Double>의 수퍼 클래스가 되도록 합니다.

`class some<out T: Number>(val width: T, val height: T) {}`
`fun main(args: Array<String>) {`
 `val derivedClass = some<Double>(10.5, 20.5)`
 `val baseClass : some<Number> = derivedClass`
`}`

### 반공변성 (Contravaiance)
-공변성의 반대방향으로 만들어주는 키워드
-Number가 Double의 수퍼클래스일 때 some<Double>가 some<Number>의 수퍼클래스 라면 반공변성 이라고합니다.

### in 키워드
-in 키워드는 out 키워드는 반대
-in은 타입의 상위/하위 클래스 구조가 제네릭에서는 반대 방향의 상위/하위 클래스 구조를 갖는 것을 의마힙니다.


`class some<in T: Number>(val width: T, val height: T) {`
`}`

`fun main(args: Array<String>) {`
    `val baseClass = some<Number>(10.5, 20.5)`
    `val derivedClass : some<Double> = baseClass`
`}`

![](https://codechacha.com/static/5449be8233edc0148e7eb7567ae01e35/0cbdd/association.png)


# 탐색 (Navigation)

action 
- 시작지(fragment)에서 목적지(fragment)로 이동이 가능하다.
- directions 형태로 인자값으로 이동이 가능하며, nav_graph에 있는 action의 정의된 아이디 값으로 이동도 가능하다.

        <action
            android:id="@+id/action_view_pager_fragment_to_book_detail"
            app:destination="@+id/book_detail"
            app:enterAnim="@anim/slide_in_right"
            app:exitAnim="@anim/slide_out_left"
            app:popEnterAnim="@anim/slide_in_left"
            app:popExitAnim="@anim/slide_out_right"
            />


safeArgs 
- 액션을 통한 목적지로 이동시 데이터를 전달할 수 있다. 이 데이터를 해당 목적지(fragment에서 Arg로 받을 수 있다.)

xml
  
        android:id="@+id/book_detail"
        android:name="com.example.mygooglebook.detail.DetailFragment"
        tools:layout="@layout/fragment_book_detail">
        <argument
                android:name="title"
                app:argType="string"
            />


Koltin code

val arg : DetailFragmentArgs by navArgs()



deeplink : 
-중간 단계의 프래그먼트를 거치지 않고 목적지로 이동할때 유용하다. 이를테면 숏컷정도?...
- 명시적 딥링크, 암시적 딥링크로 나뉘고 명시적은 코드로 정의, 암시적은 xml에 정의한다.

 

# @Volatile
- 각각의 cpu가 task를 실행하는 동안 위의 어노테이션을 사용하지 않는 변수를 읽을 경우 각각의 cpu cache에 저장하게됨
- 위의 상황으로 각각의 캐쉬에 저장된 값이 서로다른 값을 가지고 있을 수 있음.
![](https://nesoy.github.io/assets/posts/20180609/2.png)

사용할 수 있는 상황
- 하나의 스래드가 해당 변수를 쓰고 여러 쓰래드가 해당값을 읽어 최신 값을 얻어올 경우 적합.


