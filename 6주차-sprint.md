## Sprint

### 정소영  
- 예외처리 페이지
    - 400대랑 500대
- 알람 기능 bug해결
    - 팔로우 버튼 넣기
    - 게시글 이동 링크 수정
- 새게시물 페이지 
    - UI 변경
        - input file custom
        - button custom
    - Bug
        - image format만 보내지도록
        - 글자수 제한  

[option]
- 개발자페이지 main 구현
    - 등록한 app에 대해 clientId와 Secret 확인할 수 있도록
- 검색기능 Impv
    - full search text 도입

### 남정호  
- 상세 페이지 리팩토링
- 개인 정보 페이지 제작

### 김재현  
- 유저페이지, 검색결과페이지 버그 해결
- 비공개 계정 처리

### 전형진  
- 회원가입 & 로그인 기능 구현
    - 회원가입 기능
        - 회원가입 레이아웃 구성
        - 회원가입 요청 & 응답
            - 회원가입 입력 폼 validation
            - myInfo 정보를 쿠키로 설정
        - 회원가입 성공 시 메인페이지를 렌더링
    - 로그인 기능
        - 로그인 레이아웃 구성
        - 로그인 요청 & 응답
            - 로그인 입력 폼 validation
            - myInfo 정보를 쿠키로 설정
        - 로그인 성공 시 메인페이지를 렌더링
        
- 메인게시물 해시태그 & 사람 태그 기능 구현
    - `#`으로 시작하는 문자열인 경우 해시태그로 변환
    - `@`으로 시작하는 문자열인 경우 사람태그로 변환
    - 좋아요 목록 모달에 팔로우 버튼 연동

- OAuth 2.0 Server
    - passport strategy 구현
    - OAuth Server를 테스트할 Client 구현
    - OAuth Server의 Docs 작성