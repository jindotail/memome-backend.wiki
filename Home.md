## 프로젝트의 목적

문득 한번씩 프로젝트병이 찾아온다. 뭔가를 만들어보고 싶다! 물론 다같이 오랜 기간동안 운영하는 프로젝트도 진행하고 있다. 하지만 간단하고, 빠르게 만들어서, 실제 사용할 수 있는 프로젝트를 진행하고 싶었다. 어떤 걸 만들까 고민하다 익명 방명록 시스템을 만들면 좋겠다 싶었다. 블로그에 링크를 남기면 해당 링크로 들어온 사용자가 글을 남길 수 있게 말이다. 백엔드는 잘 구현할 수 있는데 프론트가 문제였다. 물론 내가 프론트를 공부해서 하는 방향도 있었지만, 프론트 개발을 할 줄 아는 개발자를 데려와서 같이 진행하고 싶었다. 늘 그렇듯 나는 혼자 하는 프로젝트보다 함께 만들어나가는 프로젝트가 재미있기 때문이다. 

## 기술적인 고민사항

요즘은 새로운 걸 만들 때 어떻게하면 구조를 잘 짤 수 있을지 고민이다. express로 웹서버를 구축할 때 사실은 index.js 파일 하나만으로 구현할 수 있다. 하지만 그렇게 짜면 유지보수하기 불편하다는 걸 안다. 그렇다면 어떤 구조로 짜는게 좋을까? 내 나름대로의 3계층 설계(controller - service - data access)는 하고 있지만 조금 더 나은 구조를 짜고 싶었다. 그래서 이번 프로젝트는 express의 best structure를 참고해서 구현해보았다. 혼자 고민해봤자 내 수준의 구조가 나올 것이고 세상에는 내 레벨보다 더 나은 개발자들이 설계해놓은 멋진 구조가 있다. 

## 프로젝트 구조

- [https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/](https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/)
- [https://softwareontheroad.com/ideal-nodejs-project-structure/](https://softwareontheroad.com/ideal-nodejs-project-structure/)

위 두 글을 참고해서 구조를 잡았다. 

 