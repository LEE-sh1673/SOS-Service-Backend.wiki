
이 문서는 프로젝트에 사용되는 AWS 계정에 대한 초기 설정 방법을 설명합니다. 


# 사용 환경 설명

본 프로젝트는 보안을 위해 root 계정을 공용으로 사용하는 대신 각 팀원 별로 지급받은 계정을 사용합니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/de73d5fc-9b38-4649-b9ad-48bf6d3897a8)

위 그림처럼 각 팀원은 각각 IAM 사용자로 권한이 설정되어 있으며, root 계정은 가급적 사용하지 않습니다. 

발급 받은 계정의 이름은 다음과 같습니다.

| 팀원 | 사용자 이름 |
| ------ | ------ |
|  이승훈      |   `lsh`     |
|  유환주      |   `hwanju`     |
|  박설빈 |   `seolbin`     |


# 시작하기

계정 설정 방법은 총 3 단계로 나뉩니다.

1. AWS 로그인
2. MFA 기기 추가
3. 비밀번호 변경 (선택)

먼저 AWS에 접속하여 로그인합니다. 이때 [루트 사용자] 대신 [IAM 사용자]로 로그인하기를 선택합니다. 

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/1467bb80-bb52-4305-b4f9-fa2a45c50ff8)

이후 아래 그림에서 순서대로 [계정 ID], [사용자 이름], [암호]를 입력합니다. 

> [사용자 이름]은 위 표를 참고합니다. [계정 ID]와 [암호]는 별도의 공지를 참고해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/7452869a-2de3-4b16-913d-9d320deb674b)

# 사용자 별 MFA 추가

[다중 인증(MFA)](https://aws.amazon.com/ko/what-is/mfa/)은 사용자에게 암호 이외의 추가 정보를 입력하도록 요구하는 다중 단계 계정 로그인 과정입니다. 예를 들어, 사용자에게 암호와 더불어 이메일로 전송된 코드 입력, 보안 암호 질문에 응답, 지문 스캔 등을 요청할 수 있습니다.

본 문서에서는 사용자의 휴대전화를 MFA 기기로 등록하는 방법을 설명하겠습니다.

로그인 수행 후 AWS 콘솔로 이동합니다. 아래 그림과 같이 [IAM] 메뉴를 클릭합니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/8a1f445e-d2b4-41ba-b078-38c72389d96e)

이후 아래 그림에서 [MFA 추가] 버튼을 클릭합니다.

![04](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/d4fc163c-ef14-450b-8b1b-744de70a938c)


버튼을 클릭하면 아래와 같이 MFA 디바이스를 설정하는 화면이 나옵니다. 원하는 디바이스의 이름을 지정한 뒤 [다음] 버튼을 클릭합니다. 

![05](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/fabc0479-2a20-405c-ba2b-72f79f0273cb)


이후 아래와 같이 MFA 디바이스를 연동하는 화면이 나옵니다.

![06](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/e0a386b1-d56f-4aa4-9ced-97400a022e10)

이 단계의 경우 사용자의 휴대전화에 [구글 OTP](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2&hl=ko_KR)나 [DUO](https://play.google.com/store/apps/details?id=com.duosecurity.duomobile&hl=ko_KR)와 같은 인증 앱이 설치되어 있어야 합니다. 이 둘 중 하나를 선택하여 설치하고 아래 링크의 동영상 [4:26 ~ 5:25]를 참고하여 MFA 추가를 진행합니다.

[![IMAGE ALT TEXT](http://img.youtube.com/vi/RmUqvfnLHfg/0.jpg)](http://www.youtube.com/watch?v=RmUqvfnLHfg&start=266 "Video Title")

# 비밀번호 변경

마지막으로 비밀번호를 설정합니다.
이 단계의 경우 선택 사항이나, 가급적으로 비밀번호를 변경하는 것을 권장합니다.

먼저 현재 계정에서 로그아웃하고, 다시 로그인을 수행합니다.

![07](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/b45cbf72-150a-403c-80a4-e60746e89eef)

로그인 한 후 우측 상단 메뉴에서 [보안 자격 증명]을 클릭합니다.

![08](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/b557dd46-608d-4429-8560-584d6b106f05)

이후 [콘솔 암호 업데이트]를 통해 비밀번호를 변경합니다.

![09](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/cf6fe028-e4b3-48b9-b916-1b7a488fa5c6)

