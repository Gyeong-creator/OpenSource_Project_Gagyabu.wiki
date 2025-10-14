# 팀원명
- 김경렬 `Gyeong-creator` 
- 정유빈 `yubin623`
- 강지연 `GangJiyeon`

<br>

# 회의 안건
- 일시: 2025.10.07.화 오후 2시
- 팀: 오픈소스소프트웨어 5조
- 회의록 작성자: `GangJiyeon`
- 개발 안건: 다음주 개발 기능, 데이터 베이스 연결, 회의 일시, 회의록작성


<br>

# 회의 내용
- 데이터베이스 생성
    * 10월 10일 금요일 오후 6시 30분, 파라다이스 카페에서 대면회의 후 함께 생성
    * dbeaver tool 사용
    * 데이터베이스 테이블 및 제약조건 생성: 로그인/로그아웃 기능 구현에 필요한 테이블, 인스턴스 값 우선 생성 후 기타 테이블은 추후 논의
- 데이터베이스 로컬 프로젝트 연결작업
    * `config.py` 파일에 데이터베이스 설정값 기록 후
    * `.gitignore` 파일에 `config.py` 추가
    * 각자 로컬 환경에 맞는 데이터베이스 연결 및 보안관리
- 로그인 및 로그아웃
    * html 내 자바스크립트 통신: `/login`, `post`, `data = {id, pw}`
    * python 파일: 데이터베이스 조회 함수 호출, return = `true or false`
    * 데이터베이스 연결 및 쿼리 파일: 조회 함수 작성, return = `true or false` 
- 역할 분담
    * 기능구현: 자바스크립트 통신담당, 파이썬 코드 담당, 데이터베이스 쿼리문 작성 및 기타 작업 담당으로 구분하여 대면회의 후 분배
    * 문서작성: 회의록 깃허브 위키 페이지 내에 작성, 기타 필요 문서 추가
- 브랜치 규칙
    * 기능 구현 후 사용한 브랜치 삭제
    * `feature/a`가 아닌 `feature-a` 로 브랜치 네이밍 방식 변경


<br>

# 활동 로그
- 이슈, PR(리뷰 포함), 커밋 작업
- 통계 페이지(사용자 뷰) 생성 및 디자인: 
    * 작업자: 강지연 `GangJiyeon` 
    * [❗️ 관련이슈](https://github.com/Gyeong-creator/-5-/issues/8)
    * [🔗 관련PR](https://github.com/Gyeong-creator/-5-/issues/9)
- 로그인 페이지(사용자 뷰) 생성 및 디자인: 
    * 작업자: 정유빈 `yubin623` 
    * [❗️ 관련이슈](https://github.com/Gyeong-creator/-5-/issues/11)
    * [🔗 관련PR](https://github.com/Gyeong-creator/-5-/issues/12)
- 수입, 지출 입력/수정/조회 페이지(사용자 뷰) 생성 및 디자인:
    * 작업자: 김경렬 `Gyeong-creator` 
    * [❗️ 관련이슈](https://github.com/Gyeong-creator/-5-/issues/10)
    * [🔗 관련PR](https://github.com/Gyeong-creator/-5-/issues/13)
- 각 페이지 별 간단한 상호작용, Modal 작업(JS):
    * 작업자: 강지연 `강지연`, 정유빈 `yubin623`, 김경렬 `Gyeong-creator` 

<br> 

### 💡 이슈발행
<img width="808" height="199" alt="Screenshot 2025-10-08 at 6 28 27 PM" src="https://github.com/user-attachments/assets/1e77b8cc-871a-4579-861f-255f3f059867" />

<br> 

### 💡 커밋내용(2회를 초과하는 커밋 이미지는 생략하였음)

<img width="663" height="146" alt="Screenshot 2025-10-08 at 6 29 29 PM" src="https://github.com/user-attachments/assets/deaa49c7-f67f-418b-95d7-1955db58453b" />
<img width="664" height="141" alt="Screenshot 2025-10-08 at 6 29 50 PM" src="https://github.com/user-attachments/assets/852e34d3-576e-43c8-b549-c2e937173e63" />
<img width="662" height="141" alt="Screenshot 2025-10-08 at 6 30 04 PM" src="https://github.com/user-attachments/assets/c4129d56-4766-4eaf-a5a5-4e6f72cc8cf2" />


<br> 

### 💡 PR

<img width="720" height="209" alt="Screenshot 2025-10-14 at 8 01 52 PM" src="https://github.com/user-attachments/assets/d99f7b74-a8cf-48a1-89f7-f4f27b2eadb7" />


<br>

### 💡 전체 로그

<img width="747" height="321" alt="Screenshot 2025-10-14 at 8 00 03 PM" src="https://github.com/user-attachments/assets/4ab0581a-8707-407a-b85c-137731cfb963" />

<img width="493" height="637" alt="Screenshot 2025-10-14 at 10 48 08 PM" src="https://github.com/user-attachments/assets/56f22fe7-c392-4de1-b3fc-09795694d5d0" />


<br> 

# 활동점검표
> 개발 진행상황에 따라 제안서의 6주차, 8주차 계획을 서로 변경하였음

|주|구분|달성여부|
|:---:|---|:---:|
|3주차|팀 저장소 생성 및 Collaborator 등록<br>로컬 작업 연결 및 python flask 개발 환경 셋팅|⭕️<br>⭕️|
|4주차|기능 설계에 따른 역할 분담, 이슈 및 브랜치 생성|⭕️|
|5-8주차|기능 개발 1차 완료 + PR/리뷰 반복<br>6주차: 팀 레파지토리에 문서작업(README, 회의록 등)<br>7주차: Project Board 작업 등록<br>8주차: Conflict 상황 경험 및 해결(개인별 3회 이상)|진행중<br>⭕️<br>-<br>-|
|9주차|버그 수정 및 통합|-|
|10-12주차|기능 개발 1차 완료 + PR/리뷰 반복<br>외부 저장소(타 팀/외부 공개 저장소) 활동|-<br>-|
|13주차|버그 수정 및 프로젝트 최종 완성 <br>최종 문서 정비 완료 (README, CONTRIBUTING, LICENSE)|-<br>-|
|14주차|발표 및 시연|-|

<br>

# 팀원별 활동 규칙 할당량 체크 


|구분|커밋(6주차/누적)|이슈(6주차/누적)|PR(6주차/누적)|기타(6주차/누적)|
|:---:|---|---|---|---|
|김경렬|3회/10회|1회/3회|1회/3회|충돌: 0회|
|강지연|3회/8회|1회/3회|1회/3회|충돌: 0회/1회|
|정유빈|3회/7회|1회/3회|1회/3회|충돌: 0회|


