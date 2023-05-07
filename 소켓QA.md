포스트맨 등에 user 1 2 3 4 전부 로그인해서 응답 확인 필요함
 

## 로그인

- [ ] 만료된 토큰 보내면 예외처리 잘 되는지 ❌


## Chat

- [x] 방이 잘 만들어지는지
- [x] 방 만든 사람에게 single chat joinChat이 잘 날라오는지
- [x] 로비에 있는 사람에게 broadcast 잘 날라오는지
- [x] chat 정보 변경 요청이 잘 되는지
- [x] chat 정보 변경에 대한 broadcast 응답이 잘 날라오는지 
- [x] chat 입장 시 public에서 잘 입장되는지 확인
  - [x] chat 안에 있는 사람이 group chat joinchat 받는지 확인
- [x] public이ㄴ데 비번 보내면?
- [x] protected나 priovate인데 password 안넣고 create하면? (안되는거확인함)
- [x] protected 방에서 비밀번호를 입력해서 들어갈 수 있는지 확인
- [x] protected 방에서 비밀번호 없이 && 비밀번호를 잘못 입력했을 때 에러가 잘 날라오는지 확인
- [x] private 방에 invite 되는지 확인
- [x] private 방에 초대받은 사람이 입장되는지 확인
- [x] private 방에 초대받지 않은 사람이 입장되는지 확인 (안되는거확인함)
- [x] protected에서 invite받으면 비번없어도 되는지
- [x] 방 나가면 single chat leaveChat 날라오는지
- [x] 내가 마지막으로 나갈 때 broadcast deleteChat 되는지
- [x] 채팅방 admin 나갔는데 방 정보 수정 잘 날라오늗지
- [x] admin이 나갈 때 broadcast setAdmin 잘 되는지
- [x] admin이 나갈 때 group leavechat 오는지
- [x] sendMessage 잘 되는지
- [x] 다른 채팅ㄴ방 접속한 사람이 다른 채팅방 접속하려 한다면?
- [x] 채팅방 접속 아닌 상태에서 메세지 보내보기 (안보내져야함)
- [x] admin이나 오너가 kick유저 되는지 (kick당한 사람이 나가져야함)
- [x] 방에 접속한 일반유저가 kick유저 되는지 (안되야함)
- [x] 방에 접속하지 않은 일반유저가 kick유저 되는지 (안되야함)
- [x] 킥한 사람이 expired 안되었는데 들어올 수 있는지 (안되야함)
- [x] expired 끝나고도 잘 들어올 ㅅ ㅜ있는지
- [x] private에서 kick으로 나갔는데 invite하면? (expire동안 안되고 지나면  invite됨)
- [x] admin이나 오너가 mute유저 되는지
- [x] 방에 접속한 일반유저가 mute유저 되는지 (안되야함)
- [x] 방에 접속하지 않은 일반유저가 mute유저 되는지 (안되야함)
- [x] DM 받는사람한테 DM 잘 날라오는지
- [x] 아무 채팅방에도 속해있지 않은 사람에게 DM 날라아ㅗ는지 (안날라와야함)
- [x] 나와 다른 채팅방에 속한 사람에게 DM 날라아ㅗ는지 (안날라와야함)
- [x] kick당한 사람의 chat 데이터 잘 undefined하는지
- [x] 채팅 시 스크롤 맨 아래로
- [ ] DM 자기 자신한테 보내지는지 (안되야함)




## User

- [x] 이름 바꾸면 잘 바뀌고 broadcast 되는지 ❌ (수정함) 
        ( 수정되고 broadcast는 잘 날라오나, 유저가 disconnect했다가 다시 연결하면 기존 이름이 날라옴.)
        ( DB에  nickname 부분은 잘 바뀌어있음 )
        ( 수정 완료 )
- [ ] 중복된 이름 예외처리 되어있는지 ❌
        ( 예외처리 없이 가능한 것으로 확인됨 )
- [ ] update image 잘 바뀌고 broadcast되는지
  - [ ] S3에 잘 저장되는지
- [x] follow 되는지
- [x] follow된 사람을 follow하면 되는지 (안되야함) ❌ 
     ( 500 에러 발생 )
- [x] offline인 사람을 follow하면 되는지 (됨)
- [ ] 자기자신 팔로우 예외처리 되어있는지 ❌ 
    (자기 자신이 follow가 됨)
- [x] unfollow 되는지
- [ ] follow이지 않은 사람을 unfollow 해도 되는지 ❌
       ( 다만 로직상 문제는 없음 (이미 DB엔 없으니) )
- [ ] block 되는지
- [ ] unblock 되는지
- [ ] 나 자신 block도 되는지 (안되야함)
- [ ] 이미 block인 사람을 block해도 되는지 (안되야함)
- [ ] 이미 unblock인 사람을 unblock해도 되는지 (안되야함)
- [ ] block된 사람이 메세지 채팅방에 보낼 때 안보이는지 ❌
- [ ] block된 사람이 DM 나한테 보낼 때 보이는지 안보이는지



## Game

- [x] create 게임 되는지
- [x] createGame 시 name 보낼때와 안보낼때 둘 다 잘 되는지
- [x] create 게임 하면 broadcast로 남들에게 다 가는지
- [x] create 게임 하면 나에게 single create게임 날라오는지
- [x] joingame 했을 때 방 정보 잘 날라오는지
- [ ] 이미 게임에 player로 참가중인 사람에게 group join 잘 날라오는지 ❌
    (처음 게임방이 만들어지고, 그 후 joinGame하게 되면, 방에 이미 접속한 player는 group:game:join을 받음)
- [ ] 이미 게임에 watcher로 참가중인 사람에게 group join 잘 날라오는지 ❌
- [ ] 이미 방에 있는 사람이 joingame 그룹으로 누가 들어왔는지 알 수 있는지
- [ ] wathch게임 햇을 때 방 정보 잘 날라오는지
- [ ] 이미 방에 있는 사람이 watchgame 들어온사람 누가왔는지 알수 있는지
- [ ] leavegame 하면 잘 나가지는지
- [ ] 게임 시작 전, 내가 마지막으로 나갈 때 delete되는지
  - [ ] 방에 접속해있지 않은 사람
  - [ ] 방에 접속해있는사람 (2개 받아야함)
- [ ] 나가는 사람이 방의 오너도 ㅗ아니고 방에 누군가 있을때 누가나갔는지 알 수 있는지
- [ ] startgame하면 게임 시작 되는지
- [ ] movepaddle하면 group 잘 날라오는지
- [ ] 게임 시작 안했느데 movepaddle 되는지 (안되야함)
- [ ] 게임 참여 안한사람이 movepaddle 되는지 (안되야함)
- [ ] watcher가 보냈는데 movepaddle 되는지 (안되야함)



- [ ] usetSocketDto에 날라오는 name이 nick인지



