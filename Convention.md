<br>  

## Git & Jira Convention 🤙
## 📌Commit Rule

생성 : `태그명 + ":" + 설명 원칙`
| 태그명 | 설명 |
| ------ | ------ |
| Feat | 기능 추가 |
| Fix | 버그 수정 |
| Design | CSS 등 사용자 UI 디자인 변경|
| Docs | 문서 수정 |
| Rename | 파일 혹은 폴더명 수정 |
| Style | 코드 포맷 변경, 생성 등 |

## 📌Branch

구조 : `master - FE/BE - feature`
- master : 최상단 branch
- FE/BE : backend, frontend 나눠서 작업
- feature branch
  - 생성 : feature-(기능)-FE/BE
  - 기능 별로 생성하여 확인 후 merge
  
## 📌Jira Rule

- 매주 월요일 sprint 시작
- 1 story point는 1시간
- 한 이슈당 story point는 4까지 권장
- Issue Type
  - Epic : 큰 단위의 업무
  - Story : Epic을 달성하기 위해 수행해야 할 업무
  - Task : Epic을 달성하기 위해 부수적인 업무(조사, 문서작업 등)
  - Sub-task : Story를 수행하기 위한 부수적인 작업
    - story point가 필요 없거나, 책정되지 않아도 되는 작업