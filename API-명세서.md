# 명세서 원본 링크
https://www.notion.so/API-369d507bcd0c46298f18298975ea30fa

# Web API

<table class="table table-bordered table-hover table-condensed">
<thead><tr><th title="Field #1">이름</th>
<th title="Field #2">API_URL</th>
<th title="Field #3">Method</th>
<th title="Field #4">Request</th>
<th title="Field #5">Response</th>
<th title="Field #6">Status</th>
</tr></thead>
<tbody><tr>
<td>로그인 및 회원가입</td>
<td>/auth/login</td>
<td>GET</td>
<td> </td>
<td>

```json
{
    “message”: 로그인 성공
}
```

</td>
<td align="right">200</td>
</tr>
<tr>
<td>로그아웃</td>
<td>/auth/logout</td>
<td>POST</td>
<td>{<br/>  user_id: &quot;f9824gqf0ag82gh2098fh&quot;,<br/>}</td>
<td>{<br/>  &quot;message&quot;: &quot;로그아웃 성공&quot;<br/>}</td>
<td align="right">201</td>
</tr>
<tr>
<td>친구 등록</td>
<td>/friend</td>
<td>POST</td>
<td>{<br/>  “my_email”: “my@gmail.com”<br/>  “friend_email”: “friend@gmail.com”<br/>}</td>
<td>{<br/>  “message”: “친구 등록 성공”<br/>}</td>
<td align="right">201</td>
</tr>
<tr>
<td>친구 삭제</td>
<td>/friend</td>
<td>DELETE</td>
<td>{<br/>  “my_email”: “my@gmail.com”<br/>  “friend_email”: “friend@gmail.com”<br/>}</td>
<td>{<br/>  “message”: “친구 삭제 성공”<br/>}</td>
<td align="right">204</td>
</tr>
<tr>
<td>유저 정보 조회</td>
<td>/user/:id</td>
<td>GET</td>
<td> </td>
<td>{<br/>  &quot;user_id&quot;: 1,<br/>  &quot;email&quot;: &quot;mailto:japari@gmail.com&quot;,<br/>  &quot;nickname&quot;: &quot;japari&quot;,<br/>  &quot;score&quot;: 2000,<br/>  &quot;profile_image&quot;: &quot;public/profile/default.jpg&quot;<br/>}</td>
<td align="right">200</td>
</tr>
<tr>
<td>유저 정보 변경</td>
<td>/user/:id</td>
<td>PUT</td>
<td>{<br/>  &quot;user_id&quot;: 1,<br/>  &quot;email&quot;: &quot;mailto:japari@gmail.com&quot;,<br/>  &quot;nickname&quot;: &quot;japari&quot;,<br/>  &quot;score&quot;: 2000,<br/>  &quot;profile_image&quot;: &quot;public/profile/default.jpg&quot;<br/>}</td>
<td>{<br/>  “message”: “유저 정보 변경 성공”<br/>}</td>
<td align="right">201</td>
</tr>
<tr>
<td>유저 정보 삭제</td>
<td>/user/:id</td>
<td>DELETE</td>
<td>{ &quot;user_id&quot;: 1 }</td>
<td>{<br/>  “message”: “유저 삭제 성공”<br/>}</td>
<td align="right">204</td>
</tr>
<tr>
<td>유저 목록 조회(친구, 랭킹)</td>
<td>/user/list</td>
<td>GET</td>
<td> </td>
<td>{<br/>  &quot;friend&quot;: [<br/>    {<br/>      &quot;user_id&quot;: 1,<br/>      &quot;email&quot;: &quot;japari@gmail.com&quot;,<br/>      &quot;nickname&quot;: &quot;japari&quot;,<br/>      &quot;score&quot;: 2000,<br/>      &quot;profile_image&quot;: &quot;public/profile/1.jpg&quot;<br/>    }, <br/>    ...<br/>  ],<br/>  &quot;ranking&quot;: [<br/>    {<br/>      &quot;user_id&quot;: 32,<br/>      &quot;email&quot;: &quot;bestman@naver.com&quot;,<br/>      &quot;nickname&quot;: &quot;monster&quot;,<br/>      &quot;score&quot;: 32000,<br/>      &quot;profile_image&quot;: &quot;public/profile/2.jpg&quot;<br/>    }, <br/>    ...<br/>  ]<br/>}</td>
<td align="right">200</td>
</tr>
<tr>
<td>게임 정보 목록 조회</td>
<td>/game</td>
<td>GET</td>
<td> </td>
<td>[<br/>  {<br/>    &quot;game_id&quot;: 1,<br/>    &quot;name&quot;: &quot;CatchMind&quot;,<br/>    &quot;minimum_people&quot;: 2<br/>  }, …<br/>]</td>
<td align="right">200</td>
</tr>
</tbody></table>

| 이름               | API\_URL     | Method | Request                                                                                                                                                                | Response                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Status |
| ---------------- | ------------ | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| 로그인 및 회원가입       | /auth/login  | GET    |                                                                                                                                                                        | {<br>  “message”: "로그인 성공"<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                            | 200    |
| 로그아웃             | /auth/logout | POST   | {<br>  user\_id: 1,<br>}                                                                                                                        | {<br>  "message": "로그아웃 성공"<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                           | 201    |
| 친구 등록            | /friend      | POST   | {<br>  “my\_email”: “my@gmail.com”<br>  “friend\_email”: “friend@gmail.com”<br>}                                                                                       | {<br>  “message”: “친구 등록 성공”<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                          | 201    |
| 친구 삭제            | /friend      | DELETE | {<br>  “my\_email”: “my@gmail.com”<br>  “friend\_email”: “friend@gmail.com”<br>}                                                                                       | {<br>  “message”: “친구 삭제 성공”<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                          | 204    |
| 유저 정보 조회         | /user/:id    | GET    |                                                                                                                                                                        | {<br>  "user\_id": 1,<br>  "email": "mailto:japari@gmail.com",<br>  "nickname": "japari",<br>  "score": 2000,<br>  "profile\_image": "public/profile/default.jpg"<br>}                                                                                                                                                                                                                                                                                                     | 200    |
| 유저 정보 변경         | /user/:id    | PUT    | {<br>  "user\_id": 1,<br>  "email": "mailto:japari@gmail.com",<br>  "nickname": "japari",<br>  "score": 2000,<br>  "profile\_image": "public/profile/default.jpg"<br>} | {<br>  “message”: “유저 정보 변경 성공”<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                       | 201    |
| 유저 정보 삭제         | /user/:id    | DELETE | { "user\_id": 1 }                                                                                                                                                      | {<br>  “message”: “유저 삭제 성공”<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                          | 204    |
| 유저 목록 조회(친구, 랭킹) | /user/list   | GET    |                                                                                                                                                                        | {<br>  "friend": \[<br>    {<br>      "user\_id": 1,<br>      "email": "japari@gmail.com",<br>      "nickname": "japari",<br>      "score": 2000,<br>      "profile\_image": "public/profile/1.jpg"<br>    },<br>    ...<br>  \],<br>  "ranking": \[<br>    {<br>      "user\_id": 32,<br>      "email": "bestman@naver.com",<br>      "nickname": "monster",<br>      "score": 32000,<br>      "profile\_image": "public/profile/2.jpg"<br>    },<br>    ...<br>  \]<br>} | 200    |
| 게임 정보 목록 조회      | /game        | GET    |                                                                                                                                                                        | \[<br>  {<br>    "game\_id": 1,<br>    "name": "CatchMind",<br>    "minimum\_people": 2<br>  }, …<br>\]                                                                                                                                                                                                                                                                                                                                                                    | 200    |

# Socket Event

| 이름                         | 이벤트 이름            | 데이터                                                                                                                                                                                                                                                                                                                                                                                       | 송수신자                    | 대상                         |
| -------------------------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | -------------------------- |
| 로비페이지 채팅 보내기               | chat\_lobby       | {<br>  "sender": "nickname",<br>  "message": "안녕",<br>  "send\_time": "2022-11-14 16:40"<br>}                                                                                                                                                                                                                                                                                             | 클라이언트 → 서버              |
| 로비페이지 채팅 받기                | chat\_lobby       | {<br>  "sender": "nickname",<br>  "message": "안녕",<br>  "send\_time": "2022-11-14 16:40"<br>}                                                                                                                                                                                                                                                                                             | 서버 → 클라이언트              | 로비 페이지에 있는 모든 유저           |
| 대기방 / 인게임 채팅 보내기           | chat\_in\_game    | {<br>  "sender": "nickname",<br>  "message": "안녕",<br>  "send\_time": "2022-11-14 16:40"<br>}                                                                                                                                                                                                                                                                                             | 클라이언트 → 서버              |
| 대기방 / 인게임 채팅 받기            | chat\_in\_game    | {<br>  "sender": "nickname",<br>  "message": "안녕",<br>  "send\_time": "2022-11-14 16:40"<br>}                                                                                                                                                                                                                                                                                             | 서버 → 클라이언트              | 대기방 인원                     |
| \[Interval\] 접속 유저 목록 불러오기 | get\_online\_user | {<br>  "users": {<br>    "user\_id": {<br>      "email": "email",<br>      "nickname": "nickname",<br>      “socket\_id”: “9aef2340f”<br>    },<br>    "user\_id2": {<br>      "email": "email",<br>      "nickname": "nickname",<br>      “socket\_id”: “1234asdf”<br>    },<br>  }<br>}                                                                                                 | 서버 → 클라이언트              | 접속 중인 모든 유저                |
| 친구 추가 보내기                  | request\_friend   | {<br>  "sender": 1,<br>  "receiver": 2<br>}                                                                                                                                                                                                                                                                                                                                               | 클라이언트 → 서버              |
| 친구 추가 받기                   | request\_friend   | {<br>  "sender": 1,<br>  "receiver": 2<br>}                                                                                                                                                                                                                                                                                                                                               | 서버 → 클라이언트              | 친구 추가를 받은 유저               |
| \[Interval\] 게임 방 목록 불러오기  | get\_game         | {<br>  “rooms”: \[<br>    game\_room\_id: {<br>      “title”: “초보만”,<br>      "game\_id": 1,<br>      "current\_people": 2,<br>      "maximum\_people": 8,<br>      "private": false,<br>    },<br>    game\_room\_id2: {<br>      “title”: “고수만”,<br>      "game\_id": 2,<br>      "current\_people": 3,<br>      "maximum\_people": 8,<br>      "private": true,<br>    },<br>  \]<br>} | 서버 → 클라이언트              | 로비 페이지에 있는 모든 유저           |
| 게임 방 참가                    | join\_game        | {<br>  “game\_room\_id”: 1,<br>  “password”: \*\*\*\*,<br>  “user\_id”: 2<br>}                                                                                                                                                                                                                                                                                                            | 클라이언트 → 서버              |
| 게임 방 나가기                   | exit\_game        | {<br>  “game\_room\_id”: 1,<br>  “user\_id”: 2<br>}                                                                                                                                                                                                                                                                                                                                       | 클라이언트 → 서버              |
| 게임 방 생성                    | create\_game      | {<br>  "title": "초보만",<br>  "game\_id": 1,<br>  "maximum\_people": 8,<br>  "private": true,<br>  "password": "1q2w3e4r",<br>}                                                                                                                                                                                                                                                             | 클라이언트 → 서버              |
| 게임 방 설정 변경                 | setting\_game     | {<br>  "title": "초보만",<br>  "game\_id": 1,<br>  "maximum\_people": 8,<br>  "private": true,<br>  "password": "1q2w3e4r",<br>}                                                                                                                                                                                                                                                             | 클라이언트 → 서버              |
| 게임 방 설정 및 참가자 정보 불러오기      | get\_game\_info   | {<br>  “title”: “초보만”,<br>  "game\_room\_id": 1,<br>  "game\_id": 1,<br>  "minimum\_people": 2,<br>  "maximum\_people": 8,<br>  "participants": \["user1", "user2", "user3", "user4"\],<br>  "private": true<br>}                                                                                                                                                                         | 서버 → 클라이언트              | - 처음 입장할 때<br/>- 설정 변경이 일어날 경우<br/>- 대기방에 누가 들어오거나 나갈 경우                     |
| 게임 초대 보내기                  | invite\_game      | {<br>  "game\_room\_id": 1,<br>  "sender": "sender\_nickname",<br>  "receiver": "receiver\_id",<br>}                                                                                                                                                                                                                                                                                      | 클라이언트 → 서버              |
| 게임 초대 받기                   | invite\_game      | {<br>  "game\_room\_id": 1,<br>  "receiver": "receiver\_id"<br>}                                                                                                                                                                                                                                                                                                                          | 서버 → 클라이언트              | 게임 초대를 받은 유저               |
| 미디어 준비 완료                  | media\_ready      | 클라이언트 → 서버                                                                                                                                                                                                                                                                                                                                                                                |
| 미디어 준비 완료                  | media\_ready      | 서버 → 클라이언트                                                                                                                                                                                                                                                                                                                                                                                | 게임방에 들어와 미디어 준비가 완료된 유저 |
| 피어 연결 offer 보내기            | offer             |                                                                                                                                                                                                                                                                                                                                                                                           | 클라이언트 → 서버              |
| 피어 연결 offer 받기             | offer             |                                                                                                                                                                                                                                                                                                                                                                                           | 서버 → 클라이언트              | offer를 받은 유저 (나중에 입장한 유저)  |
| 피어 연결 answer 보내기           | answer            |                                                                                                                                                                                                                                                                                                                                                                                           | 클라이언트 → 서버              |
| 피어 연결 answer 받기            | answer            |                                                                                                                                                                                                                                                                                                                                                                                           | 서버 → 클라이언트              | answer를 받은 유저  (먼저 입장한 유저) |
| 피어 연결 icecandidate 보내기     | icecandidate      | 클라이언트 → 서버                                                                                                                                                                                                                                                                                                                                                                                |
| 피어 연결 icecandidate 받기      | icecandidate      | 서버 → 클라이언트                                                                                                                                                                                                                                                                                                                                                                                | icecandidate를 받은 유저     |




