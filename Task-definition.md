* Client
  * Index Page Layout(Introduce) 구성  
  * Technology, Request-Demo 라우팅  
  * Login & Page business logic 구성  
  * React Build setting  
  * (추후, Story-Book / UI-Testing 작성)  

* Backend
  * 클라이언트 JS file 번들링한 빌드파일을 Nginx의 서빙 세팅  
  * MongoDB와 서버 간의 연동  
  * Mongoose에서 이미지모델의 Scheme 작성  
  * 이미지와 정보를 요청받을 때, DB에 저장하는 로직 작성  
  * 이미지 저장 후, AMI 서버에게 데이터를 요청하는 로직 작성  
    * 이 로직에서, AMI 작업이 오래 소요되므로 추후 이메일을 보라는 형태의 response를 클라이언트에게 전송  
  * AMI와 Node 서버 간의 통신도 딥러닝 작업시간을 고려해 연결을 유지해야 하므로 socket 통신으로 연결을 유지  
  * AMI에게서 온 response(high resolution image)는 socket을 통하므로, Node server는 socket receive 이벤트로 고해상도 데이터를 받는다.  
  * 기존 저장되었던 email을 참조해 이메일 전송  

* AMI
  * Django server를 미리 활성화하고, 그 서버 주소를 Backend 서버에서 참조하게 하여 데이터를 받아온다.  (기존에 사용했던 로직을 재활용하면 그대로 특정 directory에 저장)  
  * JSON file 저장 후, parsing하여 binary file 생성  
  * convert binary to png/jpeg format, make a directory(train/test)  
  * 작성된 zero-shot SR 훈련코드 실행  
  * Output 생성 후, parsing에서 생성된 image info를 JSON 객체화  
  * Django가 backend server로 JSON response 발송