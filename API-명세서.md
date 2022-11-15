# 명세서 원본 링크
https://www.notion.so/API-369d507bcd0c46298f18298975ea30fa

# Web API

<table>
<colgroup>
  <col width="30%">
  <col width="10%">
  <col width="10%">
  <col width="10%">
  <col width="10%">
  <col width="30%">
</colgroup>
<thead><tr><td>이름</td><td>API_URL</td><td>Method</td><td>Request</td><td>Response</td><td>Status</td></tr></thead><tbody><tr><td>로그인 및 회원가입</td><td>/auth/login</td><td>GET</td><td></td><td><pre lang="json"><code>{
  "message": "로그인 성공"
}</code></pre></td><td>200</td></tr><tr><td>로그아웃</td><td>/auth/logout</td><td>POST</td><td><pre lang="json"><code>{
  "user_id": 1,
}</code></pre></td><td><pre lang="json"><code>{
  "message": "로그아웃 성공"
}</code></pre></td><td>201</td></tr><tr><td>친구 등록</td><td>/friend</td><td>POST</td><td><pre lang="json"><code>{
  "my_email": "my@gmail.com"
  "friend_email": "friend@gmail.com"
}</code></pre></td><td><pre lang="json"><code>{
  "message": "친구 등록 성공"
}</code></pre></td><td>201</td></tr><tr><td>친구 삭제</td><td>/friend</td><td>DELETE</td><td><pre lang="json"><code>{
  "my_email": "my@gmail.com"
  "friend_email": "friend@gmail.com"
}</code></pre></td><td><pre lang="json"><code>{
  "message": "친구 삭제 성공"
}</code></pre></td><td>204</td></tr><tr><td>유저 정보 조회</td><td>/user/:id</td><td>GET</td><td></td><td><pre lang="json"><code>{
  "user_id": 1,
  "email": "mailto:japari@gmail.com",
  "nickname": "japari",
  "score": 2000,
  "profile_image": "public/profile/default.jpg"
}</code></pre></td><td>200</td></tr><tr><td>유저 정보 변경</td><td>/user/:id</td><td>PUT</td><td><pre lang="json"><code>{
  "user_id": 1,
  "email": "mailto:japari@gmail.com",
  "nickname": "japari",
  "score": 2000,
  "profile_image": "public/profile/default.jpg"
}</code></pre></td><td><pre lang="json"><code>{
  "message": "유저 정보 변경 성공"
}</code></pre></td><td>201</td></tr><tr><td>유저 정보 삭제</td><td>/user/:id</td><td>DELETE</td><td><pre lang="json"><code>{ "user_id": 1 }</code></pre></td><td><pre lang="json"><code>{
  "message": "유저 삭제 성공"
}</code></pre></td><td>204</td></tr><tr><td>유저 목록 조회(친구, 랭킹)</td><td>/user/list</td><td>GET</td><td></td><td><pre lang="json"><code>{
  "friend": [
    {
      "user_id": 1,
      "email": "japari@gmail.com",
      "nickname": "japari",
      "score": 2000,
      "profile_image": "public/profile/1.jpg"
    }, 
    ...
  ],
  "ranking": [
    {
      "user_id": 32,
      "email": "bestman@naver.com",
      "nickname": "monster",
      "score": 32000,
      "profile_image": "public/profile/2.jpg"
    }, 
    ...
  ]
}</code></pre></td><td>200</td></tr><tr><td>게임 정보 목록 조회</td><td>/game</td><td>GET</td><td></td><td><pre lang="json"><code>[
  {
    "game_id": 1,
    "name": "CatchMind",
    "minimum_people": 2
  },
  ...
]</code></pre></td><td>200</td></tr></tbody></table>

# Socket Event

<table><thead><tr><td>이름</td><td>이벤트 이름</td><td>데이터</td><td>송수신자</td><td>대상</td></tr></thead><tbody><tr><td>로비페이지 채팅 보내기</td><td>chat_lobby</td><td><pre lang="json"><code>{
  "sender": "nickname",
  "message": "안녕",
  "send_time": "2022-11-14 16:40"
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>로비페이지 채팅 받기</td><td>chat_lobby</td><td><pre lang="json"><code>{
  "sender": "nickname",
  "message": "안녕",
  "send_time": "2022-11-14 16:40"
}</code></pre></td><td>서버 → 클라이언트</td><td>로비 페이지에 있는 모든 유저</td></tr><tr><td>대기방 / 인게임 채팅 보내기</td><td>chat_in_game</td><td><pre lang="json"><code>{
  "sender": "nickname",
  "message": "안녕",
  "send_time": "2022-11-14 16:40"
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>대기방 / 인게임 채팅 받기</td><td>chat_in_game</td><td><pre lang="json"><code>{
  "sender": "nickname",
  "message": "안녕",
  "send_time": "2022-11-14 16:40"
}</code></pre></td><td>서버 → 클라이언트</td><td>대기방 인원</td></tr><tr><td>[Interval] 접속 유저 목록 불러오기</td><td>get_online_user</td><td><pre lang="json"><code>{
  "users": {
    "user_id": {
      "email": "email",
      "nickname": "nickname", 
      "socket_id": "9aef2340f"
    },
    "user_id2": {
      "email": "email",
      "nickname": "nickname", 
      "socket_id": "1234asdf"
    },
  }
}</code></pre></td><td>서버 → 클라이언트</td><td>접속 중인 모든 유저</td></tr><tr><td>친구 추가 보내기</td><td>request_friend</td><td><pre lang="json"><code>{
  "sender": 1,
  "receiver": 2
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>친구 추가 받기</td><td>request_friend</td><td><pre lang="json"><code>{
  "sender": 1,
  "receiver": 2
}</code></pre></td><td>서버 → 클라이언트</td><td>친구 추가를 받은 유저</td></tr><tr><td>[Interval] 게임 방 목록 불러오기</td><td>get_game</td><td><pre lang="json"><code>{
  "rooms": [
    "game_room_id": {
      "title": "초보만",
      "game_id": 1,
      "current_people": 2,
      "maximum_people": 8,
      "private": false,
    },
    "game_room_id2": {
      "title": "고수만",
      "game_id": 2,
      "current_people": 3,
      "maximum_people": 8,
      "private": true,
    },
  ]
}</code></pre></td><td>서버 → 클라이언트</td><td>로비 페이지에 있는 모든 유저</td></tr><tr><td>게임 방 참가</td><td>join_game</td><td><pre lang="json"><code>{
  "game_room_id": 1,
  "password": "암호화_된_비밀번호",
  "user_id": 2
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>게임 방 나가기</td><td>exit_game</td><td><pre lang="json"><code>{
  "game_room_id": 1,
  "user_id": 2
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>게임 방 생성</td><td>create_game</td><td><pre lang="json"><code>{
  "title": "초보만",
  "game_id": 1,
  "maximum_people": 8,
  "private": true,
  "password": "1q2w3e4r",
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>게임 방 설정 변경</td><td>setting_game</td><td><pre lang="json"><code>{
  "title": "초보만",
  "game_id": 1,
  "maximum_people": 8,
  "private": true,
  "password": "1q2w3e4r",
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>게임 방 설정 및 참가자 정보 불러오기</td><td>get_game_info</td><td><pre lang="json"><code>{
  "title": "초보만",
  "game_room_id": 1,
  "game_id": 1,
  "minimum_people": 2,
  "maximum_people": 8,
  "participants": ["user1", "user2", "user3", "user4"],
  "private": true
}</code></pre></td><td>서버 → 클라이언트</td><td>- 처음 입장할 때
- 설정 변경이 일어날 경우
- 대기방에 누가 들어오거나 나갈 경우</td></tr><tr><td>게임 초대 보내기</td><td>invite_game</td><td><pre lang="json"><code>{
  "game_room_id": 1,
  "sender": "sender_nickname",
  "receiver": "receiver_id",
}</code></pre></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>게임 초대 받기</td><td>invite_game</td><td><pre lang="json"><code>{
  "game_room_id": 1,
  "receiver": "receiver_id"
}</code></pre></td><td>서버 → 클라이언트</td><td>게임 초대를 받은 유저</td></tr><tr><td>미디어 준비 완료</td><td>media_ready</td><td></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>미디어 준비 완료</td><td>media_ready</td><td></td><td>서버 → 클라이언트</td><td>게임방에 들어와 미디어 준비가 완료된 유저</td></tr><tr><td>피어 연결 offer 보내기</td><td>offer</td><td></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>피어 연결 offer 받기</td><td>offer</td><td></td><td>서버 → 클라이언트</td><td>offer를 받은 유저 (나중에 입장한 유저)</td></tr><tr><td>피어 연결 answer 보내기</td><td>answer</td><td></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>피어 연결 answer 받기</td><td>answer</td><td></td><td>서버 → 클라이언트</td><td>answer를 받은 유저  (먼저 입장한 유저)</td></tr><tr><td>피어 연결 icecandidate 보내기</td><td>icecandidate</td><td></td><td>클라이언트 → 서버</td><td></td></tr><tr><td>피어 연결 icecandidate 받기</td><td>icecandidate</td><td></td><td>서버 → 클라이언트</td><td>icecandidate를 받은 유저</td></tr></tbody></table>
