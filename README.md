# 📌 Web-Talk
> 웹소켓 기반 실시간 온라인 채팅 서비스


|                                              로그인/회원가입                                              |
|:--------------------------------------------------------------------------------------------------:|
| <a href="assets/images/image_login.png"><img src="assets/images/image_login.png" width="500"/></a> |

|                                                   친구목록                                                   |
|:--------------------------------------------------------------------------------------------------------:|
| <a href="assets/images/image_login.png"><img src="assets/images/image_friend_list.png" width="500"/></a> |

|                                                  채팅방 생성                                                  |
|:--------------------------------------------------------------------------------------------------------:|
| <a href="assets/images/image_login.png"><img src="assets/images/image_create_room.png" width="500"/></a> |

|                                                채팅방 입장                                                 |
|:-----------------------------------------------------------------------------------------------------:|
| <a href="assets/images/image_login.png"><img src="assets/images/image_chatting.png" width="500"/></a> |




---
## 🧭 목차

- [1. 프로젝트 개요](#1-프로젝트-개요)
- [2. 기술 스택](#2-기술-스택)
- [3. 핵심 기능](#3-핵심-기능)
- [4. ERD](#4-erd)
- [5. 메시지 송수신 구조](#5-메시지-송수신-구조)
- [6. 인프라 구성](#6-인프라-구성)

---

## 1. 프로젝트 개요

### 📖 프로젝트 소개
Web-Talk은 실시간 온라인 채팅 서비스를 제공하는 프로젝트입니다.

해당 프로젝트에서는 scale-out을 고려한 채팅서버를 구축하고, 실제로 load balancing을 적용하여 여러대의 서버 인스턴스에서
메시지를 나눠서 처리할 수 있도록 개발하였습니다.

인증의 경우 JWT를 사용하였으며, RefreshToken 값의 경우 서버에 저장하여 AccessToken 재발급 시 유효성 검증을 수행하는 정석적인 방법으로 사용하였습니다.

실시간 통신의 경우 WebSocket을 기반으로 개발하였으며, 메시지 전송 로직과 비즈니스 로직을 분리하기 위해 STOMP를 사용하지 않고, WebSocket만을 활용하여 구현하였습니다.

이를 통해 실시간 채팅 서비스에서의 안정적인 메시지 처리 및 확장 가능한 서버 구조를 구현하고,
채팅 서버 배포간 서비스가 중단되지 않도록 ALB를 활용하여 로드밸런싱을 적용하였습니다.

---

## 2. 기술 스택

### Front-end
| <a href="assets/images/image_login.png"><img src="assets/images/nextjs.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/typescript.png" width="50"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/vercel.jpg" width="100"/></a> |
|:---------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|
|                                        Next.js(React)                                         |                                            Typescript                                            |                                            Vercel                                             |

### Back-end
| <a href="assets/images/image_login.png"><img src="assets/images/java.svg" width="50"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/springboot.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/mysql.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/redis.png" width="80"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/mongodb.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/jwt.webp" width="50"/></a> |
|:------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------:|:-------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------:|
|                                            Java                                            |                                            SpringBoot                                             |                                            Mysql                                             |                                            Redis                                            |                                            MongoDB                                             |                                            JWT                                             |

### Deploy
| <a href="assets/images/image_login.png"><img src="assets/images/ec2.png" width="150"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/alb.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/route53.png" width="100"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/docker.png" width="200"/></a> | <a href="assets/images/image_login.png"><img src="assets/images/githubactions.png" width="100"/></a> |
|:------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------:|:---------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------:|
|                                            EC2                                             |                                            ALB                                             |                                            Route 53                                            |                                            Docker                                             |                                            Github Actions                                            |

---

## 3. 핵심 기능

### 유저 관리 기능
| 기능             | 구현여부 |
|----------------|:------:|
| 회원가입           |   ✅   |
| 로그인 / 로그아웃     |   ✅   |
| 닉네임 / 상태메시지 변경 |   ✅   |
| 친구 추가          |   ✅   |
| 친구 목록 조회       |   ✅   |

### 채팅 기능
| 기능               | 구현여부 |
|------------------|:------:|
| 채팅방 생성 / 초대      |   ✅   |
| 채팅방 입장           |   ✅   |
| 채팅방의 최근 채팅 내역 조회 |   ✅   |
| 현재 참여중인 채팅방 조회   |   ✅   |
| 메시지 송수신          |   ✅   |


---

## 4. ERD

<p align="center">
  <img src="assets/images/ERD.png" width="800"/>
</p>

---

## 5. 메시지 송수신 구조
<p align="center">
  <img src="assets/images/image_broadcast.png" width="800"/>
</p>
---

## 6. 인프라 구성
<p align="center">
  <img src="assets/images/image_infra.png" width="800"/>
</p>

