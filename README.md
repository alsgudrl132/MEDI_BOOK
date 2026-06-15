# MediBook
> 병원 진료 예약 관리 시스템

[![Java](https://img.shields.io/badge/Java-17-orange)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-green)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.x-blue)](https://www.mysql.com/)

---

## 프로젝트 소개

MediBook은 환자가 진료과별 의사를 조회하고 예약을 생성·관리할 수 있는 병원 진료 예약 웹 서비스입니다.
단순 CRUD를 넘어 **동시성 제어**, **예약 상태 전이**, **실시간 알림** 등 실무에서 마주치는 설계 문제를 직접 해결하는 데 초점을 뒀습니다.

---

## 기술 스택

### Backend
- Java 17, Spring Boot 3.x
- Spring Data JPA, QueryDSL
- Spring Security, JWT
- Redis (캐싱, 분산락)
- WebSocket

### Frontend
- Next.js (App Router), TypeScript
- Tailwind CSS, shadcn/ui
- TanStack Query, Zustand

### Infra
- MySQL 8.x
- Docker
- AWS (EC2/ECS)
- GitHub Actions CI/CD

### Docs & Test
- Swagger (OpenAPI)
- JUnit5, Mockito

---

## 주요 기능

| 기능 | 설명 |
|------|------|
| 회원가입 / 로그인 | JWT 기반 인증 |
| 진료과 / 의사 조회 | 진료과별 의사 목록 및 스케줄 확인 |
| 예약 가능 시간대 조회 | 의사 스케줄 기반 예약 가능 슬롯 반환 |
| 예약 생성 / 취소 / 조회 | 예약 상태 전이 (PENDING → CONFIRMED → COMPLETED / CANCELLED) |
| 동시성 제어 | 중복 예약 방지 (비관적 락 or Redis 분산락) |
| 실시간 알림 | WebSocket 기반 예약 확정/취소 알림 |
| 캐싱 | Redis 기반 인기 진료과 캐싱 |
| 진료과별 예약 정책 | Strategy 패턴 적용 |

---

## 설계 포인트

### 동시성 제어
같은 시간대에 여러 환자가 동시에 예약을 시도할 경우 중복 예약이 발생할 수 있습니다.
이를 해결하기 위해 **비관적 락(Pessimistic Lock)** 또는 **Redis 분산락**을 적용했습니다.

### 예약 상태 전이
```
PENDING(대기) → CONFIRMED(확정) → COMPLETED(완료)
                              ↘ CANCELLED(취소)
```

### Strategy 패턴
진료과마다 예약 정책(최소 예약 시간, 예약 가능 기간 등)이 다른 경우를 Strategy 패턴으로 처리했습니다.

---

## ERD

```mermaid
erDiagram
    Department {
        int id PK
        varchar name
    }

    Doctor {
        int id PK
        varchar name
        int departmentId FK
        timestamp createAt
    }

    Patient {
        int id PK
        varchar name
        varchar phone
        varchar email
        varchar address
        date birthdayDate
        timestamp createAt
    }

    DoctorSchedule {
        int id PK
        int doctorId FK
        varchar dayOfWeek
        time startTime
        time endTime
    }

    Appointment {
        int id PK
        int patientId FK
        int doctorId FK
        date appointmentDate
        time timeSlot
        varchar status
    }

    Department ||--o{ Doctor : "has"
    Doctor ||--o{ DoctorSchedule : "has"
    Doctor ||--o{ Appointment : "has"
    Patient ||--o{ Appointment : "makes"
```

---

## 개발 순서

- [x] ERD 설계
- [x] DB 테이블 생성 (MySQL)
- [x] Spring Boot 프로젝트 세팅
- [ ] 엔티티 클래스 작성
- [ ] 기본 API 구현 (회원가입/로그인, 예약 CRUD)
- [ ] Swagger 연동
- [ ] 동시성 제어
- [ ] WebSocket 알림
- [ ] Redis 캐싱
- [ ] Strategy 패턴 적용
- [ ] Next.js 프론트 연동
- [ ] Docker + AWS + GitHub Actions 배포

---

## 로컬 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/alsgudrl132/MediBook.git
cd MediBook

# 2. 환경변수 설정
cp src/main/resources/application-example.properties src/main/resources/application.properties
# application.properties에 DB 정보 입력

# 3. 실행
./gradlew bootRun
```

---

## 프로젝트 구조

```
src/main/java/com/medibook/
├── domain/
│   ├── patient/
│   ├── doctor/
│   ├── department/
│   ├── schedule/
│   └── appointment/
├── global/
│   ├── config/
│   ├── exception/
│   └── security/
```
