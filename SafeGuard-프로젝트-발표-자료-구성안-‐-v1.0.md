# 📑 SafeGuard 상세 발표 시나리오 및 PPT 구성안

> **발표 컨셉**: Storytelling
> **총 분량**: 15~20 페이지 예상
> **핵심 메시지**: "복잡한 행정 분류는 AI에게 맡기고, 시민은 신고만 하세요."

---

## [Section 1] Intro: 문제 제기 (Why Now?)

### Slide 1: 표지
- **Main Text**: SafeGuard (세이프가드)
- **Sub Text**: AI 기반 지능형 민원 통합 처리 시스템
- **Image**: 다양한 연령대의 시민들이 스마트폰을 들고 있는 일러스트 + 연결된 행정 기관들의 모습.
- **Presenter Note**: "안녕하세요, 누구나 쉽게, 말 한마디로 끝나는 민원 서비스 SafeGuard 팀입니다."

### Slide 2: 민원 접수의 현실 (The Pain Point)
- **Visual**: 
    1. 왼쪽: '안전신문고', '국민신문고', '지자체 민원실' 로고가 뒤섞여 혼란스러운 이미지.
    2. 오른쪽: 복잡한 드롭다운 메뉴("도로과? 교통과? 건설과?") 앞에서 고민하는 사용자.
- **Key Message**: 
    - "도로가 깨졌는데... 안전신문고에 해야 하나요? 구청에 해야 하나요?"
    - **Pain Point**: 기관 간 경계의 모호함 + 사용자가 직접 처리 부서를 찾아야 하는 수동 시스템의 한계.

### Slide 3: 디지털 사각지대 (The Gap)
- **Visual**: 
    - 작은 글씨의 모바일 화면을 보며 찡그리는 어르신 이미지.
    - 키보드 타이핑이 불편한 상황(짐을 들고 있거나, 이동 중).
- **Text**: 
    - "디지털 행정은 발전했지만, 누군가에게는 여전히 높은 벽입니다."
    - **Keyword**: 디지털 소외 계층, 접근성(Accessibility).

---

## [Section 2] Solution: 우리의 제안 (What is SafeGuard?)

### Slide 4: SafeGuard 솔루션 개요
- **Concept**: **"One Input, Auto Routing"**
- **Visual**: 
    - [시민] → (음성/사진/텍스트) → [SafeGuard AI Box] → (자동 분류) → [담당 공무원]
- **Message**: "입력은 자유롭게, 처리는 정확하게."

### Slide 5: 3-Way Multi-modal Input (핵심 차별점)
- **Structure (3단 구성)**:
    1.  **For General (일반인)**: **Text Input**. 가장 익숙하고 빠른 방식. 
    2.  **For Elderly (어르신)**: **Voice Input**. "전화하듯 말하면 글로 써주는" 타자 없는 접수.
    3.  **For Intuition (직관성)**: **Image Input**. "백 마디 말보다 사진 한 장." 찍으면 뭔지 아는 AI.

---

## [Section 3] Tech: 핵심 기술 (How it works?)

### Slide 6: System Archtecture (High Level)
- **Diagram**: 
    - Client(React) ↔ API Gateway(Nginx) ↔ Backend(Spring Boot) ↔ AI Mesh(FastAPI)
- **Tech Stack**: Spring Boot 3.4, React 19, Docker Compose, Milvus, YOLOv8, Whisper.
- **Core Value**: **On-Premise Ready**. 외부망 단절 상황(보안)에서도 동작 가능한 독립형 컨테이너 구조.

### Slide 7: AI Engine 1 - STT & Preprocessing
- **Title**: "시끄러운 거리에서도 내 목소리만 정확하게"
- **Process Flow**:
    1.  **Noise Reduction**: FFmpeg(`afftdn`)로 배경 소음(차 소리, 바람 소리) 제거.
    2.  **Sound Normalization**: 제각각인 목소리 크기를 일정하게 평탄화.
    3.  **STT (Whisper)**: 정제된 음성을 텍스트로 변환.
    4.  **Anti-Hallucination**: "음...", "저기..." 같은 무의미한 추임새 및 AI 환각 제거 필터링.

### Slide 8: AI Engine 2 - YOLO Object Detection
- **Title**: "사진 한 장으로 개인정보 보호까지"
- **Process Flow**:
    - [원본 이미지] → **[YOLOv8 Analysis]** → [객체 탐지: 얼굴/번호판] → **[Auto Blurring]** → [격리 저장]
- **Key Metric**: 탐지 임계값(Threshold) **0.1** (보안 사고 예방을 위해 아주 희미해도 가리도록 설정).

### Slide 9: AI Engine 3 - Hybrid RAG (The Brain)
- **Title**: "단순 검색을 넘어선 지능형 분류"
- **User Story**: "돈을 못 받았어요" (어디에도 '노동부'란 단어는 없다.)
- **Logic**:
    1.  **Vector Search**: '돈', '못 받음' ↔ '임금 체불', '고용노동부' (의미적 연결).
    2.  **BM25 Search**: 법령 내 정확한 키워드 매칭.
    3.  **Decision Layer**: 행정안전부 쏠림 방지(MOIS Guard), 범용 법령 패널티 적용.
- **Result**: 정확한 소관 부서(**고용노동부**) 및 근거 법령 자동 도출.

---

## [Section 4] Demo & UX: 서비스 흐름

### Slide 10: 어르신의 민원 접수 (Scenario A)
- **Visual**: 화면 캡처 또는 영상.
- **Step 1**: 메인 화면에서 커다란 '마이크' 버튼 터치.
- **Step 2**: "여기 하수구 냄새가 너무 심해." (음성 발화)
- **Step 3**: 화면에 텍스트 자동 변환 확인 -> '접수' 터치.
- **Step 4**: **[AI 분석 중...]** -> **[접수 완료: 기후환경과]** (자동 배정 결과 노출).

### Slide 11: 일반인의 민원 접수 (Scenario B)
- **Visual**: 화면 캡처.
- **Step 1**: 텍스트 창에 "불법 주차 차량 신고합니다." 입력 및 사진 첨부.
- **Step 2**: 사진 속 차 번호판이 자동으로 뿌옇게 가려지는(Blur) 모습 강조.
- **Step 3**: 접수 즉시 관할 **[경찰청/교통과]** 로 분류됨.

### Slide 12: 관리자(공무원) 대시보드
- **Visul**: ApexCharts 기반의 화려한 대시보드.
- **Content**:
    - **실시간 현황**: 오늘 접수된 민원 수 카드.
    - **병목 구간**: 처리가 늦어지는 부서(District Unprocessed) TOP 5 랭킹.
    - **통계**: 소분류별 민원 증감 추이.

---

## [Section 5] Effect & Vision: 기대 효과

### Slide 13: 정량적/정성적 효과
- **Quantitative (숫자)**:
    - 민원 접수 소요 시간: 10분 → **1분** (90% 단축).
    - 오분류에 의한 이관(핑퐁): **0건** 목표.
- **Qualitative (가치)**:
    - **Inclusivity**: 디지털 취약 계층 포용.
    - **Efficiency**: 법령 검색 시간 단축으로 공무원 업무 집중도 향상.

### Slide 14: Future Roadmap
- **Phase 1 (Now)**: 핵심 AI 엔진 구축 및 검증.
- **Phase 2 (Next)**: 민원 답변 자동 생성(Drafting) 및 챗봇 연동.
- **Phase 3 (Final)**: 전국 지자체 SaaS 확산 및 Digital Twin 연동.

### Slide 15: Q&A 및 마무리
- **Text**: "기술로 잇는 시민과 행정의 가장 편안한 연결, SafeGuard"
- **Contact**: Team SafeGuard
