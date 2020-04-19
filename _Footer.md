## # 탐색 (Navigation)

action : 시작지(fragment)에서 목적지(fragment)로 이동이 가능하다.
       - directions 형태로 인자값으로 이동이 가능하며, nav_graph에 있는 action의 정의된 아이디 값으로 이동도 가능하다.

        <action
            android:id="@+id/action_view_pager_fragment_to_book_detail"
            app:destination="@+id/book_detail"
            app:enterAnim="@anim/slide_in_right"
            app:exitAnim="@anim/slide_out_left"
            app:popEnterAnim="@anim/slide_in_left"
            app:popExitAnim="@anim/slide_out_right"
            />


safeArgs : 액션을 통한 목적지로 이동시 데이터를 전달할 수 있다. 이 데이터를 해당 목적지(fragment에서 Arg로 받을 수 있다.)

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



deeplink : 중간 단계의 프래그먼트를 거치지 않고 목적지로 이동할때 유용하다. 이를테면 숏컷정도?...
       - 명시적 딥링크, 암시적 딥링크로 나뉘고 명시적은 코드로 정의, 암시적은 xml에 정의한다.

 

## # @Volatile
- 각각의 cpu가 task를 실행하는 동안 위의 어노테이션을 사용하지 않는 변수를 읽을 경우 각각의 cpu cache에 저장하게됨
- 위의 상황으로 각각의 캐쉬에 저장된 값이 서로다른 값을 가지고 있을 수 있음.
![](https://nesoy.github.io/assets/posts/20180609/2.png)

# 사용할 수 있는 상황
- 하나의 스래드가 해당 변수를 쓰고 여러 쓰래드가 해당값을 읽어 최신 값을 얻어올 경우 적합.


