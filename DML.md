```sql
-- MySQL dump 10.13  Distrib 8.0.33, for Win64 (x86_64)
--
-- Host: 127.0.0.1    Database: todo
-- ------------------------------------------------------
-- Server version	8.0.33

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!50503 SET NAMES utf8 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Dumping data for table `history`
--

LOCK TABLES `history` WRITE;
/*!40000 ALTER TABLE `history` DISABLE KEYS */;
INSERT INTO `history` VALUES (1,1,'CREATE','GitHub 공부하기','2023-07-06 10:35:12',0,NULL,NULL),(2,1,'CREATE','스터디 발표 준비','2023-07-06 10:35:20',0,NULL,NULL),(3,1,'CREATE','알고리즘 문제 풀기','2023-07-06 10:35:35',0,NULL,NULL),(4,1,'MOVE','알고리즘 문제 풀기','2023-07-06 10:35:39',0,'해야할 일','하고 있는 일'),(5,1,'CREATE','운동','2023-07-06 10:37:00',0,NULL,NULL),(6,1,'MODIFY','운동','2023-07-06 10:37:12',0,NULL,NULL),(7,1,'CREATE','AWS 공부','2023-07-06 10:37:16',0,NULL,NULL),(8,1,'DELETE','운동하기','2023-07-06 10:37:55',0,NULL,NULL),(9,1,'MODIFY','AWS 공부','2023-07-06 10:37:59',0,NULL,NULL),(10,1,'MODIFY','AWS 공부','2023-07-06 10:38:02',0,NULL,NULL),(11,1,'MODIFY','AWS 공부','2023-07-06 10:38:09',0,NULL,NULL),(12,1,'MOVE','AWS 공부하기','2023-07-06 10:38:13',0,'하고 있는 일','해야할 일'),(13,1,'MOVE','AWS 공부하기','2023-07-06 10:38:19',0,'해야할 일','완료한 일'),(14,1,'MOVE','AWS 공부하기','2023-07-06 10:38:22',0,'완료한 일','하고 있는 일'),(15,1,'CREATE','React 공부','2023-07-06 10:42:33',0,NULL,NULL),(16,1,'MOVE','React 공부','2023-07-06 10:42:38',0,'하고 있는 일','완료한 일'),(17,1,'CREATE','WAS 미션 2단계 수행','2023-07-06 10:42:44',0,NULL,NULL),(18,1,'CREATE','JWT 공부하기','2023-07-06 10:42:49',0,NULL,NULL),(19,1,'CREATE','WAS 미션 1단계 수행','2023-07-06 10:43:10',0,NULL,NULL),(20,1,'CREATE','Redis 공부하기','2023-07-06 10:43:23',0,NULL,NULL),(21,1,'CREATE','Kafka 공부하기','2023-07-06 10:43:32',0,NULL,NULL),(22,1,'CREATE','DDD 공부하기','2023-07-06 10:43:55',0,NULL,NULL);
/*!40000 ALTER TABLE `history` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Dumping data for table `member`
--

LOCK TABLES `member` WRITE;
/*!40000 ALTER TABLE `member` DISABLE KEYS */;
INSERT INTO `member` VALUES (1,'admin@codesquad.co.kr','1234','2023-07-06 10:32:12'),(2,'user01@codesquad.co.kr','1234','2023-07-06 11:22:44'),(3,'user02@codesquad.co.kr','1234','2023-07-07 13:52:42'),(4,'user03@codesquad.co.kr','1234','2023-07-08 10:32:12'),(5,'user04@codesquad.co.kr','1234','2023-07-08 11:22:44');
/*!40000 ALTER TABLE `member` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Dumping data for table `refresh_token`
--

LOCK TABLES `refresh_token` WRITE;
/*!40000 ALTER TABLE `refresh_token` DISABLE KEYS */;
/*!40000 ALTER TABLE `refresh_token` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Dumping data for table `tdl_card`
--

LOCK TABLES `tdl_card` WRITE;
/*!40000 ALTER TABLE `tdl_card` DISABLE KEYS */;
INSERT INTO `tdl_card` VALUES (1,1,'GitHub 공부하기','stash 개념 학습하기','web',0,0),(2,1,'스터디 발표 준비','데이터베이스 파티셔닝 자료 조사','web',0,1000),(3,2,'알고리즘 문제 풀기','백준 14712, 15662번 풀기','web',0,0),(4,1,'운동하기','원펀맨 훈련법 3회 실시','web',1,2000),(5,2,'AWS 공부하기','EC2, RDS 개념 학습','web',0,1000),(6,3,'React 공부하기','상태 관리 학습하기','web',0,0),(7,2,'WAS 미션 2단계 수행','세션 구현하기','web',0,2000),(8,2,'JWT 공부하기','JWT 개념 및 장단점 학습하기','web',0,3000),(9,3,'WAS 미션 1단계 수행','POST로 회원가입 구현하기','web',0,1000),(10,3,'Redis 공부하기','Redis 개념 및 설정 방법 학습하기','web',0,2000),(11,3,'Kafka 공부하기','Kafka 메시지 개념 학습하기','web',0,3000),(12,3,'DDD 공부하기','DDD 어그리거트에 대해 학습하기','web',0,4000);
/*!40000 ALTER TABLE `tdl_card` ENABLE KEYS */;
UNLOCK TABLES;

--
-- Dumping data for table `tdl_column`
--

LOCK TABLES `tdl_column` WRITE;
/*!40000 ALTER TABLE `tdl_column` DISABLE KEYS */;
INSERT INTO `tdl_column` VALUES (1,1,'해야할 일',0),(2,1,'하고 있는 일',0),(3,1,'완료한 일',0),(4,2,'해야할 일',0),(5,2,'하고 있는 일',0),(6,2,'완료한 일',0),(7,3,'해야할 일',0),(8,3,'하고 있는 일',0),(9,3,'완료한 일',0),(10,4,'해야할 일',0),(11,4,'하고 있는 일',0),(12,4,'완료한 일',0),(13,5,'해야할 일',0),(14,5,'하고 있는 일',0),(15,5,'완료한 일',0);
/*!40000 ALTER TABLE `tdl_column` ENABLE KEYS */;
UNLOCK TABLES;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2023-07-21 11:12:34

```