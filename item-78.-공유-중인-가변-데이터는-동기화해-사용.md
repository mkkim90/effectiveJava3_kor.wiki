11장 동시성

item 78. 공유 중인 가변 데이터는 동기화해 사용

동기화
ㄴ 여러 스레드가 한개의 자원을 사용할 때 점유한 스레드를 제외하고 나머지 스레드들은 접근하지 못하도록 베타적인 락을
  통해 보호 기능을 사용하는 것을 말함 (Synchronized)
ㄴ 자바에서는 volatile변수, 명시적 락, 단일 연산 변수(Atomic variable)을 사용하는 경우에도 동기화라는 용어 사용
ㄴ 동기화는 일관성이 깨진 상태를 볼 수 없게 하고 스레드가 같은 락의 보호하에 수행된 모든 이전 수정의 최종 결과를 보게 해줌
ㄴ long과 double외에 변수를 읽고 쓰는 동작은 원자적 이지만 성능을 높이려고 읽고 쓸때 동기화를 하지 않으면 아주 위험한 발상
ㄴ 필드를 읽을 때 항상 수정이 완전히 반영된 값을 얻는다고 보장 하지만 한 스레드가 저장한 값이 다른 스레드에게 보이는 가는 보장하지 않음


코드78-1 잘못된 코드
public class StopThread {
	private static boolean stopRequested;
	
	public static void main(String[] args) throws InterruptedException {
		Thread backgroundThread = new Thread(() -> {
			int i = 0;
			while(!stopRequested) {
				i++;
			}
		});
		backgroundThread.start();
		
		TimeUnit.SECONDS.sleep(1);
		stopRequested = true;
	}
}

메인 스레드가 1초 후 stopRequested를 true로 설정하면 반복문을 빠져나올 것처럼 보이지만 영원히 수행
가상 머신은 다음과 같이 끌어올리기 (hoisting) 라는 최적화 기법을 수행함. 

->> stopRequested 동기화 처리로 해결 가능

동기화 코드
public class StopThread {
	private staitc boolean stopRequested;
	
	private static synchronized void requestStop() {
		stopRequested = true;
	}
	
	private static synchronized boolean stopRequested() {
		return stopRequested;
	}
	
	public static void main(String[] args) throws InterruptedException {
		Thread backgroundThread = new Thread(() -> {
			int i = 0;
			while (!stopRequested()) {
				i++;
			}
		});
		backgroundThread.start();
		TimeUnit.SECONDS.sleep(1);
		requestStop();
	}
}

동기화가 필요한 코드
private static volatile int nextSerialNumber = 0;

public static int generateSerialNumber() {
	return nextSerialNumber++;
}

-> 일련번호를 생성할 의도로 작성한 코드이고 매번 고유한 값을 반환할 의도로 만들어짐
동기화 하지 않더라고 불변식을 보호할 수 있어 보이지만 동기화 없이 올바르게 동작하지 않음
문제는 증가 연산자
	실제로 nextSerialNumber 필드에 두번 접근-> 먼저 값을 읽고 그런 다음 증가한 새로운 값을 저장
	만약 두번째 스레드가 이 두 접근 사이를 비집고 들어와 값을 읽어가면 첫 번째 스레드와 똑같은 값을 받게됨
	이런 오류를 안전 실파라 통칭

generateSerialNumber 메소드에 synchronized 붙이면 해결

AtuomicLong
volatile은 동기화의 두 효과 중 통신 쪽만 지원하지만 이 패키지는 원자성(배타적 실행)가지 지원 


private static final AtomicLong nextSerialNum = new AtomicLong();
 
public static long generateSerialNumber() {
    return nextSerialNum.getAndIncrement();
}

피하는 방법 
ㄴ 애초에 가변 데이터를 공유하지 않거나 불변 데이터만 공유하거나 아무것도 공유 하지 말자
ㄴ 가변 데이터는 단일 스레드에서만 쓰도록 하자
ㄴ 여러 스레드가 가변 데이터를 공유한다면 그 데이터를 읽고 쓰는 동작은 반드시 동기화 해야함

volatile관련 자료 : http://thswave.github.io/java/2015/03/08/java-volatile.html
