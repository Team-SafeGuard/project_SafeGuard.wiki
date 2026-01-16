# 🏛 Project Overview & System Whitepaper — SafeGuard
> AI 기반 민원 자동 분류 및 통합 처리 플랫폼

---

## 0️⃣ 문서 메타 정보 (Document Meta & Governance)

- **프로젝트 명**: SafeGuard (AI 민원 처리 시스템)
- **문서 유형**: Project Overview / System Whitepaper
- **문서 ID**: SG-DOC-001
- **작성자**: SafeGuard Team
- **문서 상태**:
  - [ ] Draft
  - [x] Review
  - [ ] Approved
  - [ ] Archived

### 변경 이력
| 버전 | 날짜 | 변경 요약 | 작성자 |
|---|---|---|---|
| v1.0 | 2026-01-16 | 초안 작성 및 기술 스택 반영 | SafeGuard Team |

---

## 1️⃣ Executive Summary (요약)

### 1.1 프로젝트 한 줄 요약 (One-liner)
> 이 프로젝트는 **민원 처리에 어려움을 겪는 공무원 및 시민에게**, **AI(STT, RAG, 분류 모델) 기술을 활용하여**, **민원 접수부터 분류, 답변 처리까지의 업무 효율성을 극대화하는 통합 플랫폼**입니다.

### 1.2 핵심 가치 제안 (Value Proposition)
- **사용자(시민) 관점**: 긴 텍스트 작성 없이 음성으로 쉽게 민원을 접수하고, 정확한 부서로 자동 배정되어 빠른 처리를 기대할 수 있습니다.
- **운영(공무원) 관점**: 수동으로 분류하던 민원을 AI가 자동 분류하고, 관련 법령을 RAG로 추천받아 업무 시간을 획기적으로 단축합니다.
- **기술적 차별점**: 최신 LLM 및 RAG 파이프라인(Milvus, LangChain) 도입, On-premise 환경을 고려한 Docker 기반 마이크로서비스 아키텍처.

### 1.3 기대 효과
- **정량적 효과**: 민원 분류 및 배정 시간 90% 단축, 단순 반복 업무 제거.
- **정성적 효과**: 데이터 기반의 민원 분석을 통한 선제적 행정 대응 가능, 대시보드를 통한 직관적인 현황 파악.

---

## 2️⃣ 프로젝트 배경 및 목적 (Background & Purpose)

### 2.1 문제 배경 (As-Is)
- **기존 방식**: 민원이 접수되면 담당자가 직접 내용을 읽고 수동으로 부서를 지정하고 분류함.
- **한계**: 민원 급증 시 처리 지연 발생, 담당자 주관에 따른 분류 오류, 유사 민원에 대한 중복 답변 작성의 비효율.
- **문제**: 법령 검토에 많은 시간이 소요되며, 음성 민원 등 다양한 채널 수용이 어려움.

### 2.2 프로젝트 목표 (To-Be)
- **목표**: AI를 통한 민원 자동 분류 정확도 확보, 관련 법령 자동 추천 시스템 구축.
- **성공 기준**: 음성 인식율 확보, 분류 모델의 정확도, 대시보드 데이터의 실시간성 확보.

### 2.3 프로젝트 범위
#### 포함 범위 (In Scope)
- 음성 민원 접수 및 텍스트 변환 (STT)
- 민원 텍스트 분석 및 자동 분류 (AI Classification)
- RAG 기반 관련 법령/유사 사례 추천
- 관리자용 대시보드 (통계, 시각화)

#### 제외 범위 (Out of Scope)
- 외부 행정 시스템과의 실시간 연동 (초기 단계 제외)

---

## 3️⃣ 대상 사용자 및 이해관계자 (Stakeholders)

### 3.1 사용자 유형
| 사용자 | 설명 |
|---|---|
| **일반 사용자 (시민)** | 웹/모바일을 통해 텍스트 또는 음성으로 생활 불편 민원을 접수하는 주체 |
| **관리자 (공무원)** | 접수된 민원을 확인하고, AI가 분석한 결과를 바탕으로 처리를 수행하는 담당자 |

### 3.2 이해관계자
- **개발팀**: FE/BE/AI 엔지니어로 구성 시스템 구축 및 유지보수
- **지자체 담당 부서**: 시스템의 실질적 수혜자이자 요구사항 제공자

---

## 4️⃣ 설계 원칙 및 의사결정 기준 (Design Principles)

### 4.1 핵심 설계 원칙
- **확장성 (Scalability)**: 각 AI 모듈(STT, RAG)을 독립적인 컨테이너로 구성하여 필요 시 개별 확장 가능.
- **유지보수성 (Maintainability)**: Frontend와 Backend, AI 서비스를 명확히 분리하여 독립적인 배포 및 수정 용이.
- **책임 분리 (Separation of Concerns)**: UI, 비즈니스 로직, AI 연산의 명확한 역할 분리.

### 4.2 주요 기술 의사결정
- **React + Tailwind**: 빠른 UI 개발과 최신 트렌드 반영을 위한 선택.
- **Spring Boot**: 안정적인 백엔드 처리와 강력한 생태계(Security, JPA) 활용.
- **FastAPI (AI)**: Python 기반 AI 모델 서빙에 최적화된 고성능 프레임워크 사용.
- **Docker Compose**: 로컬 및 온프레미스 환경에서의 간편한 배포 및 오케스트레이션.

---

## 5️⃣ 시스템 전체 아키텍처 개요 (High-Level Architecture)

### 5.1 아키텍처 개요
- **마이크로서비스 지향**: 각 기능(Web, API, AI-STT, AI-RAG, AI-YOLO)이 Docker Container로 격리되어 통신.
- **Reverse Proxy**: Nginx 등을 통한 요청 라우팅 (Frontend 컨테이너 내장 또는 별도 구성).

### 5.2 논리적 구성
- **Client Layer**: React (Vite)
- **API / Backend Layer**: Spring Boot (REST API)
- **AI / ML Layer**: FastAPI Service Mesh (RAG, STT, YOLO)
- **Data Layer**: PostgreSQL (RDBMS), Milvus (Vector DB), MinIO (Object Storage)
- **Infra / DevOps Layer**: Docker Compose

### 5.3 물리적 구성
- **배포 단위**: `docker-compose.yml`을 통한 단일 호스트 내 멀티 컨테이너 배포.
- **네트워크**: `safeguard-network` 브리지 네트워크를 통한 내부 통신.

---

## 6️⃣ 핵심 기능 구성 (Core Features)

### 6.1 기능 맵 (Feature Map)

| 영역 | 기능 |
|---|---|
| **Client** | 민원 접수(음성/텍스트), 마이페이지, 관리자 대시보드(차트/통계) |
| **Backend** | 사용자 인증(JWT), 민원 CRUD, 통계 집계, AI 서비스 연동 |
| **AI** | 음성 인식(STT), 문서 검색(RAG - Milvus), 이미지 분석(YOLO), 민원 분류 |
| **Infra** | DB(PostGIS), Vector Store(Milvus), Object Storage(MinIO) |

### 6.2 주요 기능 설명 (요약)

#### 🔹 STT (Speech-to-Text)
- **역할**: 사용자의 음성 파일을 텍스트로 변환.
- **기술**: Python, OpenAI Whisper 등 (추정).
- **책임**: 음성 데이터 전처리 및 텍스트 추출 API 제공.

#### 🔹 RAG (Retrieval-Augmented Generation)
- **역할**: 민원 내용과 관련된 법령 및 유사 사례를 검색하여 답변 초안 생성 지원.
- **기술**: Milvus(Vector DB), Sentence Transformers, LangChain.
- **책임**: 문서 임베딩, 벡터 검색, LLM 연동.

#### 🔹 Backend API
- **역할**: 시스템의 중추로서 클라이언트 요청 처리 및 데이터 무결성 보장.
- **기술**: Java 17, Spring Boot 3.4.1, JPA, MyBatis.
- **책임**: 트랜잭션 관리, 인증/인가, 외부 AI 서비스 호출 오케스트레이션.

---

## 7️⃣ End-to-End 전체 처리 흐름

```text
[User (Web)]
  ↓ (1. 민원 접수 - 텍스트/음성/이미지)
[Frontend]
  ↓ (2. API 요청)
[Backend Server]
  ↓ (3. 분석 요청) ───────────┐
                              ↓
                      [AI Services]
                      ├── STT (음성 변환)
                      ├── YOLO (이미지 분석)
                      └── RAG/Classification (분류/추천)
                              ↓
  ← (4. 결과 반환) ───────────┘
[Backend Server]
  ↓ (5. DB 저장)
[PostgreSQL / MinIO]
  ↓
[Response to User]
```

---

## 8️⃣ 데이터 흐름 및 관리 (Data Architecture)

### 8.1 데이터 분류
- **원천 데이터**: 민원 내용, 첨부 파일(이미지, 음성).
- **처리 데이터**: 텍스트 변환 결과, 임베딩 벡터, 분류 태그.
- **저장 데이터**: 회원 정보, 민원 이력, 통계 데이터.

### 8.2 데이터 관리 정책
- **저장 여부**: 모든 민원 데이터는 영구 보관을 원칙으로 함 (법령 준수).
- **파일 저장**: 대용량 미디어 파일은 로컬 볼륨 또는 S3 호환 스토리지(MinIO)에 저장.
- **보안**: 비밀번호 BCrypt 암호화, 민감 정보 접근 제어.

---

## 9️⃣ 기술 스택 (Technology Stack)

### 9.1 Frontend
- **Framework**: React 19, Vite
- **주요 라이브러리**: Tailwind CSS v4(스타일링), ApexCharts(시각화), Framer Motion(애니메이션)
- **선택 이유**: 뛰어난 개발 생산성 및 모던 UI/UX 구현 용이성.

### 9.2 Backend
- **Language**: Java 17
- **Framework**: Spring Boot 3.4.1
- **API 스타일**: RESTful API
- **선택 이유**: 엔터프라이즈급 안정성 및 방대한 라이브러리 지원.

### 9.3 AI / ML
- **Python Stack**: FastAPI, Pydantic
- **모델/툴**: Sentence Transformers, Rank-BM25, PyMilvus
- **역할**: 고성능 벡터 검색 및 경량화된 모델 서빙.

### 9.4 Infra / DevOps
- **Container**: Docker, Docker Compose
- **Database**: PostgreSQL (PostGIS), Milvus, Etcd, MinIO
- **모니터링**: Prometheus (AI 서비스 내장)

---

## 🔟 비기능 요구사항 (Non-Functional Requirements)

| 항목 | 목표 |
|---|---|
| **성능** | AI 분석 요청 응답 시간 3초 이내 (STT 제외) |
| **가용성** | 서비스 가동률 99.0% 목표 (Docker 재시작 정책 적용) |
| **보안** | JWT 기반 인증, API 엔드포인트 보호 |
| **확장성** | AI 서비스 컨테이너의 수평적 확장 고려 |

---

## 1️⃣1️⃣ 운영 및 배포 전략 (Operation & Deployment)

### 11.1 배포 전략
- **방식**: `docker-compose up -d --build` 를 통한 전체 서비스 일괄 배포.
- **환경**: 로컬 개발 환경 및 온프레미스 서버 동일 구성 지원.

### 11.2 운영 전략
- **로그**: 각 컨테이너의 표준 출력(stdout) 수집.
- **모니터링**: Spring Actuator 및 AI 서비스의 Prometheus 엔드포인트(`/metrics`) 활용.

---

## 1️⃣2️⃣ 보안 및 안정성 (Security & Stability)

### 보안 정책
- **인증**: Access/Refresh Token 기반의 JWT 인증.
- **CORS**: 프론트엔드 도메인에 대한 CORS 정책 명시적 설정.

### 안정성 확보 방안
- **Health Check**: DB, Milvus 등 핵심 서비스에 대한 Docker Healthcheck 설정.
- **의존성 관리**: `depends_on`을 통한 서비스 실행 순서 보장.

---

## 1️⃣3️⃣ 테스트 및 품질 관리 (Quality Assurance)

### 테스트 전략
- **Unit**: JUnit 5 (Backend)
- **Integration**: Spring Boot Test
- **Manual**: Postman 및 Swagger UI를 이용한 API 테스트.

---

## 1️⃣4️⃣ 프로젝트 운영 방식 (Project Operation)

### 협업 방식
- **PR 템플릿**: `.github/TEMPLATE/PULL_REQUEST_TEMPLATE.md` 활용.
- **이슈 관리**: GitHub Issues 활용.

### 문서화 전략
- **위치**: `.github/TEMPLATE/` 및 각 서비스 `README.md`.

---

## 1️⃣5️⃣ 리스크 및 장애 대응 (Risk & Incident)

### 예상 리스크
- **AI 환각**: RAG 결과의 부정확성 → 신뢰도 점수(Score) 기반 필터링으로 대응.
- **시스템 부하**: 대용량 음성 업로드 시 지연 → 비동기 처리 고려.

---

## 1️⃣6️⃣ 확장 계획 및 로드맵 (Roadmap)

### 단기 계획
- [ ] 대시보드 통계 정확도 개선
- [ ] AI 모니터링 시스템(Grafana) 구축

### 중·장기 계획
- [ ] 외부 행정망 연계
- [ ] 챗봇 인터페이스 도입

---

## 1️⃣7️⃣ 한계 및 기술 부채 (Limitations & Tech Debt)

- **한계**: 현재 단일 서버(`docker-compose`) 구성으로 트래픽 폭주 시 스케일링 제한.
- **부채**: 테스트 코드 커버리지 부족, 일부 하드코딩된 설정 값.

---

## 1️⃣8️⃣ 참고 자료 및 링크

- **Repository**: [GitHub Repository Link]
- **관련 Issue**: GitHub Issues 참조
- **참고 문서**: FastAPI Docs, Spring Boot Reference
