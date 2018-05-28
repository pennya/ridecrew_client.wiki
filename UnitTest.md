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
- 