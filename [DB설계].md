## DB Table 구성시 고려사항

1) Project Requirement 충족
2) 특정 Issue 가 없다면 Table 당 Field 10 개가 넘지 않도록 구성
3) 최초 작성시 중복되는 Field 모두 작성 후 중복 Field 는 ForeignKey setting 진행
4) 구현하고자 하는 기능에 부합하는 Table 설계 구성

### Table Version : 2023.01.30 Version 1

```sql
CREATE TABLE `User` (
  `userPic` varchar(255) NOT NULL,
  `userId` varchar(30) PRIMARY KEY,
  `userPw` varchar(64) NOT NULL,
  `userName` varchar(30) NOT NULL,
  `nickName` varchar(30) UNIQUE NOT NULL,
  `address` varchar(255) NOT NULL,
  `gender` varchar(8) NOT NULL,
  `phoneNum` varchar(30) NOT NULL,
  `userEmail` varchar(64) NOT NULL,
  `userintro` varchar(255) NOT NULL,
  `provider` enum NOT NULL DEFAULT "local",
  `snsid` varchar(64),
  `userLevel` integer DEFAULT 0
);

CREATE TABLE `Board` (
  `boardIdx` integer PRIMARY KEY AUTO_INCREMENT,
  `subject` varchar(64) NOT NULL,
  `content` varchar(255) NOT NULL,
  `contentImg` varchar(255),
  `userId` varchar(64) NOT NULL,
  `userPic` varchar(255) NOT NULL,
  `comment` varchar(64),
  `liked` integer NOT NULL DEFAULT 0,
  `categoryMain` varchar(64) DEFAULT "1",
  `categorySub` varchar(64) DEFAULT "1"
);

CREATE TABLE `liked` (
  `userId` varchar(30),
  `boardIdx` integer
);

CREATE TABLE `hash` (
  `boardIdx` integer,
  `hashtagIdx` integer
);

CREATE TABLE `hashtag` (
  `hashtagIdx` integer PRIMARY KEY,
  `hashtag` varchar(20)
);

CREATE TABLE `chat` (
  `nickName` varchar(30),
  `chatContent` varchar(255)
);

CREATE TABLE `category` (
  `categoryMain` varchar(64) DEFAULT "1",
  `categorySub` varchar(64) DEFAULT "1",
  PRIMARY KEY (`categoryMain`, `categorySub`)
);

CREATE TABLE `point` (
  `userId` varchar(30),
  `userPoint` integer
);

CREATE TABLE `comment` (
  `boardIdx` integer,
  `userPic` varchar(255),
  `userId` varchar(30),
  `content` varchar(255)
);

ALTER TABLE `liked` ADD FOREIGN KEY (`userId`) REFERENCES `User` (`userId`);

ALTER TABLE `liked` ADD FOREIGN KEY (`boardIdx`) REFERENCES `Board` (`boardIdx`);

ALTER TABLE `hash` ADD FOREIGN KEY (`boardIdx`) REFERENCES `Board` (`boardIdx`);

ALTER TABLE `hash` ADD FOREIGN KEY (`hashtagIdx`) REFERENCES `hashtag` (`hashtagIdx`);

ALTER TABLE `Board` ADD FOREIGN KEY (`userId`) REFERENCES `User` (`userId`);

ALTER TABLE `chat` ADD FOREIGN KEY (`nickName`) REFERENCES `User` (`nickName`);

ALTER TABLE `point` ADD FOREIGN KEY (`userId`) REFERENCES `User` (`userId`);

ALTER TABLE `Board` ADD FOREIGN KEY (`categoryMain`) REFERENCES `category` (`categoryMain`);

ALTER TABLE `Board` ADD FOREIGN KEY (`categorySub`) REFERENCES `category` (`categorySub`);

ALTER TABLE `comment` ADD FOREIGN KEY (`boardIdx`) REFERENCES `Board` (`boardIdx`);

ALTER TABLE `comment` ADD FOREIGN KEY (`userPic`) REFERENCES `User` (`userPic`);

ALTER TABLE `comment` ADD FOREIGN KEY (`userId`) REFERENCES `User` (`userId`);

```