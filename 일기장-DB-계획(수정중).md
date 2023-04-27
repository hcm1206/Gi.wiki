# 일기장 DB 계획

## 1. database name : diary_db

## 2. table : user table, diary table

## 3. user table 의 attribute(데이터 타입)
`user_id 아이디(varchar(20) not null primary key)`  
`pwd 비밀번호(varchar(64))`  
`name 이름(varchar(20))`  
`age 나이(int)`  
`gender 성별(int)`  

### 3-1. diary table 의 attribute(데이터 타입)
`no 게시글 번호(bigint not null primary key)`  
`user_id 아이디(varchar(20))`  
`title 제목(varchar(100))`  
`content 내용(longtext)`  
`day 날짜 (datetime)`  
`weather 날씨 (varchar(20))`  

## 4. foreign key 설정 : user.user_id 와 diary.user_id
`foreign key (user_id) references user(user_id)`

## 5. 실제 구현
![diary db](https://user-images.githubusercontent.com/128681415/234855173-0ea2be38-c983-4fb5-8c3c-6952441baa3e.png)

