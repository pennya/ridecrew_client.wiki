## Espresso setup
- build.gradle에 아래 코드 추가
```
androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
androidTestImplementation 'com.android.support.test:runner:1.0.2'
androidTestImplementation 'com.android.support.test:rules:1.0.2'
```
`android.defaultConfig` 에 아래 코드 추가
```
testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
```

## Espresso 기초
- [Espresso google doc](https://developer.android.com/training/testing/espresso/)
- UI thread에서 직접 `getView()` 와 `getCurrentActivity()` 를 사용하지 않고 `ViewAction` 와 `ViewAssertion` 의 서브클래스를 구현하여 안전하게 뷰를 조작합니다.
- Espresso 의 메인 컴포넌트
  - Espresso - `onView()`, `onData()` 를 통해 뷰와 상호작용하는 진입점
  - ViewMatchers - `Matcher<? super View>` 로 뷰 계층 구조 내에서 뷰를 찾습니다
  - ViewActions - `perform()` 메서드에 전달할 수 있는 `ViewAction` 객체의 collection 입니다.
  - ViewAssertions - `check()` 메서드에 전달할 수 있는 `ViewAssertion` 객체의 collection 입니다. 선택된 뷰의 상태를 표시합니다.
- `ApdaterView`는 `Adapter`로부터 동적으로 데이터를 로드하는 특별한 위젯입니다. `AdapterView`를 활용할 때는 `onData()`를 사용해야 합니다.

## ActivityTestRule
`ActivityTestRule` 와 `ServiceTestRule` 를 사용하여 `ActivityInstrumentationTestCase2` 와 `ServiceTestCase` 를 더이상 사용하지 않습니다.    
[JUnit4 rules with Android Test 참고](https://developer.android.com/training/testing/junit-rules)

## JUnit + Espresso

### Login
```java
@RunWith(AndroidJUnit4.class)
@LargeTest
public class LoginEspressoTest {
    @Rule
    public ActivityTestRule<LoginActivity> mLoginRule = new ActivityTestRule(LoginActivity.class);

    @Test
    public void viewTest() throws Exception{
        // 로그인 버튼 화면에 보이는지
        onView(withId(R.id.btn_activitiy_login_submit))
                .check(matches(isDisplayed()));

        // 로그인 수행
        onView(withId(R.id.edt_activity_login_email))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("rlawlgns2@naver.com")
                ).check(matches(withText("rlawlgns2@naver.com")));
        onView(withId(R.id.edt_activity_login_pwd))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("1")
                ).check(matches(withText("1")));
        
        onView(withId(R.id.btn_activitiy_login_submit))
                .perform(ViewActions.click());
    }

}
```
- `TextInputLayout` 안에 `EditText` 가 들어있어서 `click()` 를 수행한 후 `typeText("text")` 를 수행합니다.

### SignUp
```java
@RunWith(AndroidJUnit4.class)
@LargeTest
public class SignUpEspressoTest {

    @Rule
    public ActivityTestRule<SignUpActivity> activity = new ActivityTestRule(SignUpActivity.class);

    @Test
    public void viewTest() throws Exception {
        String[] array = activity.getActivity().getResources()
                .getStringArray(R.array.sex);

        Espresso.onView(withId(R.id.spinner_activity_sign_up_sex))
                .perform(ViewActions.click());

        Espresso.onData(is(array[0]))
                .perform(ViewActions.click());

        Espresso.onData(is(array[0]))
                .check(matches(withText("남자")));

        Espresso.onView(withId(R.id.edt_activity_sign_up_nickname))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("KIM"),
                        closeSoftKeyboard()
                );

        Espresso.onView(withId(R.id.edt_activity_sign_up_email))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("r011@naver.com"),
                        closeSoftKeyboard()
                );

        Espresso.onView(withId(R.id.edt_activity_sign_up_password))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("1"),
                        closeSoftKeyboard()
                );

        Espresso.onView(withId(R.id.edt_activity_sign_up_password_check))
                .perform(
                        ViewActions.click(),
                        ViewActions.typeText("1"),
                        closeSoftKeyboard()
                );

        Espresso.onView(withId(R.id.btn_activity_sign_up_submit))
                .perform(ViewActions.click());

    }

}
```
- EditText에서 `perform()` 은 focus를 잡기위해 click를 실행하고, text를 입력해준 뒤, 소프트웨어 키보드를 내려준다.