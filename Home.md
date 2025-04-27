# 5주차 내용정리
## 용어 및 내용 정리 
### ✅< 함수 >
1. 'C언어 표준'함수

2. '사용자 정의'함수
- 내가 직접 만드는 함수 
- 이름을 바꿀 수 없음

**cf)**
 **ⅰ) main 함수: '정의한다'** 
- 이름 바꿀 수X ( 약속되어 있는 함수)
 
 **ⅱ) printf 함수-> 이미 만들어져있는 함수**


* 라이브러리: 미리 만들어서 제공하는 컴파일 완료된 바이너리 코드
* 함수- 기능하는 명령들의 묶음, 한번 만들면 여러번 쓰기 가능, 수정에 용이하다는 장점이 있음 
* 함수의 종류 -**호출(call), 런(run), 리턴(return)**

### ✅서버(server)
- **서버** : 데이터를 저장 및 관리하며 클라이언트가 요청하는 서비스를 제공하는 컴퓨터 또는 시스템. 
- 일반적으로 강력한 하드웨어와 소프트웨어 환경을 갖춤-> 많은 요청들을 동시에 처리 가능 
- ex) 웹 서버, 게임 서버, 데이터베이스 서버 등(웹 서버-> 웹사이트의 데이터를 클라이언트에게 전달) 

### ✅클라이언트(Client) 
- **클라이언트**: 서버에 요청을 보내고 서버로부터 응답을 받는 컴퓨터나 장치 
- 보통 사용자가 직접 조작하는 장치가 클라이언트 역할을 함 
- ex) 웹 브라우저, 이메일 클라이언트, 게임 클라이언 emd 
- 형식: 클라이언트-> 서버-> 클라이언트

# 코드 정리
## 코드 1..(1)
```c
#include <stdio.h>
int main() {

	printf("Hello\n");
	printf("integer : %d\n", 100);
	printf("string : %s\n", "Hello!");
}
```
 
### 결과 
```
Hello
integer : 100
string : Hello!
```

### 설명
- **기본적인 printf의 사용법을 보여주는 예제** 
- %d : 정수 (int) 출력=> 10,, -5, 0 
- %s : 문자열(string) 출력=>  "Hello!", "Apple"
- %f : 실수(float/ double) 출력=> 3.14, 0.5, -2.71
- %c : 문자(character)출력=> 'A', 'b' 


## 코드 1..(2) 
```c
#include <stdio.h>
int main() {

	puts("Hello");
	printf("integer : %d\n", 100);
	printf("string : %s\n", "Hello!");
}
```

### 결과 
```
Hello
integer : 100
string : Hello!
```

### 설명 
- puts 는 표준 라이브러리 함수이고, 문자열만 출력이 능한 함수임


## 코드 2..(1)
```c
#include <stdio.h> // 표준 입출력 함수 사용을 위한 헤더
// 함수 정의
void PrintHello()
{
	printf("Hello\n"); // Hello 를 출력
}
//main 함수(프로그램 시작점) 
int main() {
	PrintHello(); // 위에서 만든 함수 호출
}
``` 


### 결과 
```
Hello
```


### 설명
- **함수 호출 기본 예제** 
- main은 PrintHello의 클라이언트. 
- void PrintHello()-> Hello를 출력하는 사용자 정의 함수 
- main () 함수 안에서 PrintHello();-> 함수를 호출해서 출력 실행 


## 코드 2...(2) 
```c
#include <stdio.h>
void PrintHello()
{
	for(int i=0; i<5; ++i)
		printf("Hello: %d\n", i+1); // 1부터 5까지 출력
	puts(""); // 줄바꿈용(반 줄 출력) 
}
int main()
{
	PrintHello(); // 1번째 호출
	PrintHello(); // 2번째 호출 
	PrintHello(); // 3번째 호출
}
```

### 결과 
```
Hello: 1
Hello: 2
Hello: 3
Hello: 4
Hello: 5

Hello: 1
Hello: 2
Hello: 3
Hello: 4
Hello: 5

Hello: 1
Hello: 2
Hello: 3
Hello: 4
Hello: 5
```

### 설명 
- **PrintHello()함수를 세 번 호출하면서, 각 호출마다 5번씩 "Hello: N" 을 출력**
-cf) puts ("")란? 
-> printf("\n")처럼 줄바꿈을 한번 해주는 역할 
-> 각 함수 호출 결과를 시각적으로 구분해주기 위해 사용함

## 코드 2..(3)
```c
#include <stdio.h>
void PrintHello(int size) // size 만큼  Hello를 출력하는 함수 
{
	for (int i = 0; i < size; ++i)
		printf("Hello: %d\n", i + 1);
	puts(""); //  호출 끝나고 줄 바꿈 
}
int main()
{
	PrintHello(2); // Hello를 2번 출력 
	PrintHello(3); // Hello를 3번 출력 
	PrintHello(10); // Hello를 10번 출력 
}
```

### 결과
```c
Hello: 1
Hello: 2

Hello: 1
Hello: 2
Hello: 3

Hello: 1
Hello: 2
Hello: 3
Hello: 4
Hello: 5
Hello: 6
Hello: 7
Hello: 8
Hello: 9
Hello: 10
```
### 설명 
-**매개 변수를 사용해서 Hello를 원하는 만큼 출력하는 예제**
- 함수 매개변수를 사용하면 더 유연한 코드를 만들 수 있음
- 깔끔하고 가독성 좋음 

## 코드 3.. (1)
```c
#include <stdio.h>
void PrintAdd(int a, int b) // 두 수를 더해서 출력하는 함수 
{
	printf("%d + %d = %d\n", a, b, a + b);
}
int main()
{
	int a = 10;
	int b = 20;

	PrintAdd(a, b); // 변수 a, b 넘기기
	PrintAdd(7, 5); // 직접 숫자 넘기기 
}
```

### 결과 
```c
10 + 20 = 30
7 + 5 = 12
```

### 설명 
-**함수에 매개변수를 두 개 넘겨서 값을 처리하는 대표적인 예제** 
- PritnAdd(값 1, 값 2) : 함수 호출
- 인자 전달 : 함수에 직접 숫자나 변수를 넘길 수 O 
- 수식 계산 : 함수 안에서 간단한 수식(덧셈) 가능 
* 매개 변수(parameter) : 외부 받아서 함수 안에서 계산 
* 호출 시 인자(argument) : 값이나 변수를 넘길 수 있음
* 출력 포맷도 printf로 처리 


## 코드 3..(2)
```c
#include <stdio.h>
int Add(int a, int b) // a와 b를 더해서 결과를 리턴하는 함수 
{
	int sum = a + b;
	return sum; // 합계를 리턴
}
int main()
{
	int a = 10;
	int b = 20;
	int r = 0;
	r = Add(a, b); // Add 함수 결과를  r에 저장 

	printf("sum = %d\n", r);
}
```


### 결과
```
 sum = 30
```

### 설명
-**값을 반환하는 함수**
- 함수 리턴값 : return 키워드로 결과를 호출한 쪽으로 넘김 
- 변수 저장 : r = Add(a, b); 처럼 리턴값을 변수 저장
- 함수 결과 사용 : 저장된 값을 printf 출력
cf) void-> 리턴 없이 작업만 하는 함수 
int, float, char 등 리턴형을 주면-> 값을 돌려주는 함수
- void= '비어있다' , 정수값을 던지는 것이기 때문에, void를 정수타입인 int로 바꿔줌 
-> 실수라면 실수형식으로 바꿀 것. 


## 코드 3..(3) 
```c
#include <stdio.h>
int Add(int a, int b) // a와 b를 더한 값을 반환하는 함수
{
	int sum = a + b;
	return sum;
}
int main()
{
	int a = 10;
	int b = 20;
	int r = 0;
	r = Add(a, b); // 10 + 20 

	printf("sum = %d\n", r); //첫 번째 출(30) 
	printf("sum = %d\n", Add(1, 3)); //두 번째 출력(4)
	printf("sum = %d\n", Add(12, 12)); //세 번째 출력(24)
}
```

### 결과
```c
sum = 30
sum = 4
sum = 24
```

### 설명 
- **함수를 여러 번 호출해서 다양한 결과를 출력하는 예제**
- Add(1,3), Add(12,12) 처럼 직접 값 넘기기 가능 
- 리턴값을 바로 printf 안에서 사용 가능

## 코드 4 ..(1)
```c
#include <stdio.h>
int main()
{
	int sum = 10; // sum을 10으로 초기화 
	for (int i = 1; i <= 10; ++i)
		sum = sum + i; // sum에 i를 하나씩 더함

	printf("sum = %d\n", sum); // 결과 출력 

}
```

### 결과 
```c
sum = 65
```

### 설명 
- **합계를 구하는 예제**
- sum의 시작이 10이라서 점차 더하는 과정 
처음 sum = 10
10 + 1 = 11
11 + 2 = 13
13 + 3 = 16
16 + 4 = 20
20 + 5 = 25
25 + 6 = 31
31 + 7 = 38
38 + 8 = 46
46 + 9 = 55
55 + 10 = 65


## 코드 4.. (2) 
```c
#include <stdio.h>
void PrintTotalInt(int start, int end) { // start부터 end까지의 합을 구해서 출력하는 함수 
	int sum = 0;
	for (int i = start; i <= end; ++i)
		sum = sum + i;

	printf("sum = %d\n", sum);
}
int main()
{
	PrintTotalInt(1, 100); //1부터 100까지의 합
	PrintTotalInt(6, 7);  // 6부터 7까지의 합 
	PrintTotalInt(200, 300); // 200부터 300까지의 합
}
```

### 결과 
```c
sum = 5050
sum = 13
sum = 25250
```

### 설명 
- **범위를 받아서 합계를 구하는 함수**

## 코드 4..(3)
```c
#include <stdio.h>
int TotalInt(int start, int end) { //start부터 end까지의 합을 계산하고 리턴하는 함수 
	int sum = 0;
	for (int i = start; i <= end; ++i)
		sum = sum + i;

	return sum; //sum 값을 리턴 
}
int main()
{
	int sum = 0;
	sum = TotalInt(1, 100);
	printf("sum = %d\n", sum);
	sum = TotalInt(6, 7);
	printf("sum = %d\n", sum);
	sum = TotalInt(200, 300);
	printf("sum = %d\n", sum);
}
```

### 결과 
```c
sum = 5050
sum = 13
sum = 25250
```

### 설명 
- **return을 제대로 활용해서 코드를 짜는 예제**
- 함수 TotalInt-> 계산만 하고 결과를 리턴함 
- main 함수-> 리턴받은 결과를 printf로 출력 


## 코드 4..(4)
```c
#include <stdio.h>
int TotalInt(int start, int end) {  // start부터 end까지의 합을 계산하고 리턴하는 함수 
	int sum = 0;
	for (int i = start; i <= end; ++i)
		sum = sum + i;

	return sum;
}
int main()
{
	printf("sum = %d\n", TotalInt(1, 5));
}
```

### 결과 
```c
sum = 15
```

## 코드 5..(1) 
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 100; ++i) 
	{
		printf("%d", i);
	}
	printf("\n");
}
```


### 설명
- **숫자 1부터 100까지를 공백없이 한줄로 쭉 출력하는 예제**


## 코드 5.. (2)
```c
#include <stdio.h>
int main()
{
	for (int i = 1; i <= 100; ++i)
	{
		if(i%2 == 0)
			printf("%d", i);
	}
	printf("\n");
}
```

### 결과 
```c
2468101214161820222426283032343638404244464850525456586062646668707274767880828486889092949698100
```

### 설명 
- **1부터 100까지 숫자 중에서 짝수의 경우만 공백 없이 출력하는 예제**
- % 는 나머지 연산자
- i % 2 ==0 은 i를 2로 나눈 나머지가 0이면 짝수라는 뜻임


## 코드 6..(1)
```c
#include <stdio.h>
void PrintEvenNumber(int start, int end)
{
	for (int i = start; i <= end; ++i)
	{
		if (i % 2 == 0)
			printf("%d", i);
	}
	printf("\n");
}
int main()
{
	PrintEvenNumber(1, 10);
	PrintEvenNumber(20, 30);
}
```

### 결과 
```c
246810
202224262830
```


### 설명 
-  PrintEvenNumber(start, end) 라는 함수를 만듦-> 짝수만 출력 
- main 함수에서 PrintEvenNumber(1, 10)을 호출[ 1~10 사이의 짝수들 출력 ]
- PrintEvenNumber(20, 30) 사이의 짝수들을 출력 



## 코드 6..(2) 
```c
#include <stdio.h>
void PrintEvenNumber(int start, int end, int flag)
{
	for (int i = start; i <= end; ++i)
	{
		if (i % 2 == flag) // flag가 0이면 짝수 , 1이면 홀수 
			printf("%d ", i);
	}
	printf("\n");
}
int main()
{
	PrintEvenNumber(1, 10, 1); // 1부터 10까지 홀수 출력 
	PrintEvenNumber(20, 30, 0); // 20부터 30까지 짝수 출력 
}
```

### 결과 
```
1 3 5 7 9
20 22 24 26 28 30

```


### 설명 
- **PrintEvenNumber 함수: 이 함수는 세 개의 매개변수를 받음**
-start: 시작 숫자
-end: 끝 숫자

- **flag: 0이면 짝수 출력, 1이면 홀수 출력**
- i % 2 == flag를 사용해서 홀수(flag = 1)나 짝수(flag = 0)를 출력하도록 설정된다.

- **main 함수** 
-PrintEvenNumber(1, 10, 1)을 호출하면 1부터 10까지의 짝수를 출력한다.
-PrintEvenNumber(20, 30, 0)을 호출하면 20부터 30까지의 홀수를 출력한다.

## 코드 6..(3)
```c
#include <stdio.h>
void PrintEvenNumder(int start, int end, int isOdd)
{
	for (int i = start; i <= end; ++i)
	{
		int mod = i % 2;
		if (mod == isOdd)
			printf("%d ", i);
	}
	printf("\n");
}
int main()
{
	PrintEvenNumber(1, 10, 1); // 홀수 출력 
	PrintEvenNumber(20, 30, 0); // 짝수 출력 
}
```

### 결과 
```c
1 3 5 7 9
20 22 24 26 28 30
```

## 설명 
- **PritnEvenNumber 함수** -> start부터 end까지 숫자를 순차적으로 돌면서  i % 2를 사용해 짝수(나머지 0)와 홀수 (나머지 1)를 구분 
- isOdd가 1이면 홀수, 0이면 짝수를 출력하도록 함 
- isOdd 값에 따라 홀수/ 짝수를 출력하는 방식이 잘 구현됨

- **main 함수** 
-> PrintEvenNumber은 1부터 10까지 홀수를 출력 
-> PrintEvenNumber(20, 30, 0)은 20부터 30까지 짝수를 출력 

## 코드 6..(4) 
```c
#include <stdio.h>
void PrintNumder(int start, int end, int isOdd);	//선언
int main()
{
	PrintNumder(1, 10, 1); //1~10 사이 홀수 출력 
	PrintNumder(20, 30, 0); // 20~ 30사이 짝수 출력 
}
void PrintNumder(int start, int end, int isOdd)
{
	for (int i = start; i <= end; ++i)
	{
		int mod = i % 2; //i%2는 i를 2호 나눈 나머지를 구하는 연산=> mod 라는 이름의 정수형 변수에 저장, mod는 숫자 i가 홀수인지 짝수인지를 판단하기 위한 값
		if (mod == isOdd)
			printf("%d ", i);
	}
	printf("\n");
}
```

### 설명 
- 만약 isOdd가 1이면, 홀수만 출력 
- 만약 isOdd가 0이면, 짝수만 출력 
