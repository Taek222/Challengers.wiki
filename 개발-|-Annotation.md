# Lombok
https://projectlombok.org/

Lombok이란 Java라이브러리로 반복되는 getter, setter, toString 등의 반복 메서드 작성 코드를 줄여주는 코드 다이어트 라이브러리이다.

Java에서 보통 model 클래스나 Entity같은 도메인 클래스 등에는 수많은 멤벼변수가 있고, 이에 대응되는 getter, setter와 toString 메서드, 생성자들이 필요한데
Lombok은 여러가지 @어노테이션을 제공하고 이를 기반으로 반복 소스코드를 컴파일 과정에서 생성해주는 방식으로 동작하는 라이브러리이다.
(즉, 소스에서는 어노테이션만 보이고,
실제 컴파일된 결과물인 .class 에는 getter, setter와 toString 메서드, 생성자들이 있다)

**장점**
* 코드 자동 생성으로 생산성 향상
* 가독성 및 유지보수성 향상

**단점**
* 눈에 보이는 직관성이 떨어짐(호불호)
* API설명이나 내부 동작을 어느 정도 숙지하고 사용하는게 좋다
* Lombok의 @DaTa 어노테이션이나 @tostring 어노테이션으로 자동 생성되는 toString() 메서드는 순환 참조 또는 무한재귀호출로 StackOverflowError가 발생할 수 있다.

## NoArgsConstructor
## RequiredArgsConstructor
## AllArgsConstructor

## Data
## Builder
* 클래스에 @Builder 선언하여 사용

기존에 일부 변수를 이용해 만든 생성자를 이용해 Code param = new Code(comCd, defaultYn); 와 같이 작성하던 코드를 아래와 같은 방식으로 작성할 수 있다.
```java
Code input = Code.builder()
                .comCd(comCd)
                .defaultYn(defaultYn).build();
        
List<Code> resultList = codeService.getCodeList(input);
```
생성자에 들어갈 변수가 달라질 때 매번 생성자를 새로 만들어줄 필요가 없고, 순서를 혼동해서 다른 값을 매핑하는 문제를 줄일 수 있다.

# Jackson
## JsonInclude
### NON_NULL
* Json 형식으로 데이터를 주고 받을 때, null인 필드를 제외한다.
* 사용 예 : @JsonInclude(JsonInclude.Include.NON_NULL)