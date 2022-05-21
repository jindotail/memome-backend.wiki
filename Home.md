## 프로젝트의 목적

문득 한번씩 프로젝트병이 찾아온다. 뭔가를 만들어보고 싶다! 물론 다같이 오랜 기간동안 운영하는 프로젝트도 진행하고 있다. 하지만 간단하고, 빠르게 만들어서, 실제 사용할 수 있는 프로젝트를 진행하고 싶었다. 어떤 걸 만들까 고민하다 익명 방명록 시스템을 만들면 좋겠다 싶었다. 블로그에 링크를 남기면 해당 링크로 들어온 사용자가 글을 남길 수 있게 말이다. 백엔드는 잘 구현할 수 있는데 프론트가 문제였다. 물론 내가 프론트를 공부해서 하는 방향도 있었지만, 프론트 개발을 할 줄 아는 개발자를 데려와서 같이 진행하고 싶었다. 늘 그렇듯 나는 혼자 하는 프로젝트보다 함께 만들어나가는 프로젝트가 재미있기 때문이다. 

## 기술적인 고민사항

요즘은 새로운 걸 만들 때 어떻게하면 구조를 잘 짤 수 있을지 고민이다. express로 웹서버를 구축할 때 사실은 index.js 파일 하나만으로 구현할 수 있다. 하지만 그렇게 짜면 유지보수하기 불편하다는 걸 안다. 그렇다면 어떤 구조로 짜는게 좋을까? 내 나름대로의 3계층 설계(controller - service - data access)는 하고 있지만 조금 더 나은 구조를 짜고 싶었다. 그래서 이번 프로젝트는 express의 best structure를 참고해서 구현해보았다. 혼자 고민해봤자 내 수준의 구조가 나올 것이고 세상에는 내 레벨보다 더 나은 개발자들이 설계해놓은 멋진 구조가 있다. 

## 프로젝트 구조

- [https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/](https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/)
- [https://softwareontheroad.com/ideal-nodejs-project-structure/](https://softwareontheroad.com/ideal-nodejs-project-structure/)

위 두 글을 참고해서 구조를 잡았다. 

## TDD

테스트 중독자는 어쩔 수 없이 테스트부터 짜야 마음이 편하다. 세상만사 누구를 믿고 살겠는가? 테스트를 믿고 살아야지. nest로 e2e 테스트는 구현해봤는데 express로는 처음이었다. 그래서 여러 글을 참고해서 jest와 supertest로 e2e 테스트를 구현했다. 여담이지만 테스트 세팅하는게 너무 힘들었다ㅠㅠ. 그냥 구현하면 import를 사용할 수 없다고 뜬다. 그래서 es6 -> es5로 바벨을 사용해야 하고, 또 ts로 되어있는 파일이라 js로 변환해야 하나 싶었다. 그래서 결국은 설정이 어렵고 내가 야매로 이리저리 찾아서 해결할 수 없다고 판단했다. 내 해결방법은 `jest express tyscript e2e test` 요런식으로 검색한 다음 예시를 그대로 따로 했다. 아래 예시 글은 나를 살렸다..

- [https://medium.com/@natnael.awel/how-to-setup-testing-for-typescript-with-express-js-example-83d3efbb6fd4](https://medium.com/@natnael.awel/how-to-setup-testing-for-typescript-with-express-js-example-83d3efbb6fd4)

이 글은 supertest 예시를 잘 정리해놓은 블로그 글이다.

- [https://velog.io/@modolee/supertest-user-guide-01](https://velog.io/@modolee/supertest-user-guide-01)

이번 프로젝트의 또 다른 목표는 TDD 방식으로 프로젝트를 구현해보는 것이다. 

1. 뼈대 코드를 짠다. 뼈대 코드는 로직 없이 정해져있는 결과값만 리턴하는 코드를 말한다.
2. 테스트를 짠다. router를 구현하면 e2e 테스트를 짜고 함수를 구현하면 unit 테스트를 구현한다.
3. 테스트가 빨간불이 뜨는 걸 확인한다
4. 코드를 짠다
5. 전부 녹색불로 만든다

## 변수 이름을 어떻게 짓느냐

댓글 가져오는 기능의 service와 db를 구현할 때 함수 이름을 어떻게 지어야 할지 고민이었다. find와 get! 둘 다 비슷한 의미이긴 한데 find는 검색해서 값을 들고오고 get은 함수 자체가 값을 들고오고.. 그런데 callee의 입장에서 생각하면 값을 가져오는게 중요하지 검색을 한다는 사실이 중요할까? 그런데 그럼 다른 계산 함수에도 전부 무지성 getXX 식으로 이름을 지을 수 있고.. 고민이었다. 마침 저녁시간이어서 저녁을 먹으면서도 어떤 이름이 좋을까 고민했지만 늘 그렇듯 명확한 답은 나오지 않았다. 결국 stackoverflow의 힘을 빌렸다. 

- [https://softwareengineering.stackexchange.com/questions/182113/how-and-why-to-decide-between-naming-methods-with-get-and-find-prefixes](https://softwareengineering.stackexchange.com/questions/182113/how-and-why-to-decide-between-naming-methods-with-get-and-find-prefixes)

2013년 글이다. 이때부터 개발자들이 고민을 했다는 사실에 안도한다 (나만 그런게 아니었구나). 

get
 - 검색 시간이 아주 짧은 경우

find
 - 검색 시간이 조금 더 긴 경우
정리를 해보면 검색 시간으로 나눌 수 있다. 그렇다면 service는 get, db는 find를 사용할 수 있겠구나.

다른 의견도 있다.

get
 - 실패할 수 없다
 - null을 리턴하지 않는다, thow를 한다

find
 - 실패할 수 있다
 - null을 리턴할 수 있다

요건 난 모호하다고 생각한다. 밑의 의견처럼 find가 optional을 반환한다면? 댓글은 get은 가져오는게 존재한다고 확실함 / find는 존재할 수도 있고 존재하지 않을 수도 있다. 그러므로 없을 수 있다는 걸 예상 가능하다. 이게 너무 헷갈린다ㅋㅋㅋ 이해는 했는데 사용할 때마다 의미를 생각하는게 번거롭다. 바로 와닿지도 않고. 그래도 위에서 계획한대로 service단은 get, db는 find를 쓴다고 가정하면 db에서 find를 하는 건 값이 없을 수 있다는 걸 가정한다. service의 get은 값을 들고와야 하니 만약 검색 결과가 존재하지 않더라도 빈 리스트를 리턴하면 된다. 들어맞는다. 이대로 가야겠다. 


## create의 결과는 무엇이 되어야 할까?

create시에 201 상태값 말고 내려줘야할게 있을까? 안 내려줘도 되려나? 그리고 이런 것마저 await을 해야 할까? 모든 것에 await을 붙이는데 회의감이 든다. 비동기적이 되면 안 되나?

## 참고자료

- (https://www.tutorialspoint.com/expressjs/index.htm)[https://www.tutorialspoint.com/expressjs/index.htm]

express 참고

