
[모바일회원가입 또는 로그인후 생체인증 추가]
1. push 등록시, 발행되는 registration_id를 별도 테이블(tableX)로, 회원정보에 입력.(tableX: mbr_no, registration_id)
2. 생체인증 추가되면, tableX에 서버에서 발급하는 secret를 저장.(tableX: mbr_no, registration_id, secret)
   아래 lib를 사용해서, 64자리 sceret생성
   SecretGenerator secretGenerator = new DefaultSecretGenerator(64);
   String secret = secretGenerator.genterate();

  - sever otp lib :  https://github.com/samdjstevens/java-totp 
  
*registration_id(구글,애플에서 발행하는 기기인증토큰)는 app에 저장한다. 앱이 삭제되면, registration_id로 삭제된다.
앱 재설치시, push등록과정에서 새로 registration_id는 구글/애플에서 발행된다.
생체인증은 로그인 후에 설정가능하며, 이 때 다시 mbr_no, registration_id로 tableX를 update한다.


[생체인증 로그인]
1.생체인증이 정상이면, app에서 registration_id로 I/F서버를 통해서 tableX에서 scret를 가져온다 
2.app에서 secret을 가지고 6자리 otp 숫자를 생성한다.(timeinterval:30초, 숫자:6,알고리즘:sha1) 아래 lib로 otp생성
 - ios otp lib : https://github.com/lachlanbell/SwiftOTP
 - android otp lib: https://github.com/samdjstevens/java-totp 
3.app에서 registration_id,otp를 I/F서버로 보내면, 
  app에서 보내온 otp와 I/F서버에서 app에서 보내온 registration_id로 tableX에서 secret를 가져와서, 서버 otp를 생성한다.
  client otp와 server otp가 동일하면, 인증성공이고 틀리면 인증실패.
4.otp가 인증되면, I/F서버에서 새로 secret를 생성해서 registration_id로 찾아서 tableX에 update한다.(보안강화목적)
5.otp가 인증되면, registration_id로 mbr_no를 찾고, mbr_no를 통해서 로그인을 진행한다.