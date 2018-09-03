https://github.com/vipup/ace4cep

https://www.codeproject.com/Articles/49485/Tiny-Java-Editor


https://github.com/kangdain/Medicare

https://github.com/ssm-lim/bPolygon/blob/9d3847bf7e56518327fb6d1144130eba835b6d20/README.md

https://github.com/Ali-Ussama/Dr-Joey
http://blog.naver.com/PostView.nhn?blogId=eoen012&logNo=221010262072&redirect=Dlog&widgetTypeCall=true
http://macaronics.net/index.php/m02/android/view/308
http://coding-factory.tistory.com/31
https://github.com/greentarte/Android/tree/cf7414f19e9fb7b395f4f1d8d12bf31e86d2c250
http://coding-factory.tistory.com/32?category=758272

https://github.com/ParkHeemang?tab=repositories
https://github.com/ho9036/Jvdp-master/blob/15069efe1708e512802f26937abd7ebf205b81eb/app/src/main/java/com/example/administrator/jvdp/HttpActivity/Task.java


http://derveljunit.tistory.com/71
Welcome to the Sinc wiki!

# 구글 비전
https://jungwoon.github.io/google%20cloud/2018/01/09/Vision-Api/ 

# 구글 비전 검색
https://github.com/search?q=detect+eye+blink+using+google+vision+api&type=Code

# 구글 비전 Eye Blink 웹에서 띄우기 예제
https://github.com/baemikyeong/Blinkling/blob/master/app/src/main/java/com/example/hyemin/blinkling/Webview/WebviewFragment.java

# 구글 비전 졸음운전
https://github.com/rohan23chhabra/Oculus-Apertor/tree/6e180e029438204d811779d7c7acf9c082550992

# callback예제

public interface CallbackEvent 
{  
    public void callbackMethod();
}

public class EventRegistration {  
    private CallbackEvent callbackEvent;

    public EventRegistration(CallbackEvent event){
        callbackEvent = event;
    }

    public void doWork(){
        callbackEvent.callbackMethod();
    }
}

public class EventApplication {

    public static void main(String[] args) {
        CallbackEvent callbackEvent = new CallbackEvent(){

            @Override
            public void callbackMethod() {
                System.out.println("call callback method from callee");
            }

        };

        EventRegistration eventRegistration = new EventRegistration(callbackEvent);
        eventRegistration.doWork();
    }
}


# Thread 예제


'''

private void button1_Click(object sender, EventArgs e)
 {
            Thread thread1 = new Thread(new ThreadStart(ThreadGOGO));
            thread1.Start();  //ThreadGOGO메소드를 새로운 쓰레드가 실행합니다
 }
 
private void ThreadGOGO()
 {
            // MethodInvoker 델리게이트는 기본적으로 Void () 메소드 형식의 델리게이트 입니다
            // Void () 형식의 메소드를 쓰려면 따로 만들 필요 없이 그냥 사용하는게 좋겠죠?
            progressBar1.Invoke(new MethodInvoker(ProgValueSetting));
  }

  private void ProgValueSetting()
 {
            progressBar1.Minimum = 0;
            progressBar1.Maximum = 1000000;  

            for (int i = 0; i < 1000000; i++) 
            {
                progressBar1.Value = i;
            }
 }

//코드4 
private void button1_Click(object sender, EventArgs e)
 {
            progressBar1.Minimum = 0; //크로스 쓰레딩을 피하기 위해 설정은 메인쓰레드가 실행하는 곳에 넣었습니다
            progressBar1.Maximum = 1000000;  
            
            Thread thread1 = new Thread(new ThreadStart(ThreadGOGO));
            thread1.Start();  //ThreadGOGO메소드를 새로운 쓰레드가 실행합니다
 }

//이번엔 파라미터를 하나 넘겨줘야 하기에 델리게이트를 직접 정의 했습니다
delegate void ProgvarCall(int var);

private void ThreadGOGO()
{
            for (int i = 0; i < 1000000; i++) 
            {    
            //Control.Invoke는 델리게이트와 param Object[]형식을 받는 오버로드된 메소드가 있습니다.
            // param Object[]파라미터는 델리게이트의 파라미터를 받아서 넘겨주죠 여기선 i값을 Object[]형식으로
            // 만들어서 넘겨주었습니다
                progressBar1.Invoke(new ProgvarCall(ProgValueSetting) ,new object[]{i} );
            }
 }

private void ProgValueSetting(int var)
{
            progressBar1.Value = var;
 }

'''

# 안드로이드 webview
http://coding-factory.tistory.com/41 



















