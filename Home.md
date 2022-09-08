## 프로젝트의 목적

문득 한번씩 프로젝트병이 찾아온다. 뭔가를 만들어보고 싶다! 물론 다같이 오랜 기간동안 운영하는 프로젝트도 진행하고 있다. 하지만 간단하고, 빠르게 만들어서, 실제 사용할 수 있는 프로젝트를 진행하고 싶었다. 어떤 걸 만들까 고민하다 익명 방명록 시스템을 만들면 좋겠다 싶었다. 블로그에 링크를 남기면 해당 링크로 들어온 사용자가 글을 남길 수 있게 말이다. 백엔드는 잘 구현할 수 있는데 프론트가 문제였다. 물론 내가 프론트를 공부해서 하는 방향도 있었지만, 프론트 개발을 할 줄 아는 개발자와 함께 진행하고 싶었다. 늘 그렇듯 나는 혼자 하는 프로젝트보다 함께 만들어나가는 프로젝트가 재미있기 때문이다. 

## 기술적인 고민사항

요즘은 새로운 걸 만들 때 어떻게하면 구조를 잘 짤 수 있을지 고민이다. express로 웹서버를 구축할 때 사실은 index.js 파일 하나만으로 구현할 수 있다. 하지만 그렇게 짜면 유지보수하기 불편하다는 걸 안다. 그렇다면 어떤 구조로 짜는게 좋을까? 내 나름대로의 3계층 설계(controller - service - data access)는 하고 있지만 조금 더 나은 구조를 짜고 싶었다. 그래서 이번 프로젝트는 express의 best structure를 참고해서 구현해보았다. 혼자 고민 해봤자 내 수준의 구조가 나올 것이고 세상에는 내 레벨보다 더 나은 개발자들이 설계 해놓은 멋진 구조가 있다. 

## 프로젝트 구조

- [https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/](https://blog.logrocket.com/organizing-express-js-project-structure-better-productivity/)
- [https://softwareontheroad.com/ideal-nodejs-project-structure/](https://softwareontheroad.com/ideal-nodejs-project-structure/)

위 두 글을 참고해서 구조를 잡았다. 

## TDD

테스트 중독자는 어쩔 수 없이 테스트부터 짜야 마음이 편하다. 세상만사 누구를 믿고 살겠는가? 테스트를 믿고 살아야지. nest로 e2e 테스트는 구현해봤는데 express로는 처음이었다. 그래서 여러 글을 참고해서 jest와 supertest로 e2e 테스트를 구현했다. 여담이지만 테스트 세팅하는게 너무 힘들었다. 그냥 구현하면 import를 사용할 수 없다고 뜬다. 그래서 es6 -> es5로 바벨을 사용해야 하고, 또 ts로 되어있는 파일이라 js로 변환해야 하나 싶었다. 그래서 결국은 설정이 어렵고 내가 야매로 이리저리 찾아서 해결할 수 없다고 판단했다. 내 해결방법은 `jest express tyscript e2e test` 요런식으로 검색한 다음 예시를 그대로 따라 했다. 아래 예시 글은 나를 살렸다..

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

2013년 글이다. 이때부터 개발자들이 고민을 했다는 사실에 안도한다. (나만 그런게 아니었구나)

**get**
 - 검색 시간이 아주 짧은 경우

**find**
 - 검색 시간이 조금 더 긴 경우
정리를 해보면 검색 시간으로 나눌 수 있다. 그렇다면 service는 get, db는 find를 사용할 수 있겠구나.

다른 의견도 있다.

**get**
 - 실패할 수 없다
 - null을 리턴하지 않는다, thow를 한다

**find**
 - 실패할 수 있다
 - null을 리턴할 수 있다

요건 난 모호하다고 생각한다. 밑의 의견처럼 find가 optional을 반환한다면? 댓글은 get은 가져오는게 존재한다고 확실함 / find는 존재할 수도 있고 존재하지 않을 수도 있다. 그러므로 없을 수 있다는 걸 예상 가능하다. 이게 너무 헷갈린다ㅋㅋㅋ 이해는 했는데 사용할 때마다 의미를 생각하는게 번거롭다. 바로 와닿지도 않고. 그래도 위에서 계획한대로 service단은 get, db는 find를 쓴다고 가정하면 db에서 find를 하는 건 값이 없을 수 있다는 걸 가정한다. service의 get은 값을 들고와야 하니 만약 검색 결과가 존재하지 않더라도 빈 리스트를 리턴하면 된다. 들어맞는다. 이대로 가야겠다. 


## create의 결과는 무엇이 되어야 할까?

create시에 201 상태값 말고 내려줘야할게 있을까? 안 내려줘도 되려나? 그리고 이런 것마저 await을 해야 할까? 모든 것에 await을 붙이는데 회의감이 든다. 비동기적이 되면 안 되나?

## RESTful한 api

사실 관심있었던 건 graphQL이었지만 현재 프로젝트에서 사용하기엔 인자가 너무 적었다. 그래서 주로 사용하던 Restful api로 구현했다. 필요한 기능은 댓글을 만들고 읽는 api였다. 댓글을 읽는 api를 설계할 때 `/api/comment/$userId` 이런 식으로 유저 id를 path parameter로 설정했었다. 구현하고보니 이걸 apth parameter로 구현하는게 맞나 싶었다. 뭔가 경로로 설정하니 상위 경로인 `/api/comment`도 접근 가능해야 할 것 같았다. 갑자기 또 유저 아이디 하위에 comment를 붙여야 하는게 아닌가 싶었지만 `/user/$userId/comment`로 접근하는 건 더 아닌 것 같았다. 이쯤되면 restful한 게 무엇인지 찾아봐야 할 것 같았다. 

- [https://florimond.dev/en/posts/2018/08/restful-api-design-13-best-practices-to-make-your-users-happy/](https://florimond.dev/en/posts/2018/08/restful-api-design-13-best-practices-to-make-your-users-happy/)

## DB schema 설계

필요한 테이블을 설계해보았다. 지금은 프로토타입이라 유저 테이블에 id와 nickname만 있으면 된다. 여담이지만 userId가 너무 헷갈린다. 아이디/패스워드의 아이디와 auto increment는 스키마의 아이디.. 이걸 foreign key로 연결하면 더 헷갈린다. 고민을 더 해봐야겠다.

<img width="903" alt="image" src="https://user-images.githubusercontent.com/50068946/169672766-4b772518-b382-4899-b6cc-53faf5e72ac4.png">

## DB docker로 띄우기

```Dockerfile
FROM mysql:5.7

COPY ./src/loaders/sql/create_table.sql /docker-entrypoint-initdb.d

EXPOSE 3306 
```

나중에 따로 DB를 따로 띄워야겠다고 생각은 하지만 일단은 테스트를 해야 하니 로컬에 띄워본다. mysql Dockerfile을 작성해보았다 (환경변수가 없는 이유는 docker-compose에 작성했기 때문이다). 하지만 workbench로 확인해보니 테이블이 생성 되지 않았다. 

**가설1**
테이블 초기화 하는 곳이 /docker-entrypoint-initdb.d가 아닐 것이다 -> 공문(공식문서)을 확인해보니 경로는 맞았다
**가설2**
create_table.sql 파일이 복사가 잘 안 됬을 것이다 -> exec로 직접 확인해보니 파일은 잘 복사되어 있었다

모든 가설이 틀려서 그냥 `docker mysql init script` 이런 식으로 검색했다. 보니 내 도커파일과 비슷하지만 다른 점이 하나 있었다. 나는 COPY를 사용했지만 다들 ADD를 사용했다. 둘 다 파일 추가하는게 아닌가? 궁금해서 두 명령어의 차이를 검색해보았다. 

- [https://www.geeksforgeeks.org/difference-between-the-copy-and-add-commands-in-a-dockerfile/#:~:text=COPY%20is%20a%20docker%20file,directories%20into%20a%20Docker%20image.&text=It%20only%20has%20only%20one,copy%20files%20from%20a%20URL.](https://www.geeksforgeeks.org/difference-between-the-copy-and-add-commands-in-a-dockerfile/#:~:text=COPY%20is%20a%20docker%20file,directories%20into%20a%20Docker%20image.&text=It%20only%20has%20only%20one,copy%20files%20from%20a%20URL.)

**COPY <src> <dest>**
- 로컬에 있는 파일이나 디렉토리를 도커 이미지에 복사한다

**ADD <src> <dest>**
- 로컬이 아닌 URL을 적어도 된다
- tar 압축파일을 풀 수 있다

그러므로 로컬파일을 복사할 때는 COPY를 사용하는게 명시적이다. 그럼 COPY와 ADD의 문제는 아닌 것 같았다. (그냥 복사방식의 차이일테니) 실제로 ADD로 돌려봤지만 이게 문제는 아니었다. 해결은 못했지만 지식은.. 늘었다. 그래서 그냥 초기화 안된다고 검색해보았다.

- [https://stackoverflow.com/questions/38504257/mysql-scripts-in-docker-entrypoint-initdb-are-not-executed](https://stackoverflow.com/questions/38504257/mysql-scripts-in-docker-entrypoint-initdb-are-not-executed)

나랑 비슷한 사람이다. 나도 초기화가 안 된다.. 알고보니 mysql 컨테이너를 띄울 때 `/var/lib/mysql`이 존재하는지 않는지 확인한다. 만약 존재하지 않는다면 sql 파일을 실행한다! 그래서 사람들이 volume 연결을 했었구나. mysql 도커 레포를 열어보면 `docker-entrypoint.sh`가 있다. [파일을 보면](https://github.com/docker-library/mysql/blob/c96b0f7f58d48590d054952bc1e77d1f57d32452/5.7/docker-entrypoint.sh#L227) 만약 `$DATADIR/mysql`가 존재하면 데이터베이스 초기화를 하지 않는다! 그래서 일단 `/var/lib/mysql`를 익명 볼륨으로 감싸놓고 나중에 프로젝트 잘 돌아가는 거 확인하면 named 볼륨 설정한 다음 db 날리는 스크립트를 추가해야겠다. 

익명 볼륨을 설정했다! 테스트를 위해 테이블을 변경해보았다. 만약 볼륨 설정이 잘 됐다면 테이블을 변경하더라도 잘 돌아갈 것이다. 하지만 변화가 없었다. 익명 볼륨 초기화가 안 됐나 싶었는데 생각해보니 docker-compose down -v로 볼륨까지 같이 삭제하도록 해야 했었다. 하지만 그래도 동작하지 않았다. 생각해보니 이미지를 다시 빌드했어야 했다. docker-compose up --build로 도커에 변경사항이 있을 시 이미지를 다시 빌드하도록 했다. 이제 초기화는 잘 동작한다. (드디어)

## DB pool

예전에 db 접근 시 pool을 미리 만들어둔다는 개념을 들었었다. 마찬가지로 express에도 pool이 있지 않을까 싶어서 찾아봤는데 있었다.

- https://codeforgeek.com/nodejs-mysql-tutorial/ 

위 블로그 글을 참고해서 구현했다. 나중에 db 동시 접속이 가능한지 확인해봐야겠다.

## Error Handling

문제가 있었다. 뭔가 프론트에서 인자를 잘못 넘기는 경우 400을 리턴해야 하는데 지금은 서버가 바로 죽어버린다. 바로바로~ 에러 헨들링을 하지 않았다. express에는 에러를 어떻게 잡나 싶었다. 

- [https://www.tutorialspoint.com/expressjs/expressjs_error_handling.htm](https://www.tutorialspoint.com/expressjs/expressjs_error_handling.htm)

middleware로 등록해서 사용한다. 어떻게 구현하는지는 알겠는데 잘 구현을 하고 싶었다.

- [https://www.toptal.com/nodejs/node-js-error-handling](https://www.toptal.com/nodejs/node-js-error-handling)

그래서 위 글을 찬찬히 읽어보았다. 

_In particular, Node.js developers sometimes find themselves working with not-so-clean code while handling various kinds of errors, incorrectly applying the same logic everywhere to deal with them._

공감이 된다.. 글에서 에러는 운영시 에러와 프로그래머 에러를 나누고 있다. 운영 에러는 자연스러운 에러인 반면 프로그래머 에러는 개발자들에 의해 발생한 에러이다. 아무튼 글 따라 에러 클래스를 따로 만들어서 구현했다. 이것 만들면서도 에러 코드는 어느 폴더에 넣지? http status code 상수들은 어느 파일에 넣지 엄청 고민했다. 이런 자잘한 구조가 난 너무 어렵다.. 결국 깃허브에 다른 사람 코드 검색해서 괜찮아보이는 구조를 따라했다. 

운영상 에러 (파라미터가 잘못되는 경우 등)이면 에러코드와 에러 메시지를 리턴하고 프로그래머 에러라면 바로 서버를 죽여서 내 문제인 걸 알 수 있게 변경했다. 

<!--

## 로그인

로그인이 이리 어려운 기능인 줄 몰랐다. 정확히는 로그인 상태를 유지하는게 어려웠다. 마음만 같아서는 사용자들이 매번 아이디와 비밀번호를 입력하게 하고 싶었다. 하지만 차마 그럴 수 없었다... 다른 토이프로젝트는 어떻게 했는지 궁금해서 지인들에게 물어봤는데, 그냥 하루마다 다시 로그인을 하게 했다. 쉽게 구현은 가능하겠지만 내가 하루마다 로그인을 해야 한다면 귀찮아서 접속을 안 할 것 같다. 그래서 결국은 엑세스 토큰과 리프레시 토큰을 사용해서 구현했다. 

- https://cotak.tistory.com/102
- https://tansfil.tistory.com/59
- https://kettan007.medium.com/json-web-token-jwt-in-node-js-implementing-using-refresh-token-90e24e046cf8

사용자 로그인 유지를 안 하면 어떻게 할까. 사용자는 로그인이 필요할 때마다 아이디와 비밀번호를 넘길 것이다. 그렇지 않다면 로그인 중이라고 어딘가에 기록을 해놔야 한다. 로그인 중이라고 기록해두는게 토큰이다. 그렇다면 한 달동안 로그인을 유지하고 싶으면 어떻게 할까. 토큰의 유효기간을 한 달로 잡으면 된다. 그런데 그동안 토큰이 유출된다면? 해커는 한 달동안 개인정보를 마음것 사용할 것이다. 유효기간을 짧게 잡는게 보안에 좋은데 짧게 잡으면 사용자는 불편하고.. 이런 경우 어떻게 해야 할까?

그래서 엑세스 토큰과 리프레시 토큰 개념이 나왔다. 

![image](https://user-images.githubusercontent.com/50068946/182164159-3e92ece9-953f-44a2-8b5d-9ad46450bc03.png)

<프론트 팀원에게 설명하기 위한 이미지>

## MVP 후기

MVP를 끝냈다!!!! 

- 개발 진행 과정 (일주일에 한 번 미팅)
- 협업 방식 (기획? 디자인?)
- 동료의 좋은 점! 처음 시도하는 거라도 잘 만든다, 디자인도 잘 한다, 일이 잘 굴러간다. 
- 빠르게 만들고 끝내려 했지만 완성본을 보니 더 잘 만들면 좋겠다 욕심 생김
- 너무너무 예쁨...... 프로젝트가 사랑스럽게 보임

-->

## 참고자료

- [express 참고](https://www.tutorialspoint.com/expressjs/index.htm)



