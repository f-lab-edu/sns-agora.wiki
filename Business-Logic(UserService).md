User 서비스에 대한 비즈니스 로직을 설명하는 공간입니다.

## 회원가입하기

AGORA 어플리케이션에 회원가입을 하는 API입니다. 

필수 파라미터 값들을 담아서 `POST`로 요청합니다. 응답은 HttpStatus 객체가 제공됩니다.

### :pushpin: 화면

![join](https://user-images.githubusercontent.com/54772162/85281048-4e643080-b4c4-11ea-8cbd-619a9fcc9079.JPG)

### :pushpin: Request

#### :white_check_mark: URL

~~~http
POST /users
Host: localhost.com
~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                                                  | Required |
| -------- | ------ | ------------------------------------------------------------ | :------: |
| userId   | String | 사용자 Id로써, 영문 소문자와 숫자의 조합으로 6~20자 이내로 작성해야만 합니다. |    O     |
| password | String | 비밀번호 영문 대소문자, 숫자, 특수문자를 각 1개씩 포함해야만 합니다.(8~12자 이내) |    O     |
| email    | String | 이메일을 입력합니다.                                         |    O     |
| name     | String | 사용자 이름을 입력합니다.                                    |    O     |
| nickname | String | 사용자  별칭을 입력합니다.                                   |    O     |
| birth    | Date   | 생년월일을 입력합니다.                                       |    X     |

#### :white_check_mark: Example

~~~json
{
	"userId":"test111",
	"password":"Test1234@@",
	"email":"test1@gmail.com",
	"name":"test1",
	"nickname":"hooligan",
	"birth":"2020-01-01"
}
~~~

### :pushpin: Response

* HttpStatus 201 CREATED

## 중복확인 하기

회원가입 시에 Database 내에 해당 Id가 존재하는지 여부를 확인하는 API입니다.

userId를 Requset Parameter에 담아서  `GET`으로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: Request

#### :white_check_mark: URL

~~~http
GET /users/?userId={userId}
Host: localhost.com
~~~

#### :white_check_mark: Parameter

| Name   | Type   | Description                 | Required |
| ------ | ------ | --------------------------- | :------: |
| userId | String | 중복확인을 위한 사용자 Id값 |    O     |

#### :white_check_mark: Example

~~~http
GET /users?userId=test123
~~~

### :pushpin: Response

* 성공: HttpStatus 200 OK
* 실패: HttpStatus 409 CONFLICT

### :pushpin: Request

#### :white_check_mark: URL

~~~http
POST /users
Host: localhost.com
~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                                                  | Required |
| -------- | ------ | ------------------------------------------------------------ | :------: |
| userId   | String | 사용자 Id로써, 영문 소문자와 숫자의 조합으로 6~20자 이내로 작성해야만 합니다. |    O     |
| password | String | 비밀번호 영문 대소문자, 숫자, 특수문자를 각 1개씩 포함해야만 합니다.(8~12자 이내) |    O     |
| email    | String | 이메일을 입력합니다.                                         |    O     |
| name     | String | 사용자 이름을 입력합니다.                                    |    O     |
| nickname | String | 사용자  별칭을 입력합니다.                                   |    O     |
| birth    | Date   | 생년월일을 입력합니다.                                       |    X     |

#### :white_check_mark: Example

~~~json
{
	"userId":"test111",
	"password":"Test1234@@",
	"email":"test1@gmail.com",
	"name":"test1",
	"nickname":"hooligan",
	"birth":"2020-01-01"
}
~~~

### :pushpin: Response

* 성공: HttpStatus 201 CREATED

