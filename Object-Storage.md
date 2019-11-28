## Flow
1. Client 에서 `/upload` 엔드 포인트로 게시물 데이터와 사진 정보를 전송한다.
2. Server에서 Object storage에 이미지 사진을 전송한다.
3. Object storage로 부터 url을 반환 받는다.
4. url을 반환 받으면, 초기에 받았던 게시물 데이터와 함께 DB에 추가한다.