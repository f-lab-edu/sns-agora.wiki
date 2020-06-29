User API에 대한 설명을 작성하는 공간입니다.

[1. 회원가입하기](#회원가입하기)   
[2. 중복확인하기](#중복확인-하기)    
[3. 로그인 하기](#로그인-하기)  
[4. 로그아웃 하기](#로그아웃-하기)   
[5. 프로필 수정하기](#프로필-수정하기)  
[6. 패스워드 변경하기](#패스워드-변경하기)  
[7. 프로필 조회하기](#프로필-조회하기)  
[8. 회원 탈퇴하기](#회원-탈퇴하기)  
 
## 회원가입하기

AGORA 어플리케이션에 회원가입을 하는 API입니다. 

필수 파라미터 값들을 담아서 `POST`로 요청합니다. 응답은 HttpStatus 객체가 제공됩니다.

### :pushpin: 화면

![join](https://user-images.githubusercontent.com/54772162/85281048-4e643080-b4c4-11ea-8cbd-619a9fcc9079.JPG)

### :pushpin: Request

#### :white_check_mark: URL

~~~http
POST /users
Host: localhost:8080
~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                                                  | Required |
| -------- | ------ | ------------------------------------------------------------ | :------: |
| userId   | String | 사용자 Id로써, 영문 소문자와 숫자의 조합으로 6~20자 이내로 작성해야만 합니다. |    O     |
| password | String | 비밀번호는 영문 대소문자, 숫자, 특수문자를 각 1개씩 포함해야만 합니다.(8~12자 이내, 사용 가능한 특수문자: ~!@#$%^&*()_+) |    O     |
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
Host: localhost:8080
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

## 로그인 하기

사용자 인증을 하는 API입니다.

userId와 password를 에 담아서  `POST`로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: 화면

![login](https://user-images.githubusercontent.com/54772162/85303598-ab241300-b4e5-11ea-9f81-6140f24e3681.JPG)

### :pushpin: Request

#### :white_check_mark: URL

~~~http
POST /users/login
Host: localhost:8080
~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                               | Required |
| -------- | ------ | ----------------------------------------- | :------: |
| userId   | String | Login 하고자 하는 User의 Id를 입력합니다. |    O     |
| password | String | Id에 대응하는 Password를 입력합니다.      |    O     |


#### :white_check_mark: Example

~~~json
{
    "userId":"test111",
    "password":"Test1234@@",
}
~~~

### :pushpin: Response

* 성공: HttpStatus 200 OK
* 실패: HttpStatus 400 Bad_REQUEST

## 로그아웃 하기

인증된 사용자의 세션 객체를 무효화하는 API입니다.

별도의 파라미터가 존재하지 않으며 `POST`로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: Request

#### :white_check_mark: URL

~~~http
POST /users/logout
Host: localhost:8080
~~~

### :pushpin: Response

* 성공: HttpStatus 204 NO_CONTENT

## 프로필 수정하기

등록된 User의 프로필 정보를 수정하는 API입니다.

User Profile에 업데이트할 내용을 RequestBody에 담아서 `PUT`으로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: 화면

![profile_update](https://user-images.githubusercontent.com/54772162/85312789-4ae79e00-b4f2-11ea-8212-aaa878c6b3b6.JPG)



### :pushpin: Request

#### :white_check_mark: URL

 ~~~http
PUT /users/account
Host: localhost:8080
 ~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                   | Required |
| -------- | ------ | ----------------------------- | :------: |
| nickname | String | 수정할 nickname을 입력합니다. |    X     |
| email    | String | 수정할 email을 입력합니다.    |    X     |
| birth    | date   | 수정할 생년월일을 입력합니다. |    X     |

#### :white_check_mark: Example

~~~json
{
    "email":"test2@gmail.com",
    "nickname":"test2",
    "birth":"2020-01-30"
}
~~~

### :pushpin: Response

* 성공: HttpStatus 200 OK

## 패스워드 변경하기

등록된 User의 패스워드를 수정하는 API입니다.

User Profile에 업데이트할 내용을 RequestBody에 담아서 `PUT`으로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: 화면

![password_update](https://user-images.githubusercontent.com/54772162/85314976-36f16b80-b4f5-11ea-94f8-3597f19d9c49.JPG)

### :pushpin: Request

#### :white_check_mark: URL

 ~~~http
PUT /users/account/password
Host: localhost:8080
 ~~~

#### :white_check_mark: Parameter

| Name            | Type   | Description                                                  | Required |
| --------------- | ------ | ------------------------------------------------------------ | :------: |
| currentPassword | String | 올바른 User인지 확인을 위한 password를 입력합니다.           |    O     |
| newPassword     | String | 수정할 password를 입력합니다. 비밀번호는 영문 대소문자, 숫자, 특수문자를 각 1개씩 포함해야만 합니다.(8~12자 이내, 사용 가능한 특수문자: ~!@#$%^&*()_+) |     O     |

#### :white_check_mark: Example

~~~json
{
    "currentPassword":"Test1234@@",
    "newPassword":"Test1234!!"
}
~~~

### :pushpin: Response

* 성공: HttpStatus 200 OK

## 프로필 조회하기

타깃 User의 프로필을 조회하는 API입니다.

타깃 유저의 Id를 PathVariable로 받아서 `GET`으로 요청합니다. 응답은 HttpStatus 객체와 UserProfile 객체가 반환됩니다.
Profile에 이미지 첨부는 추가 작업 예정입니다.

### :pushpin: 화면

![profile_page](https://user-images.githubusercontent.com/54772162/85385439-47e5bf80-b57d-11ea-8cf5-76e2fb269a76.JPG)

### :pushpin: Request

#### :white_check_mark: URL

 ~~~http
GET /users/{targetId}
Host: localhost:8080
 ~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                             | Required |
| -------- | ------ | --------------------------------------- | :------: |
| targetId | String | 조회하고자 하는 User의 Id를 입력합니다. |    O     |

#### :white_check_mark: Example

~~~http
GET http://localhost:8080/users/test123
~~~

### :pushpin: Response

* 성공: HttpStatus 200 OK

| Name     | Type   | Description                                  |
| -------- | ------ | -------------------------------------------- |
| id       | int    | Database에 저장된 User의 Index를 나타냅니다. |
| nickname | String | User가 지정한 nickname을 의미합니다.         |
| email    | String | User가 지정한 email 정보를 의미합니다.       |
| birth    | Date   | User의 생년월일 정보를 의미합니다.           |

#### :white_check_mark: Example

~~~json
{
    "id":"1",
    "nickname":"test1",
    "email":"test1@gmail.com",
    "birth":"2020-01-01"
}
~~~

## 회원 탈퇴하기

사용자 탈퇴를 처리하는 API입니다.

password 인증을 하고 회원 탈퇴를 진행해야 하기 때문에 password를 RequestBody로 받아서 `DELETE`로 요청합니다. 응답은 HttpStatus 객체가 반환됩니다.

### :pushpin: 화면

![setting](https://user-images.githubusercontent.com/54772162/85410095-9d33c800-b5a1-11ea-96b1-8e5b8413b4b2.JPG)

### :pushpin: Request

#### :white_check_mark: URL

 ~~~http
DELETE /users/account
Host: localhost:8080
 ~~~

#### :white_check_mark: Parameter

| Name     | Type   | Description                                 | Required |
| -------- | ------ | ------------------------------------------- | :------: |
| password | String | 비밀번호 인증을 위한 password를 입력합니다. |    O     |

#### :white_check_mark: Example

~~~json
{
    "password":"Test1234@@"
}
~~~

### :pushpin: Response

* 성공: HttpStatus 204 NO_CONTENT
* 실패: HttpStatus 400 BAD_REQUEST
