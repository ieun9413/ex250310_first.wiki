

---

### 1. **주석 (Comments)**

- **한 줄 주석**: `//` 뒤에 작성
  ```c
  // 이것은 한 줄 주석입니다
  ```
  
- **여러 줄 주석**: `/*`와 `*/`로 감싸기
  ```c
  /* 여러 줄
     주석 예시 */
  ```

---

### 2. **변수 선언 (Variable Declaration)**
C 언어에서 변수를 사용하려면 먼저 선언해야 합니다. 변수는 타입을 명시하여 선언합니다.

```c
int a;        // 정수형 변수 a 선언
float b;      // 실수형 변수 b 선언
char c;       // 문자형 변수 c 선언
```

---

### 3. **입출력 (Input/Output)**

- **출력 (Output)**: `printf()` 함수 사용
  ```c
  printf("Hello, World!\n"); // 화면에 출력
  ```

- **입력 (Input)**: `scanf()` 함수 사용
  ```c
  int x;
  scanf("%d", &x); // 사용자로부터 정수 입력 받기
  ```

---

### 4. **데이터 타입 (Data Types)**
C 언어에서 사용하는 기본 데이터 타입은 다음과 같습니다.

- **정수형 (Integer Types)**: `int`, `short`, `long`, `long long`
- **실수형 (Floating Point Types)**: `float`, `double`
- **문자형 (Character Type)**: `char`

---

### 5. **연산자 (Operators)**
C 언어는 여러 가지 연산자를 제공합니다.

- **산술 연산자**: `+`, `-`, `*`, `/`, `%`
  ```c
  int sum = 10 + 5; // 덧셈
  ```

- **비교 연산자**: `==`, `!=`, `<`, `>`, `<=`, `>=`
  ```c
  if (a == b) { /* ... */ }
  ```

- **논리 연산자**: `&&` (AND), `||` (OR), `!` (NOT)
  ```c
  if (x > 0 && y < 10) { /* ... */ }
  ```

- **대입 연산자**: `=`, `+=`, `-=`, `*=`, `/=`
  ```c
  x += 5;  // x = x + 5;
  ```

---

### 6. **조건문 (Conditionals)**

- **if문**:
  ```c
  if (x > 0) {
      printf("x는 양수입니다.\n");
  } else {
      printf("x는 0 이하입니다.\n");
  }
  ```

- **switch문**:
  ```c
  switch (x) {
      case 1:
          printf("x는 1입니다.\n");
          break;
      case 2:
          printf("x는 2입니다.\n");
          break;
      default:
          printf("x는 1도 2도 아닙니다.\n");
  }
  ```

---

### 7. **반복문 (Loops)**

- **for문**:
  ```c
  for (int i = 0; i < 10; i++) {
      printf("%d\n", i);
  }
  ```

- **while문**:
  ```c
  int i = 0;
  while (i < 10) {
      printf("%d\n", i);
      i++;
  }
  ```

- **do-while문**:
  ```c
  int i = 0;
  do {
      printf("%d\n", i);
      i++;
  } while (i < 10);
  ```

---

### 8. **함수 (Functions)**

C 언어에서 함수는 특정 작업을 수행하는 코드 블록입니다.

```c
// 함수 선언
int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 5);  // add 함수 호출
    printf("%d\n", result);   // 8 출력
    return 0;
}
```

---

### 9. **배열 (Arrays)**

배열은 같은 타입의 데이터를 여러 개 저장할 수 있는 자료구조입니다.

```c
int arr[5];  // 크기가 5인 정수형 배열 선언
arr[0] = 10; // 첫 번째 원소에 값 할당
```

---

### 10. **포인터 (Pointers)**

포인터는 변수의 메모리 주소를 저장하는 변수입니다.

```c
int a = 10;
int *p = &a;  // 포인터 p는 변수 a의 주소를 가리킴
printf("%d\n", *p);  // 10 출력
```

---

### 11. **구조체 (Structures)**

구조체는 여러 다른 타입의 변수를 하나로 묶어 하나의 데이터 단위로 처리하는 방식입니다.

```c
struct Person {
    char name[20];
    int age;
};

struct Person person1;
strcpy(person1.name, "John");
person1.age = 25;
```

---

### 12. **문자열 (Strings)**

C 언어에서 문자열은 `char` 배열로 다루어집니다.

```c
char str[] = "Hello, World!";
printf("%s\n", str);  // 문자열 출력
```

---

### 13. **메모리 할당 (Dynamic Memory Allocation)**

동적으로 메모리를 할당하려면 `malloc()`, `calloc()`, `free()` 함수 등을 사용합니다.

```c
int *arr = (int *)malloc(5 * sizeof(int));  // 5개의 정수형 배열을 동적 할당
free(arr);  // 동적으로 할당한 메모리 해제
```

---

### 14. **헤더 파일 (Header Files)**

C 언어에서 외부 라이브러리나 함수 정의를 사용하려면 `#include` 지시어를 사용합니다.

```c
#include <stdio.h>  // 표준 입출력 함수 사용
#include <stdlib.h> // 메모리 할당, 종료 함수 등
```

---

### 15. **매크로 (Macros)**

매크로는 컴파일 타임에 코드의 일부를 대체하는 데 사용됩니다.

```c
#define PI 3.14159
printf("%f\n", PI);  // 3.141590 출력
```

---

