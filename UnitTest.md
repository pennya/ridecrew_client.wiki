## Espresso setup
- build.gradle에 아래 코드 추가
```
androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.2'
androidTestImplementation 'com.android.support.test:runner:1.0.2'
androidTestImplementation 'com.android.support.test:rules:1.0.2'
```
`android.defaultConfig` 에 
```
testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
```

## ActivityTestRule
`ActivityTestRule` 와 `ServiceTestRule` 를 사용하여 `ActivityInstrumentationTestCase2` 와 `ServiceTestCase` 를 더이상 사용하지 않습니다.    
[JUnit4 rules with Android Test 참고](https://developer.android.com/training/testing/junit-rules)

## JUnit + Espresso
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