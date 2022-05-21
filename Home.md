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




