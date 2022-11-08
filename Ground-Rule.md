## 활동 시간

- 코어 타임은 점심시간, 마스터 클래스를 제외한 10:00 ~ 19:00
- 코어 타임 이외에 작업은 팀원에게 말하고 하기, 야근, 주말 등.. 꼭 말하세요
- 코어 타임 간 게더타운 접속
  - 캠은 평상 시에 켜두고, 마이크는 필요할 때만
- 기본 스케줄은 부스트캠프 노션에 주간일정표를 따르기
  - 50분~1시간 회의/작업 시 10분 휴식
  - 지각하지 않기 → 가급적 사유를 미리 말하기
  - 지각하게 되면 스쿼트 10개
## 스케줄 공유
  - 특별한 issue 있으면 슬랙으로 팀원에게 알려주기
  - 활동 시간과 겹치는 개인 스케줄 기록하기!
## 팀 분위기
  - 무리하지 않기 (무리하기)
  - 의견이 맞지 않을 경우
    - 바로 말하며 의논하기
    - 서로 배려하며 소통하기
## Github 사용 규칙
  ### 브랜치 전략
    - Git-flow (without release)
    - main, develop, feature, hotfix
        
    ![image](https://user-images.githubusercontent.com/102232291/200448921-fd3ae739-77ef-4e6a-be68-b22d0511ccd5.png)
     
  ### Commit
    - 기능 개발이 끝날 때마다 commit
    - Commit 메시지는 git cz를 사용해 작성 
        - [https://www.npmjs.com/package/git-cz](https://www.npmjs.com/package/git-cz)
    - 메시지 제목: 작업 내용을 요약해 한글로 작성
    - 메시지 본문: 세부 내용은 따로 작성하지 않고 미리 작성한 issue를 연결
  ### Pull Request
    - 작업 당일 20시까지 PR 올리기
    - 다음날 오전 스크럼 전까지 다른 사람의 PR에 코멘트 하나씩 달기
    - 매일 오전 스크럼 시간에 전날 PR의 <b>rebase merge</b> 여부 결정
    - PR 메시지는 템플릿으로 관리 
        
    ```markdown
        ---
        name: PR template
        about: PR template
        title: ''
        labels: ''
        assignees: c99-coder, seungjae94, kimhyeongjun95, tnghd5761
        
        ---
        
        ## 작업 내용
        - 
        
        ## 전달 사항
        - 
        
        ## 참고 사항
        - 
        ```
        
  - Issue
    - 작업을 하기 전에 issue부터 작성하고 작업을 끝낼 때 commit과 연결
    - Issue 메시지는 템플릿으로 관리
        
    ```markdown
        ---
        name: issue template
        about: feature template
        title: ''
        labels: ''
        assignees: c99-coder, seungjae94, kimhyeongjun95, tnghd5761
        
        ---
        
        ## 목적
        
        >
        
        ## 작업 내용
        
        - [ ]
        
        ## 참고 사항
        
        ```
        
  ### Project
  - Todo, In Progress, Done 사용하여 이슈 관리

  ### Wiki
  - 개발 과정 기록

## 팀 회고
  1. 한 주 요약 + 잘한 점 + 부족했던 점 공유
  2. 1시간 내로 끝내기 모든 멤버가 참여하도록 독려
  3. 피어 회고의 개선점 같이 고민하기
  4. 그라운드 룰, 코드 리뷰 방식 지속적인 개선
## 개발 환경 / 기술 스택 (미정)
  - 기획/설계
    - [ ]  figma
    - [ ]  figjam (브레인 스토밍/회고)
  - common
    - [ ]  typescript
  - frontend
    - [ ]  React
    - [ ]  storybook
  - backend
    - [ ]  DB, orm 여부 등등