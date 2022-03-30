<br>

# ClientController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `POST` | /client-api/user | X | 회원가입 |
| `POST` | /client-api/login | X | 로그인 |
| `GET` | /client-api/user | X | 회원 정보 조회|
| `PUT` | /client-api/user | X | 회원 정보 수정 |
| `DELETE` | /client-api/user | /:userEmail | 탈퇴 |
| `GET` | /client-api | /:userEmail | 중복 아이디 체크 |

<br>

# CounselorController

| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `POST` | /counselor-api/user | X | 회원가입 |
| `POST` | /counselor-api/login | X | 로그인 |
| `GET` | /counselor-api/user | X | 상담사 정보 조회|
| `PUT` | /counselor-api/user | X | 상담사 정보 수정 |
| `POST` | /counselor-api/shortgreeting | X | 짧은 인삿말 수정 |
| `POST` | /counselor-api/greeting | X | 인삿말 수정 |
| `POST` | /counselor-api/user/image | X | 사진 수정 |
| `GET` | /counselor-api/user/image | /:imageName | 사진 불러오기 |
| `DELETE` | /counselor-api/user | /:userEmail | 탈퇴 |
| `GET` | /counselor-api/list | /:pageNumber | 상담사 리스트 |
| `GET` | /counselor-api/today | X | 오늘의 상담사 리스트 |
| `GET` | /client-api | /:userEmail | 중복 아이디 체크 |


<br>

# CategoryController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /category-api | X | 모든 카테고리 조회 |
| `GET` | /category-api | /:categoryId | 카테고리 저장 |

<br>

# CertificateController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /certificate-api | /:certificate_name | 자격사항 등록 |

<br>

# ScheduleController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /schedule-api/schedule | /:counselorEmail | 상담사의 한 주 상담 일정 |
| `POST` | /schedule-api/time | X | 상담 시간 지정 |
| `POST` | /schedule-api/request | X | 상담 신청 |
| `GET` | /schedule-api/accept | /:scheduleId | 상담 승인 |
| `GET` | /schedule-api/end | /:scheduleId | 상담 종료 |
| `GET` | /schedule-api | /:scheduleId | 스케줄 정보 확인 |
| `GET` | /schedule-api/client/approved | ?page={page} | 승인된 상담 내역 확인(내담자) |
| `GET` | /schedule-api/client/ended | ?page={page} | 종료된 상담 내역 확인(내담자) |
| `GET` | /schedule-api/counselor/approved | ?page={page} | 승인된 상담 내역 확인(상담사) |
| `GET` | /schedule-api/counselor/ended | ?page={page} | 종료된 상담 내역 확인(상담사) |

<br>

# MemoController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `POST` | /memo-api/write | X | 메모 작성 |
| `GET` | /memo-api | /:memoId | 메모 자세히 보기 |
| `GET` | /memo-api/counseling | /:scheduleId | 메모 자세히 보기 |
| `GET` | /memo-api/list | /:scheduleId | 메모 리스트 보기 |

<br>

# ReviewController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /review-api/list | /:counselorEmail | 리뷰 리스트 |
| `POST` | /review-api/save | /:scheduleId | 메모 작성 |

<br>

# BookMarkController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /bookmark/likecounselor | X | 북마크 리스트 |
| `POST` | /bookmark/setlike | /:counselorEmail | 북마크 추가 |

<br>

# StatisticsController
| Method | URL | Required | Description |
|--------|-----|----------|-------------|
| `GET` | /statistics-api/gender | X | 성별 통계 |
| `GET` | /statistics-api/month | X | 월별 통계 |
| `GET` | /statistics-api/age | X | 나이 통계 |