![image](https://github.com/user-attachments/assets/db610418-eb94-4f97-8c3e-ae0aa605ce6d)

## erd cloud : https://www.erdcloud.com/d/fmghTSSZkqY7cL776

## 테이블 정의서 : https://www.notion.so/1da327b0321880ddb03ede8fe8f22f32?pvs=4

### users
- “YouTIL” 의 회원 정보를 담은 테이블입니다.
- 하나의 `User`는 여러개의 `TIL` 을 생성할 수 있기 때문에 `tils` 테이블과 `One To Many`  관계로 연결됩니다.
- 하나의 `User`는 여러개의 `방명록`을 생성할 수 있기 때문에, `guestbook` 테이블과 `One To Many`  관계로 연결됩니다.
- 하나의 `User`는 여러개의 `댓글`을 남길 수 있기 때문에. `comments` 테이블과 `One To Many` 관계로 연결됩니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | BIGINT<br>• BIGINT는 8바이트 정수형으로 약 9경까지 표현이 가능하여, 사용자 수가 많아져도 ID 충돌 없이 안정적으로 유지됩니다.<br>• UUID는 무작위성이 강해 보안에는 유리하지만, 문자열 기반이라 정렬 성능이 떨어지고 인덱스 크기가 커지기 때문에 Auto Increment 정수형을 선택했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | • User 테이블의 PK입니다.<br>• guestbook, comments, tils 테이블의 FK로 사용됩니다. |
| email | VARCHAR(255)<br>• Email 최대 길이에 맞춰 255자로 설정했습니다. | • Unique<br>• Not NULL | • 로그인 및 GitHub 계정 연동 시 Email을 기반으로 사용자 식별을 합니다. |
| nickname | VARCHAR(50)<br>• GitHub 닉네임 최대 길이에 맞춰 50자로 설정했습니다. | • Unique<br>• Not NULL | • 커뮤니티 내 사용자 식별용 닉네임입니다.<br>• GitHub 계정 연동 시 닉네임을 가져옵니다. |
| profile_image_url | TEXT<br>• 이미지 URL이 255자를 초과할 수 있어 TEXT로 설정했습니다. | • Not NULL | • 초기 GitHub 로그인 시 프로필 이미지 링크를 저장합니다.<br>• 프로필 변경 시 업로드된 이미지 URL을 저장합니다. |
| description | VARCHAR(40)<br>• 자기소개 문구 최대 40자로 제한했습니다. | • NULL | • User의 간단한 자기소개 또는 상태 메시지를 저장합니다. |
| github_token | TEXT<br>• GitHub access token이 255자를 초과할 수 있어 TEXT로 설정했습니다. | • NULL | • GitHub OAuth 인증 후 발급받은 access token을 AES 대칭키 암호화 방식으로 저장합니다.<br>• 대칭키는 환경 변수로 안전하게 관리합니다.<br>• 일방향 해시(SHA-256, bcrypt)는 복호화가 불가해 사용하지 않았습니다.<br>• 비대칭키(RSA) 대신 서버 내부 로직 복호화에 적합한 AES를 선택했습니다. |
| upload_repository | VARCHAR(100)<br>• GitHub 레포지토리명 최대 길이에 맞춰 100자로 설정했습니다. | • NULL | • User가 TIL을 업로드할 GitHub 레포지토리명을 저장합니다. |
| status | ENUM("ACTIVE", "DEACTIVATE") | • Not NULL | • 유저 상태를 관리합니다.<br>• 30~60일 이후 스케줄러를 통해 삭제 관리됩니다. |
| created_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>• 생성 시각을 초 단위까지 저장합니다. | • NULL | • User가 회원가입한 시각을 저장합니다. |
| updated_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>• 수정 시각을 초 단위까지 저장합니다. | • NULL | • User가 프로필 수정 등 정보를 수정한 시각을 저장합니다. |
| deactivated_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>• 탈퇴 시각을 초 단위까지 저장합니다. | • NULL | • User가 탈퇴한 시각을 저장합니다. |


---

### guestbook

- `User`의 방명록 데이터를 담은 테이블입니다.
- 하나의 `User`는 여러개의 `방명록`을 생성할 수 있기 때문에, `user` 테이블과 `Many To One`  관계로 연결됩니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | BIGINT<br>• BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>• UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | ◦ `id` 는 Guest 테이블의 PK입니다. |
| owner_id | BIGINT | • FK<br>• NOT NULL<br>◦ 유저 없이는 방명록이 생성되지 않기 때문에, NOT NULL로 설정한다. | ◦ `owner_id`는 user 테이블을 참조하는 FK로, user 테이블의 PK입니다. |
| guest_id | BIGINT | • FK<br>• NOT NULL<br>◦ 유저 없이는 방명록이 생성되지 않기 때문에, NOT NULL로 설정한다. | ◦ `guest_id`는 user 테이블을 참조하는 FK로, user 테이블의 PK입니다. |
| top_guestbook_id | BIGINT | • FK<br>• Unique<br>• NULL | • `top_guestbook_id`는 자기 자신의 테이블을 참조하는 FK입니다.<br>• 방명록에는 하위 방명록을 작성할 수 있는데 저장된 데이터가 하위 방명록인 경우 top_guestbook_id를 통해 상위 방명록을 지정합니다. |
| content | VARCHAR(50)<br>◦ 방명록의 내용은 최대 50자 까지 작성할 수 있기 때문에, 크기를 50으로 설정했습니다. | • NOT NULL | • 방명록의 내용을 저장합니다. |
| status | ENUM("ACTIVE", "DELETE") | • Not NULL | • 방명록이 삭제되었는지 여부를 저장합니다. |
| created_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 생성 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 방명록이 생성된 시간을 저장합니다. |
| updated_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 수정 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 방명록이 수정된 시간을 저장합니다. |
| deleted_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 삭제 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 방명록이 삭제된 시간을 저장합니다. |

---
### tils

- “`users`”의 til 정보를 담은 테이블입니다.
- 하나의 `TIL`은 여러 개의 `댓글`을 가질 수 있기 때문에, `comments` 테이블과 `One To Many` 관계로 연결된다.
- 하나의 TIL 은 여러 개의 추천을 받을 수 있기 때문에, til_recommends 테이블과 One To Many 관계로 연결된다.
- 하나의 `TIL`은 여러 개의 면접을 가질 수 있기 때문에, `interviews` 테이블과 `One To Many` 관계로 연결된다.
- “`users`”의 til 정보를 담은 테이블입니다.
- 하나의 `TIL`은 여러 개의 `댓글`을 가질 수 있기 때문에, `comments` 테이블과 `One To Many` 관계로 연결됩니다.
- 하나의 TIL 은 여러 개의 추천을 받을 수 있기 때문에, til_recommends 테이블과 One To Many 관계로 연결됩니다.
- 하나의 `TIL`은 여러 개의 면접을 가질 수 있기 때문에, `interviews` 테이블과 `One To Many` 관계로 연결됩니다.
- tils 테이블에서 추천수, 댓글수, 조회수 는 초기에 mysql로 관리하고 후에 레디스 캐싱을 이용하여 관리할 예정입니다.
    - 게시글마다 자주 변경되고, 많이 조회되기 때문에 DB에 직접 접근하면 부하가 커지기 때문에 메모리 기반의 Redis 사용하는 것이 효율적이며 부하를 감소시킬 수 있습니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | BIGINT<br>• BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>• UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | ◦ `id` 는 tils 테이블의 PK입니다. |
| user_id | BIGINT | • FK<br>• Unique<br>• Not NULL | • `user_id`는 user 테이블을 참조하는 FK로, user 테이블의 PK입니다.<br>• TIL을 작성한 유저를 나타냅니다. |
| title | VARCHAR(40)<br>◦ TIL의 제목은 40자의 제한이 있기 때문에 타입도 40자로 제한합니다. | • Not NULL | • TIL의 제목에 해당합니다.<br>• 유저가 입력할 수 있습니다. |
| content | TEXT<br>• TIL의 내용은 ai 모델을 통해 커밋 기반으로 작성됩니다.<br>이때 생성되는 본문의 내용의 길이 제한은 없기 때문에 text로 관리할 예정입니다.<br>• varchar()을 적용한다면, 데이터가 테이블의 행 내에 직접 저장되지만, text는 실제 텍스트가 아닌 텍스트가 저장된 위치 포인터가 보관됩니다.<br>그렇기 때문에 대용량 데이터를 관리하기에 최적화 되어 있습니다. | • Not NULL | • 커밋 기반으로 생성된 TIL 본문 내용이 작성됩니다. |
| is_display | BOOLEAN<br>• 공유하는지에 대한 플래그를 저장합니다. true는 퍼블릭, false는 프라이빗입니다. | • NOT NULL | • TIL을 커뮤니티에 업로드하는지 여부를 판별합니다. |
| category | VARCHAR(50) | • NOT NULL | • 해당 TIL의 카테고리를 지정하는 값입니다.<br>• 확장성을 대비해 ENUM에서, VARCHAR 타입으로 변경해, 추가 카테고리에도 유연하게 대처하도록 했습니다. |
| tag | TEXT<br>• 상호작용이 되지는 않기 때문에 리스트 배열로 처리할 예정입니다. | • NOT NULL | • 해당 TIL의 관련 해시태그를 저장합니다.<br>• 최소 1개에서 3개까지 저장되며, 한 개당 3자에서 20자까지 저장됩니다. |
| commit_repository | VARCHAR(100)<br>• 깃허브 레포지토리명이 최대 100자이기 때문에 100자로 설정하였습니다. | • NOT NULL | • TIL을 생성할 때 커밋을 가져온 레포지토리를 저장합니다. |
| is_uploaded | BOOLEAN | • NOT NULL<br>기본값 FALSE | • 해당 TIL을 깃허브에 업로드 했는지 여부를 저장합니다. |
| recommend_count | INTEGER | • NOT NULL (기본값 0) | • 커뮤니티에 업로드한 TIL의 추천수를 저장합니다.<br>• TIL 추천과 관련된 til_recommends 테이블이 존재하지만, 매번 테이블을 조회하고 count 하는것이 비효율적이라고 생각하여 넣게 되었습니다. |
| visited_count | INTEGER | • NOT NULL (기본값 0) | • 커뮤니티에 업로드한 TIL의 조회수를 저장합니다. |
| comments_count | INTEGER | • NOT NULL (기본값 0) | • 커뮤니티에 업로드한 TIL의 댓글수를 저장합니다. |
| status | ENUM("ACTIVE", "DELETE") | • NOT NULL | • TIL의 삭제 여부를 저장합니다. |
| created_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 생성 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL을 생성한 시각을 저장합니다. |
| updated_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 수정 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL을 수정한 시각을 저장합니다. |
| deleted_at | DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 삭제 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL이 삭제된 시각을 저장합니다. |

---

### comments

- TIL 게시글의 댓글을 담은 테이블입니다.
- TIL 게시글의 댓글을 담은 테이블입니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | • BIGINT<br>◦ BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>◦ UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • NOT NULL<br>• PK<br>• UNIQUE<br>• Auto Increment | • `id` 는 `comments` 테이블의 PK 입니다. |
| user_id | • BIGINT | • FK<br>• NOT NULL<br>◦ 유저 없이는 댓글이 생성되지 않기 때문에, NOT NULL로 설정합니다. | • `user_id`는 user 테이블을 참조하는 FK로, user 테이블의 PK입니다. |
| til_id | • BIGINT | • FK<br>• NOT NULL<br>◦ TIL 게시글 없이는 댓글이 생성되지 않기 때문에, NOT NULL로 설정합니다. | • `til_id` 는 tils 테이블을 참조하는 FK로, tils 테이블의 PK입니다. |
| top_comment_id | • BIGINT | • FK<br>• Unique<br>• NULL | • `top_comment_id`는 자기 자신의 테이블을 참조하는 FK입니다.<br>• 댓글에는 하위 댓글을 작성할 수 있는데 저장된 데이터가 하위 댓글인 경우 top_comment_id를 통해 상위 댓글을 지정합니다. |
| content | • VARCHAR(50)<br>◦ 댓글은 최대 50자까지 작성이 가능하기 때문에 50자로 제한하였습니다. | • NULL | • 댓글 내용을 저장합니다. |
| status | • ENUM("ACTIVE", "DELETE") | • Not NULL | • 댓글의 삭제 여부를 저장합니다. |
| created_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 생성 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 댓글을 생성한 시각을 저장합니다. |
| updated_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 수정 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 댓글을 수정한 시각을 저장합니다. |
| deleted_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 삭제 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 댓글을 삭제한 시각을 저장합니다. |

---

### til_recommends

- 하나의 TIL 에 대해 추천한 기록을 저장하는 테이블입니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | • BIGINT<br>◦ BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>◦ UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | • `id` 는 til_recommends 테이블의 PK입니다. |
| til_id | • BIGINT | • FK<br>• NOT NULL<br>◦ TIL 없이는 해당 TIL에 대한 추천이 생성되지 않기 때문에 Not NULL 로 설정합니다. | • `til_id`는 tils 테이블을 참조하는 FK로, tils 테이블의 PK입니다. |
| user_id | • BIGINT | • FK<br>• NOT NULL<br>◦ User 없이는 해당 TIL에 대한 추천이 생성되지 않기 때문에 Not NULL 로 설정합니다. | • `user_id` 는 users 테이블을 참조하는 FK로, users 테이블의 PK입니다. |
| created_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 생성 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • 추천이 기록된 시각을 기록합니다. |

---

### interviews

- TIL을 기반으로 생성한 면접 질문 데이터를 담은 테이블입니다.
- 하나의 면접 데이터가 생성될 때 하위 질문을 3개 이상 생성할 수 있기 때문에,  `interview_question`테이블과 `One To Many`  관계로 연결됩니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | • BIGINT<br>◦ BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>◦ UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | • `id` 는 interviews 테이블의 PK로, `interview_question` 의 FK 로써 사용됩니다. |
| til_id | • BIGINT | • FK<br>• Unique<br>• NOT NULL<br>◦ TIL 없이는 면접이 생성되지 않기 때문에 Not NULL 로 설정합니다. | • `til_id`는 tils 테이블을 참조하는 FK로, tils 테이블의 PK입니다. |
| title | • VARCHAR(40)<br>◦ 면접 질문의 제목은 최대 40의 크기로 생성되기 때문에 크기를 40으로 설정했습니다. | • Not NULL | • 면접 질문의 제목을 저장합니다. |
| level | • ENUM('EASY','NORMAL','HARD') | • Not NULL | • 해당 면접 질문의 난이도를 저장합니다. |
| status | • ENUM('ACTIVE','DELETED') | • Not NULL | • 면접의 삭제 여부를 저장합니다. |
| created_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 생성 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL을 기반으로 면접 질문을 생성한 시각을 저장합니다. |
| updated_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 수정 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL을 기반으로 면접 질문을 수정한 시각을 저장합니다. |
| deleted_at | • DATETIME(YYYY-MM-DD HH:MM:SS)<br>◦ 삭제 시각을 민감하게 관리하기 위해, 초까지 저장합니다. | • NULL | • TIL을 기반으로 면접 질문을 삭제한 시각을 저장합니다. |


### interview_questions

- 면접 질문의 하위 면접 정보를 담은 테이블입니다.
- 하나의 면접 질문은 3개 이상의 면접 질문을 생성할 수 있기 때문에, interviews 테이블과 `One To Many`  관계로 연결됩니다

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | • BIGINT<br>◦ BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>◦ UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | `id` 는 interview_questions 테이블의 PK입니다. |
| interview_id | BIGINT | • FK<br>• Not NULL<br>◦ 면접 질문 없이는 하위 질문이 생성되지 않기 때문에, NOT NULL이다. | `interview_id`는 interviews 테이블을 참조하는 FK로, interviews 테이블의 PK입니다. |
| question | • TEXT<br>◦ 하위 면접 질문의 제목의 길이는 이론상 255자를 넘길 수 있기 때문에. TEXT로 설정했습니다. | • Not NULL | 하위 면접 질문의 제목을 저장합니다. |
| answer | • TEXT<br>◦ 하위 면접 질문의 답안의 길이는 이론상 255자를 넘길 수 있기 때문에. TEXT로 설정했습니다. | • Not NULL | 하위 면접 질문에 대한 모범 답안을 저장합니다. |

---

### news

- 매일 요약된 뉴스 데이터들을 담은 테이블입니다.
- 다른 테이블과 관계 없이 독립적인 테이블입니다.

| 컬럼명 | 타입 | 제약조건 | 기능적 역할 |
| --- | --- | --- | --- |
| id | • BIGINT<br>◦ BIGINT는 8바이트 정수형으로 약 9경 까지 표현이 가능하기 때문에, 사용자가 많아져도 ID 충돌없이 안정적으로 유지가 가능하기 때문에 PK는 BIGINT로 했습니다.<br>◦ UUID를 사용하면 무작위성이 강해, 보안은 좋지만, 문자열 기반인지라, 정렬 성능에 불리하고 인덱스 크기도 커지기 때문에 Auto Increment 기반의 정수형으로 정했습니다. | • PK<br>• Unique<br>• Auto Increment<br>• Not NULL | `id` 는 news 테이블의 PK입니다. |
| title | VARCHAR(100)<br>뉴스API에서 제목의 길이는 최대 100자까지 이기 때문에 100자로 설정했습니다 | • Not NULL | 뉴스의 제목을 저장합니다. |
| thumbnail | • TEXT<br>◦ 썸네일 이미지 링크는 255자를 넘길 수 있기 때문에 TEXT로 설정했습니다. | • Not NULL | 뉴스의 썸네일을 저장합니다. |
| content | • TEXT<br>◦ 뉴스의 요약 데이터는 이론상 255자를 넘길 수 있기 때문에 TEXT로 설정했습니다. | • Not NULL | 뉴스의 요약 데이터를 저장합니다. |
| origin_url | • TEXT<br>◦ 뉴스의 원본 링크는 이론상 255자를 넘길 수 있기 때문에 TEXT로 설정했습니다. | • Not NULL | 뉴스의 원본 링크를 저장합니다. |
| created_at | • DATETIME<br>◦ 뉴스가 생성된 시각을 정확하게 기록하기 위해 DATETIME 타입을 사용했습니다. | • Not NULL | 뉴스가 생성된 시각을 저장합니다. |

---

## 설계 근거 및 향후 확장성

---

1. 테이블 관계 및 설계근거
    1. users - tils
        1. One To Many
            1. 유저 한명은 여러개의 TIL 을 생성할 수 있습니다. 반면에 TIL 하나는 한명의 유저에게 종속됩니다.  그렇기에 users 테이블과 tils 테이블의 관계는 1: M , M:1 관계입니다. 
    2. users - guestbook
        1. One To Many
            1. 유저 한명은 여러개의 방명록을 작성할 수 있습니다. 반면에  하나의 방명록은 한명의 유저에게 종속됩니다.  그렇기에 users 테이블과 guestbook 테이블의 관계는 1: M , M:1 관계입니다. 
    3. tils - comments
        1. One To Many
            1. TIL 하나에 댓글을 여러개 작성할 수 있습니다. 반면에  하나의 고유한 댓글은 하나의 TIL에 종속 됩니다.  그렇기에 tils  테이블과 comments 테이블의 관계는 1: M , M:1 관계입니다. 
    4. users - comments
        1. One To Many
            1. 유저 한명은 여러개의 댓글을 작성할 수 있습니다. 반면에  하나의 댓글은 한명의 유저에게 종속 됩니다.  그렇기에 users 테이블과 comments 테이블의 관계는 1: M , M:1 관계입니다. 
    5. tils - til_recommends
        1. One To Many
            1. 하나의 TIL 은 여러개의 추천을 받을 수 있습니다. 반면에 하나의 고유한 TIL 추천은 하나의 TIL에 종속 됩니다. 그렇기에  tils  테이블과 til_recommends 테이블의 관계는 1: M , M:1 관계입니다. 
    6. users - till_recommends
        1. One To Many
            1. 한 유저는 여러개의 게시물에 대해 추천을 남길 수 있습니다. 반면에 하나의 고유한 TIL 추천은 한명의 유저에 대해 종속됩니다. 그렇기에 users 테이블과 til_recommends의 관계는 1: M, M:1 관계입니다.
    7. tils - interviews
        1. One To Many
            1. TIL 하나에 면접 질문을 여러개 생성할 수 있습니다. 반면에 하나의 고유한 면접 질문은 하나의 TIL 을 기반으로 생성됩니다. 그렇기에 tils 테이블과 interviews 테이블의 관계는 1: M , M : 1입니다.
    8. interviews - interview_questions
        1. One To Many
            1. 면접질문 하나는 하위 면접 질문을 최소 3개 이상 생성할 수 있습니다. 반면에 하나의 고유한 하위 면접 질문은 하나의 면접질문에 종속됩니다. 그렇기에 interviews 테이블과 interview_questions 테이블의 관계는 1: M , M : 1입니다.
2. 인덱스 설계
    1. 인덱스는 다음과 같은 기준으로 우선적으로 정하기로 했습니다.
        1. 카디널리티가 높은 컬럼 (중복도가 낮음)
        2. 선택도가 낮은 컬럼
        3. 조회 빈도가 높은 컬럼
        4. 수정 빈도가 낮은 컬럼
    2. 그렇기에 각 테이블에 다음과 같은 컬럼을 인덱스로 정했습니다.
        1. users
            1. email
                1. 유저 별로 유일하기 때문에 중복이 없어, 카디널리티가 높습니다. 
                2. 소셜 로그인 시 email을 이용하여 기존 가입이 되어있는지 체크하기 때문에 조회 빈도 또한 높습니다.
                3. 깃허브 로그인 시 가입되어있는 이메일을 가져오는 것 이므로, 수정 빈도가 낮습니다. 
            
        2. tils
            1. user_id(FK)
                1. 마이페이지에서 해당 유저의 TIL 리스트 조회에서 사용 되기 때문에 조회 빈도가 높습니다.
                2. FK이므로 변경이 거의 없기 때문에, 수정빈도가 낮습니다.
            2. (status, category, is_shared)
                1. 커뮤니티에서 카테고리 별 조회를 할 때 삭제 여부 + 카테고리 + 공유 여부 조합이 사용됩니다. 
                2. 선택도는 낮지만(데이터가 많지만), 조합 조건으로  활용시 선택도가 높아지므로(복합조건이므로 데이터가 적어지므로), 복합인덱스로 성능을 향상 시킬 수 있습니다.
                3. 카테고리와 공유 여부는 생성될때만 선택할 수 있고 수정은 불가능하기 때문에, 수정 빈도가 낮습니다.
            3. created_at 
                1. 게시물 정렬은 항상 최신 순으로 정렬되기 때문에  조회 빈도가 높습니다.
                
        3. comments
            1. (till_id, status)
                1. 특정 TIL에 달린 삭제 되지 않는 댓글만 조회할 때 사용됩니다.
                2. 조합 조건 필터링이 빈번하기 때문에, 복합인덱스로 처리하여 성능을 향싱 시킬 수 있습니다.
            2. created_at
                1. 댓글 정렬은 항상 최신 순으로 정렬되기 때문에  조회 빈도가 높습니다.
                
        4. till_recommends
            1. (till_id,user_id)
                1. 중복 추천 여부 확인을 위해 복합 인덱스를 설정했습니다.
                2. 유저 당 해당 TIL에 2번 이상 추천을 할수 없기 때문에 중복도가 낮아 카디널리티가 높습니다.
                
        5. guestbook
            1. user_id
                1. 유저별 방명록 필터링에 활용되기 때문에, 조회빈도가 높습니다.
            2. top_guestbook_id
                1. 대댓글 트리구조에서, 자기 참조 FK로, 특정 부모 방명록의 자식들을 찾을 때 성능향상을 위해 설정했습니다.
                
        6. interviews
            1. (til_id, status)
                1. 특정 TIL의 활성된 면접 질문 조회 용도로, 조회 빈도가 높습니다.
                2. 선택도는 낮지만(데이터가 많지만), 조합 조건으로  활용시 선택도가 높아지므로(복합조건이므로 데이터가 적어지므로), 복합인덱스로 성능을 향상 시킬 수 있습니다.
                
        7. intervies_questions
            1. interview_id
                1. 면접 질문의 질문 리스트 조회시, FK를 활용해서 조회 하기 때문에, 조회빈도가 높습니다.
                2. FK이기 때문에 수정이 거의 없습니다.
        8. news
            1. created_at
                1. 뉴스데이터는 최신순으로 오름차 정렬되기 때문에 조회 빈도가 높습니다.
                 
3. 정규화/ 반정규화
    1. tils 테이블 : recommend_count, comments_count, visited_count 컬럼을 반정규화하여 유지
        1. 컬럼으로 두지 않고, 실시간으로 계산할 수 있지만 게시물 목록 조회 시 매번 카운트를 계산하는 비용을 줄이고 응답 속도를 향상 시키기 위해 반정규화를 사용하였습니다.
    2. tils 테이블 : tag
        1. tag라는 테이블을 따로 둘 수 있지만, 현재는 `tils` 테이블내의 컬럼으로 관리하고 있습니다
        2. 현재는 tag는 메인페이지의 TIL 목록과 커뮤니티 TIL 목록에 노출됩니다. 또한 검색, 집계 기능이 없으며 중복도 허용합니다.  그렇기 때문에 정규화 하지 않았을 때, 구현이 간단하고, JOIN 없이 조회할 수 있기 때문에 속도가 빠릅니다. 
4. 식별 관계 / 비 식별 관계
    1. 저희 ERD에서는 모든 테이블의 관계를 비 식별로 설정했습니다. 이유는 다음과 같습니다.
        1. 복합 키로 인한 관리 복잡도를 방지 하기 위해서 입니다.
            1. 식별관계는 부모 테이블의 FK를 자식 테이블의 PK로 지정하는 관계입니다. 그렇기에 PK가 복합키가 될 가능성이 있습니다. 
            예를 들어 저희의 til_recommends 테이블과 tils 테이블이 식별관계라면, til_id 와 user_id가 복합 키로 PK가 될 것입니다. 
            2. 복합 키는 모든 FK 에 연결될 때도, 해당 키 전체를 참조해야합니다. 그렇기에 JOIN 시 복잡성이 커지고, ORM 사용 시 번거로워집니다.
        2. 테이블간의 독립성을 높이기 위해서 입니다.
            1. 비 식별 관계를 사용하면, 자식 테이블의 PK를 독립적으로 유지 할 수 있습니다.
            2. 예를 들어 tils, comments, interviews는 각각 id라는 독립된 PK를 가지고 있으면서, user_id, til_id 등으로 부모와 연결됩니다. 그렇기에 테이블 간의 결합도를 낮출 수 있어, 개별 삭제, 수정, 삽입에 유연합니다.
5. 소프트 딜리트 / 하드 딜리트
    1. user, guestbook, tils, comments, interview 테이블은 소프트 딜리트를 상정하고 있습니다. 이유는 다음과 같습니다.
        1. 관계 무결성과 데이터 참조 보호를 위해서
            1. 실제 서비스에서는 하나의 엔티티 삭제가 다수의 연관 데이터를 연쇄적으로 삭제하게 됩니다.
                
                예를 들어, 유저가 탈퇴할 경우 해당 유저의 TIL, 면접 질문, 댓글, 방명록 등 모든 연관 데이터를 함께 삭제해야 관계 무결성이 유지됩니다.
                
            2. 특히 방명록은 자기참조 관계(상위-하위 방명록 구조) 를 가지기 때문에, 단일 레코드 삭제 시 하위 트리 전체를 재귀적으로 제거해야 하며, 이 과정은 로직이 복잡해질 뿐만 아니라 데이터 손실 위험이 커집니다.
            3. 이를 Hard Delete로 처리할 경우, FK 제약조건 위배가 발생할 수 있으며, 이를 막기 위해 CASCADE를 설정하더라도 예기치 않은 데이터 손실이 발생할 수 있어 비즈니스적으로 매우 위험합니다.
    2. 반면 til_recommends 테이블과 news 테이블은 하드 딜리트를 상정하고 있습니다. 이유는 다음과 같습니다.
        1. til_recommends는 TIL의 단순 추천 정보를 저장하고 있습니다.
        2. 추천 로직을 관리하는 방식은 Updated  방식(처음이라면 생성하고, 아니라면 update를 통해 flag 전환), insert/delete 방식(추천이면 생성, 추천 취소면 삭제 ) 로 나뉩니다. 
        그중 단순 추천 로직을 가정했을 때, insert / delete 방식이 성능면에서, 더 좋고, 로깅이나 유저 행동 추적을 염두에 두고 있지 않기 때문에, 코드 복잡도 가 낮은 insert / delete (하드 딜리트) 를 선택했습니다.
        3. News 는 매일 최대 10개의 뉴스 데이터를 보여줍니다.
        4. 그렇기에 스케줄러를 통해 특정 시간에 뉴스 API에서 뉴스데이터를 받아왔을때 기존 + 새로운 뉴스데이터의 개수가 10개가 넘어가면, 오래된 뉴스 데이터들을 삭제합니다.
        5. 과거의 뉴스 데이터는 관리할 필요가 없고, 연관 데이터도 없기 때문에 하드 딜리트를 이용해 물리적으로 삭제하기로 했습니다.
6. 확장성 고려
    1. tag 의 상호작용
        1. 현재 커뮤니티에 업로드한 TIL 을 대표하는 해시태그를 제공하고 있습니다. 이후 tag를 클릭했을 때, 해당 tag를 가지고 있는 게시글 검색, 집계 등의 기능을 추가할 수 있습니다.
        2. 만약 해당 기능을 추가하게 된다면, tag를 tils 테이블과 분리시켜 하나의 테이블로 제작할 것입니다.
        `tils` 과 `tags` 테이블은 다대다 관계가 될 수 있기 때문에, 중간 테이블을 두어 관리할 것입니다.