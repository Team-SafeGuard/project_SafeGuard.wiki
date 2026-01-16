# 📘 SafeGuard 프로젝트 상세 보고서

## 1. 프로젝트 개요
**SafeGuard**는 시민의 안전과 관련된 민원을 신속하게 접수하고, AI 및 위치 기반 기술을 활용하여 최적의 담당 기관에 배정함으로써 민원 처리의 효율성과 투명성을 극대화하는 **지능형 민원 처리 플랫폼**입니다.

*   **배경**: 기존 민원 시스템의 복잡한 배정 절차와 처리 지연 문제를 해결하고, 데이터 기반의 관제를 통해 도시 안전 위협 요소를 선제적으로 파악하고자 합니다.
*   **목표**: 
    *   **접수 편의성**: 위치 및 멀티미디어 기반의 직관적인 신고.
    *   **행정 효율화**: AI 자동 배정 및 병목 구간 시각화.
    *   **책임 행정**: 명확한 권한 관리와 처리 이력 추적.

---

## 2. 시스템 설계 및 기술 (System Design & Tech Stack)

### 2.1 아키텍처 (Architecture)
본 프로젝트는 **Client-Server** 구조를 기반으로 하며, 데이터의 정합성과 확장성을 고려하여 설계되었습니다.

*   **Frontend**: 사용자 인터페이스 및 상호작용 담당.
*   **Backend**: 비즈니스 로직 처리, 데이터 관리, 인증/인가 수행.
*   **Database**: 정형 데이터 및 공간 데이터(GIS) 저장.
*   **AI/Infra**: 컨테이너 기반의 마이크로서비스 연동 (예상).

### 2.2 기술 스택 (Tech Stack)

| 구분 | 기술 / 도구 | 상세 설명 |
| :--- | :--- | :--- |
| **Frontend** | **React 18** | 컴포넌트 기반 UI 개발, Virtual DOM 활용 |
| | **TypeScript** | 정적 타입 시스템을 통한 안정성 확보 |
| | **Vite** | 초고속 빌드 및 HMR(Hot Module Replacement) 지원 |
| | **Axios** | REST API 통신 및 Interceptor 설정 |
| | **CSS Modules** | 컴포넌트 단위 스타일 캡슐화 |
| **Backend** | **Java 17 (JDK)** | LTS 버전 사용으로 안정성 및 최신 문법 지원 |
| | **Spring Boot 3.x** | 생산성 높은 웹 애플리케이션 프레임워크 |
| | **MyBatis** | 복잡한 SQL 쿼리의 효율적 매핑 및 관리 (Mapper XML) |
| | **Spring Security** | JWT 기반의 Stateless 인증 및 권한 제어 (Filter Chain) |
| **Database** | **PostgreSQL** | 강력한 오픈소스 RDBMS, 트랜잭션 보장 |
| | **PostGIS** | 공간 데이터(Geometry) 처리 및 위치 기반 쿼리 지원 |
| **Infra/Dev**| **Docker** | 일관된 개발 및 배포 환경 구성 (Backend, DB, AI 등) |

---

## 3. 핵심 기능 및 구현 (Key Features)

### 3.1 지능형 민원 접수 및 자동 배정
*   **구현 내용**:
    *   사용자가 지도(Map)상에서 위치를 선택하고 사진을 첨부하면, 위경도 좌표(`latitude`, `longitude`)와 주소(`address`)가 함께 저장됩니다.
    *   **AI/알고리즘 배정**: 접수된 민원의 카테고리 및 키워드를 분석하여 소관 중앙 부처(예: 국토부, 경찰청)를 1차 매핑합니다.
    *   **지역 자동 배정**: 좌표 정보를 기반으로 관할 지자체(구청 등)를 자동으로 식별하여 `complaint_agency` 테이블에 다중 매핑합니다.

### 3.2 권한 기반 민원 처리 프로세스 (RBAC)
*   **구현 내용**:
    *   **상태 관리**: `UNPROCESSED` → `IN_PROGRESS` → `COMPLETED` 등 민원 상태 생명주기 관리.
    *   **접근 제어**: 
        *   `USER`: 본인 민원 조회/삭제, 댓글.
        *   `AGENCY`: **자신에게 배정된 민원**에 한해 상태 변경 및 공식 답변 등록 가능.
        *   `ADMIN`: 전체 시스템 관제.

### 3.3 대시보드 및 통계 시각화
*   **구현 내용**:
    *   복잡한 집계 쿼리(`ComplaintMapper.xml`)를 통해 실시간 현황 제공.
    *   **병목 분석**: 처리가 지연되고 있는 자치구 및 카테고리 식별.
    *   **SLA(서비스 수준) 모니터링**: 3일 이상 처리 지연 건수 추적.

---

## 4. 문제해결과정 (Case Study: 권한 시스템 고도화)

### 🚨 문제 상황 (The Problem)
다수의 기관(예: 경찰청 + 강남구청)이 동시에 배정된 민원에 대해, 담당 기관 관리자(AGENCY)가 접근했음에도 불구하고 **"권한이 없습니다(403 Forbidden)"**라는 오류가 발생하는 치명적 버그가 지속되었습니다.

### 🔍 원인 분석 (Root Cause)
*   **SQL의 한계**: 기존 `ComplaintMapper.xml`에서 권한 확인을 위해 `assignedAgencyNo`를 조회할 때 `MAX(ca.agency_no)` 함수를 사용했습니다.
*   **로직 오류**: 만약 민원에 `Agency A(ID:10)`와 `Agency B(ID:20)`가 배정되어 있고, `Agency A` 관리자가 로그인한 경우, SQL은 `MAX` 값인 `20`을 반환합니다.
*   **결과**: 백엔드는 "로그인한 유저(10) != 민원 담당(20)"으로 판단하여 권한을 차단했습니다.

### 💡 해결 과정 (Solution: Java-Logic Migration)

이 문제는 **"판단(Logic)을 데이터 계층(SQL)에서 하려고 했기 때문에"** 발생했습니다. 이를 해결하기 위해 **책임을 분리**했습니다.

#### Step 1. SQL 역할 재정의 (Fact Collection)
SQL은 더 이상 누가 "담당자"인지 판단하지 않습니다. 대신 **배정된 모든 기관의 목록**을 있는 그대로 반환하도록 수정했습니다.
*   **변경 전**: `MAX(ca.agency_no)` → 부정확한 단일 값
*   **변경 후**: `STRING_AGG(ca.agency_no, ',')` → `"10,20"` (전체 목록)

#### Step 2. DTO 설계 (Data Transfer)
`ComplaintDTO`에 다중 배정 정보를 담을 수 있는 필드를 추가하고, 파싱 로직을 구현했습니다.
```java
// ComplaintDTO.java
private String assignedAgencyIdsStr; // "10,20"
public List<Long> getAssignedAgencyNos() { ... } // [10L, 20L] 변환
```

#### Step 3. Java 권한 검증 (Business Logic)
`ComplaintController` 및 `Service` 계층에서 Java 코드로 정확한 포함 여부를 검사하도록 변경했습니다.
```java
// ComplaintController.java
List<Long> assignedList = complaint.getAssignedAgencyNos();
boolean isAuthorized = assignedList.contains(user.getAgencyNo()); // 정확한 판단
```

#### Step 4. 프론트엔드 동기화
프론트엔드는 백엔드가 검증하여 내려준 결과(`isAssignedToMe`)를 신뢰하도록 변경하여, 클라이언트 측의 불필요한 연산과 불일치 가능성을 제거했습니다.

### ✅ 결론
이 과정을 통해 **데이터 조회(SQL)와 비즈니스 판단(Java)의 역할을 명확히 분리**함으로써, 다중 배정 상황에서도 정확하고 안정적으로 동작하는 권한 시스템을 구축했습니다.
