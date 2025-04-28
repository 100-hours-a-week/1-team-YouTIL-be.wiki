# API 명세서
https://docs.google.com/spreadsheets/d/14xPnrW6YOOexlFOxxHSQ19Jm4NropFasXRhBX-RRaTM/edit?gid=0#gid=0

# Best Practice

## 1. 엔드포인트 설계 원칙

1. URL은 kebab-case로 표현합니다.
    1. ex  /api/v1/word1-word2
2. **리소스 명명은 명사 및 복수형으로 명명합니다.**
    - ex ) 
    /api/v1/users
    /api/v1/tils
3. 중첩 리소스로 계층적 구조를 표현합니다.
    - ex) 특정 커뮤니티 게시글의 댓글 조회
        
        /api/v1/community/{postId}/comments
        
## 2. HTTP 메서드 사용 규칙

1. 리소스 **조회**의 기능을 설계할 때는 **GET**을 사용합니다.
2. 리소스 **생성**의 기능을 설계할 때는 **POST**를 사용합니다.
3. 리소스의 **전체 수정**을 설계할 때는 **PUT**를 사용합니다.
4. 리소스의 **일부 수정**을 설계할 때는 **PATCH**를 사용합니다.
5. 리소스의 **삭제**를 설계할 때는 **DELETE**를 사용합니다.

## 3. 쿼리 파라미터 및 Path Variable 규칙

1. 쿼리 파라미터와 Path Variable 모두 camelCase로 표현합니다.
    1. ex)특정 유저의 방명록 조회
    /api/v1/users/{userId}/guestbooks?page=0&offset=20
2. 페이징 및 필터링은 쿼리 파라미터로 표현합니다.
    1. ex ) 커뮤니티 게시글 조회 
        
        /api/v1/community?category=”AI”&page=0&offset=20
        

## 4. 상태 코드 사용 기준

1. 성공 시
    1. 200 OK
        1. 요청 성공(조회, 수정, 삭제) 시 사용됩니다.
    2. 201 Created
        1. 생성 성공 시 사용됩니다.
        
2. 에러 시
    1. 400 Bad Request
        1. 유효하지 않은 요청 파라미터를 받았을 때 사용됩니다.
    2. 401 Unauthorized
        1. 엑세스 토큰이 존재하지 않을 때 사용됩니다. ( 로그인 필요)
    3. 403 forbidden
        1. 엑세스 토큰이 만료됬을 때 사용됩니다.
    4. 404 Not Found
        1. 리소스를 찾을 수 없을 때 사용됩니다.
    5. 500 Internal Server Error
        1. 서버 내부 오류에 대해 사용됩니다.

## 5. 요청 및 응답 구조

**공통**

응답 필드의 속성명은 camelCase로 표현합니다.

**성공 응답 구조**

```json
{
    "code": "200",
    "message": "성공했습니다.",
    "responseAt": "2025-04-21 17:08:43",
    "data": {},
    "success": true
}
```

실패 응답 구조

```json
{
    "code": "500",
    "message": "서버 내부 오류입니다.",
    "responseAt": "2025-04-21 17:08:43",
    "success": false
}
```

- code : 상태 코드입니다.
    - 실제 응답 코드와 동시에 클라이언트에게 명시적으로 상태 코드를 알리는 용도로 사용했습니다.
- message
    - API 응답에 대한 메시지 입니다.
- responseAt
    - API가 응답한 시각입니다.
- data
    - API 응답 성공시의 Response Body를 담고 있습니다.
    - API 응답 실패시엔 존재하지 않습니다.
- success : 실제 응답의 성공 여부입니다.
    - 상태 코드 외에도 클라이언트에게 명시적으로 성공 여부를 알리는 용도로 사용했습니다.

## 6. 인증 및 보안

**인증 방식**

- OAuth + JWT
    - 소셜 로그인(Github)를 통해 유저 정보를 얻은뒤, JWT 토큰을 생성해서 관리합니다.

엑세스 토큰 / 리프레시 토큰

- 엑세스 토큰의 만료 시간은 입니다.
- 리프레시 토큰의 만료 시간은 입니다.

**인증 헤더**

```json
Authorization: Bearer {token}
```

통신 방식

통신은 HTTPS로 강제합니다. 

## 7. API 버전 관리

URL버전

- /api/v1/… 를 통해 버전을 관리합니다.

## 8. 이미지 파일 처리

- Content-Type : multipart/form-data
    - 이미지 호스팅 : /api/v1/images ( POST )
        - 모든 이미지 파일은, 이미지 호스팅(S3)을 통해 업로드 후 URL를 응답받아 관리합니다.
- file의 최대 크기를 통해, 받을 수 있는 이미지의 크기를 지정합니다.
- 파일 확장자 검사를 통해, 이미지 파일만 업로드 되도록 처리합니다.