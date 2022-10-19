Hose API : "http://localhost:5000";

**### User**

login : `${host}/api/auth/login`;
- mongooseDB를 통해서 Login을 지원합니다.

signUp : `${host}/api/auth/register`;
- mongooseDB를 통해서 회원가입을 지원합니다.

logout :  `${host}/api/auth/logout`;
- localstorage에서 로그인한 데이터를 삭제해주는 요청을 담당합니다.

allUser : `${host}/api/auth/allusers`;
- mongooseDB에 저장된 모든 유저를 가져 옵니다.

setAvatarRoute = `${host}/api/auth/setavatar`;
- 아바타를 설정하는 API입니다.

**### Message **

sendMessage : `${host}/api/messages/addmsg`;
- message를 전송을 하며 전송한 메시지는 mongooseDB에 저장이 되고, 이후 socket을 통해서 관리가 됩니다.

recieveMessageRoute = `${host}/api/messages/getmsg`;
- 자신이 가지고 있는 모든 메시지를 가져 옵니다.