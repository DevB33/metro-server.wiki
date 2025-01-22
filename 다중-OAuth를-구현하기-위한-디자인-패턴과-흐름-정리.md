# 문제 상황

Metro는 **Naver, Kakao, Google에 대한 소셜 로그인**을 지원하는 서비스입니다. <br/>
조건문을 활용하여 각각을 처리하는 핸들러로 옮겨도 됩니다. <br/>
하지만, 이런 식으로 설계 후 구현을 하게 된다면 **추후 Provider 추가** 시 복잡해집니다. <br/>
그래서 이를 확장성 있게 구현할 수 있게 **디자인 패턴을 도입**했습니다.

<br/>

# 디자인 패턴


### Strategy Pattern
![250118-페이지-1 drawio](https://github.com/user-attachments/assets/ed174b82-adfb-4d12-9faa-8f7752fc0138)

<br/>

### Factory Pattern
![250118-페이지-2 drawio](https://github.com/user-attachments/assets/798d284a-7205-46c9-ad44-5c9847cf684a)

<br/>

# 흐름 정리
![oauth draㅈwio](https://github.com/user-attachments/assets/2fc13c07-1772-4712-bd7a-502b8fbabd50)
