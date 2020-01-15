### BackEnd (walletapi)
#### 빌드
* application.yml  
`spring.profiles.active = aws`
* Maven - lifecycle - install 실행
* 파일 이관  
`LocalPC$ scp -i .\aws-linux-surface-yhk.pem [app-root-path]\walletapi\target\walletapi-0.0.1-SNAPSHOT.jar ec2-user@15.164.10.210:~`  

`aws$ sudo cp walletapi-0.0.1-SNAPSHOT.jar /opt/webhosting/`

* 서비스 재시작  
`aws$ sudo service walletapi restart`

