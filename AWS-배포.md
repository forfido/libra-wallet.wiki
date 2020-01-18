### BackEnd (walletapi)
#### 빌드
* application.yml  
> spring.profiles.active = aws
* Maven - lifecycle - install 실행

#### 이관
* 로컬에서 AWS EC2로 파일 이관  
> [local]$ scp -i .\aws-linux-surface-yhk.pem [app-root-path]\walletapi\target\walletapi-0.0.1-SNAPSHOT.jar ec2-user@15.164.10.210:~

* EC2 터미널 접속
> [local]$ ssh -i aws-linux-surface-yhk.pem ec2-user@15.164.10.210

* 계정 홈디렉토리에 있는 jar 파일을 /opt/webhosting/으로 복사
> [aws]$ sudo cp walletapi-0.0.1-SNAPSHOT.jar /opt/webhosting/

#### 실행
* 서비스 시작또는 재시작
> [aws]$ sudo service walletapi restart

