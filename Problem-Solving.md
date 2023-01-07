# Basic

* Codeup 기초 100제 위주로 작성 예정
* Bronze 5의 Standard 문제를 위주로 작성 예정
* CPP로 작성 예정

## 제대로 입력 받기와 출력하기

기본적인 입출력의 구조는 아래와 같다.  

```c++
/* 예제: 입력 받은 그대로 출력하기 */
include <iostream>

int main() {
    // 조금이라도 시간을 아끼기 위해 다음 두 라인을 main function에 추가
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);

    int n;
    // 문제 풀이에 아래 라인은 필요없음
    std::cout << "정수를 입력하세요" << '\n';  // 줄바꿈 - std::endl; 쓰지말고 그냥 개행문자 쓰세요
    std::cin >> n;
    std::cout << n;  // 받은 n을 그대로 출력
    return 0;
}
```  

* 출력해야할 문자에 "" (큰 따옴표) 혹은 '' (작은 따옴표)가 있는 경우 - escape character로 `\`를 따옴표 앞에 붙여 줌 (ex - `\"`)

## 반복문

기본적인 반복문의 구조는 아래와 같다.  

```c++
// 백준 15552번 빠른 A+B 문제
#include <iostream>
using namespace std;

int main() {
  ios::sync_with_stdio(false);
  cin.tie(nullptr);

  int T;
  cin >> T;
  for (int i=0; i<T; i++) {
    int a, b;
    cin >> a >> b;
    cout << a+b << '\n';
  }
  return 0;
}
```  

## 조건문
