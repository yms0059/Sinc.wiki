<!-- No1 -->
<rule message="equals()로 null 비교"
	ref="rulesets/java/design.xml/EqualsNull">
	<description> equals 메소드로 null을 비교하지 않는다. </description>
	<example>
<![CDATA[ //나쁜 예 class Bar { void foo() { String x = "foo"; if (x.equals(null)) { // 잘못된 비교 doSomething(); } } } //좋은 예 class Bar { void foo() { String x = "foo"; if (x != null && x.equals("")) { doSomething(); } } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No2 -->
<rule message="NullPointerException throw"
	ref="rulesets/java/strictexception.xml/AvoidThrowingNullPointerException">
	<description> NullPointerException을 throw하지 않는다. 대신
		IllegalArgumentException 사용할 수 있는지 확인한다. </description>
	<example>
<![CDATA[ //나쁜 예 public class Foo { void bar() { throw new NullPointerException(); } } //좋은 예 public class Foo { void bar() { throw new IllegalArgumentException(); } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No3 -->
<rule message="명확하지 않은 Exception throw"
	ref="rulesets/java/strictexception.xml/AvoidThrowingRawExceptionTypes">
	<description> 단순히 RuntimeException, Throwable, Exception 또는 Error를 전달하지
		말고 더욱 명확한 오류 타입들로 전달한다. </description>
	<example>
<![CDATA[ //나쁜 예 public class Foo { public void bar() throws Exception { throw new Exception(); } } //좋은 예 public class Foo { public void bar() throws ArithmeticException { throw new ArithmeticException(); // 또는 별도로 정의된 Exception 을 사용 throw new CustomException(); } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No4 -->
<rule message="생성자의 접근 제한자 확인"
	ref="rulesets/java/design.xml/AbstractClassWithoutAnyMethod">
	<description> abstract 클래스에 아무 메소드도 없는 경우, 단순히 인스턴스 생성을 방지하기 위한 용도로
		사용되는 것일 수 있다. (ex. 상수 클래스로 사용 등) 이런 경우 abstract로 선언하기 보다는 생성자를
		private/protected로 만들어 인스턴스화 하지 못하도록 클래스를 선언하는 편이 더 나은 방법이다.
	</description>
	<example>
<![CDATA[ //나쁜 예 public abstract class Example { String field; int otherField; } //좋은 예 public abstract class Example { public static String field = "TEST"; public static int otherField = 123; private Example() { // private을 선언하여 인스턴스화 방지 } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No5 -->
<rule message="short 대신 int 사용"
	ref="rulesets/java/controversial.xml/AvoidUsingShortType">
	<description> short 타입 계산 시 JVM 내부적으로 int로 변환하여 계산하고, 그 결과를 다시 short
		타입으로 변환한다. 성능 향상을 위해 short 대신 int 를 사용하도록 한다. </description>
	<example>
<![CDATA[ //나쁜 예 public class UsingShort { private short doNotUseShort = 0; public UsingShort() { short shouldNotBeUsed = 1; doNotUseShort += shouldNotBeUsed; } } //좋은 예 - short 대신 int 사용 public class UsingInt { private int doNotUseShort = 0; public UsingShort() { int shouldNotBeUsed = 1; doNotUseShort += shouldNotBeUsed; } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No6 -->
<rule message="private 생성자만 가지고 있는 클래스는 final로 변경"
	ref="rulesets/java/design.xml/ClassWithOnlyPrivateConstructorsShouldBeFinal">
	<description> private 생성자만 가지고 있는 클래스는 final 클래스로 선언해야 한다. - 단 private
		생성자가 inner 클래스에서 호출되지 않을 경우에 한 함 </description>
	<example>
<![CDATA[ //나쁜 예 public class Foo { private Foo() { } } //좋은 예 public final class Foo { // final로 변경 private Foo() { } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No7 -->
<rule message="생성자에서 오버라이드 가능한 메소드 호출"
	ref="rulesets/java/design.xml/ConstructorCallsOverridableMethod">
	<description> 생성자에서 오버라이드 가능한 메소드를 호출하지 않는다. 오버라이드 가능한 메소드(toString
		등)들을 생성자에서 호출하는 경우, 불완전하게 생성된 오브잭트를 호출하는 위험이 있을 수 있으며 이를 쉽게 확인하기 힘들다.
		부모클래스를 상속하여 메소드 오버라이딩할 경우, 부모의 메소드는 더 이상 사용할 수 없다. 하위클래스에서 super()를
		사용하여 부모클래스 생성자를 호출할 경우, 부모 생성자에 부모 메소드를 호출하는 부분이 포함되어 있다면
		NullPointerException이 발생할 수 있다. </description>
	<example>
<![CDATA[ //나쁜 예 // 상위 클래스 public class SeniorClass { public SeniorClass() { // 하위클래스에서 toString()을 오버라이딩한 경우 NPE 발생 가능함 toString(); } public String toString(){ return "IAmSeniorClass"; } } public class JuniorClass extends SeniorClass { private String name; public JuniorClass() { super(); // toString()을 오버라이딩했으므로 NPE 발생함 name = "JuniorClass"; } public String toString() { return name.toUpperCase(); } public static void main(String[] args) { JuniorClass jc = new JuniorClass(); } } //좋은 예 // * 오버라이드 가능한 메소드를 호출하지 않거나, // 메소드를 final 메소드로 만들어 처리한다. // (단 final 메소드로 만들 경우, 하위 클래스에서 오버라이딩 불가) // 상위 클래스 public class SeniorClass { public SeniorClass() { //toString(); // 오버라이딩 메소드 삭제 } // 또는 final 메소드로 변경 //public final String toString() { public String toString() { return "IAmSeniorClass"; } } public class JuniorClass extends SeniorClass { private String name; public JuniorClass(){ name = "JuniorClass"; } public String toString(){ return name.toUpperCase(); } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No8 -->
<rule message="Double Checked Locking"
	ref="rulesets/java/basic.xml/DoubleCheckedLocking">
	<description> Double Checked Locking 패턴을 사용할 경우 불완전하게 생성된 객체를 반환할 위험이
		있다. volatile로 선언하여 안전하게 동작하도록 작성한다. 1. 객체가 null이면 객체를 등록하기 위하여 동기화
		블록으로 진입한다. 2. 동기화 블록 내에서 다시 한번 맴버 객체가 null인지 확인하고 객체를 생성한다. 3. 2의 과정이
		진행되는 동안 객체는 null인 상태가 아니므로 누군가 객체를 호출할 경우, 생성중인 불완전한 객체를 참조할 수 있다.
	</description>
	<example>
<![CDATA[ //나쁜 예 public class Foo { Object baz = null; Object bar() { if (baz == null) { // baz가 null은 아니지만 완전하게 생성되지는 않음 synchronized(this) { if (baz == null) { baz = new Object(); } } } return baz; } } //좋은 예 public class Foo { volatile Object baz = null; // volatile 선언 (자바5 이상) Object bar() { if (baz == null) { synchronized(this) { if (baz == null) { baz = new Object(); } } } return baz; } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No9 -->
<rule message="내용이 없거나 자동 생성된 메소드는 abstract 설정"
	ref="rulesets/java/design.xml/EmptyMethodInAbstractClassShouldBeAbstract">
	<description> 내용이 없거나 자동 생성된 메소드는 abstract로 설정하여 하위 클래스 구현 시 부적절한 사용을
		방지한다. </description>
	<example>
<![CDATA[ //나쁜 예 public abstract class ShouldBeAbstract { public Object couldBeAbstract() { return null; } public void couldBeAbstract() { } } //좋은 예 public abstract class Test { public abstract Object couldBeAbstract1(); public abstract void couldBeAbstract2(); } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No10 -->
<rule message="전역 변수 사용"
	ref="rulesets/ecmascript/basic.xml/GlobalVariable">
	<description> javascript에서 global 변수 사용을 지양한다. global 변수는 발견하기 힘든 오동작을
		불러일으킨다. </description>
	<example>
<![CDATA[ //나쁜 예 function(arg) { // var 로 선언하지 않아 global 변수로 생성됨. notDeclaredVariable = 1; } //좋은 예 function(arg) { var someVar = 1; // 로컬 변수로 생성 window.otherGlobal = 2; // global 변수지만, 이런 방식은 허용됨 } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No11 -->
<rule message="null 대신 비어있는 array 반환"
	ref="rulesets/java/design.xml/ReturnEmptyArrayRatherThanNull">
	<description> 배열을 반환하는 메서드의 경우 null이 아닌 빈 배열을 반환하는 것이 좋다. 빈 배열을 반환할 경우
		모든 결과에 대해 null 여부를 확인하지 않아도 되며, 의도치 않게 발생하는 NullPointerExceptions을 줄일
		수 있다. </description>
	<example>
<![CDATA[ //나쁜 예 public class Example { public int[] badBehavior() { // null 반환 return null; } } //좋은 예 public class Example { public String[] bonnePratique() { // 빈 배열 반환 return new String[0]; } } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No12 -->
<rule message="for-in 구문 변수 사용"
	ref="rulesets/ecmascript/basic.xml/ScopeForInVariable">
	<description> javascript for-in 구문에서는 변수를 var로 선언하거나(로컬 변수) 임시 변수명을
		사용한다. var로 선언하지 않을 경우 동일한 이름으로 선언된 for-in 외부의 변수에 영향을 끼칠 수 있다.
	</description>
	<example>
<![CDATA[ //나쁜 예 function bar() { var p = 'clean'; function() { var obj = { dirty: 'dirty' }; for (p in obj) { // 외부의 변수 p를 사용함 obj[p] = obj[p]; } return x; }(); // p에는 dirty 값이 들어가게 된다. } //좋은 예 function foo() { var p = 'clean'; function() { var obj = { dirty: 'dirty' }; // var로 선언되어 for-in 안에서만 사용됨 for (var p in obj) { obj[p] = obj[p]; } return x; }(); // for-in 바깥의 변수 p는 'clean' 값을 가지고 있다. } ]]>
	</example>
	<priority>1</priority>
</rule>

<!-- No13 -->
<rule message="parseInt()에서 radix(진수) 설정"
	ref="rulesets/ecmascript/basic.xml/UseBaseWithParseInt">
	<description> parseInt()에서 두번째 파라미터인 radix(진수)을 생략하지 않는다. 기본값은 10으로
		10진수 값을 반환하지만, 되도록이면 명시적으로 radix를 지정하여 예상 결과값을 명확히 한다. </description>
	<example>
<![CDATA[ //나쁜 예 function useBaseWithParseInt() { // default는 10진법이기 때문에 10으로 출력되나 명확하지 않음 var value = parseInt("010"); console.log(value); } //좋은 예 function useBaseWithParseInt() { // 10진법을 명시적으로 설정 var value = parseInt("010", 10); console.log(value); } ]]>
	</example>
	<priority>1</priority>
</rule>



