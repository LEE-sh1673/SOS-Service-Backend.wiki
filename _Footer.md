이 문서는 프로젝트에서 사용되는 React Native에 대한 윈도우 환경 설정 방법과 에뮬레이터 사용 방법을 설명합니다.

# 시작하기

먼저, 기본적인 React Native의 개발 환경 설정 방법은 아래 블로그 글을 참고하였습니다.

> [윈도우(Windows)에 react native 개발 환경 구축하기](https://dev-yakuza.posstree.com/ko/react-native/install-on-windows/)

- 설정 방법은 윗글을 따라가되, 프로젝트에 맞춰 설정해야 할 부분은 본 문서에 작성하였습니다.
- 본 문서에서 설명하지 않고 넘어가는 부분은 윗글을 참고하여 설정해주세요.

## 설치 과정 중 오류가 발생하는 경우

설정 과정에서 개발 환경 차이로 인해 몇 가지 문제점이 발생할 수 있습니다. 

오류가 발생하는 경우 이 [링크](https://blog.devlion.org/96)를 참고하고, 그래도 문제가 존재한다면 해당 오류에 대한 스크릿 샷과 함께 카카오톡으로 공유해주세요.

# Nodejs 설치

> ⚠ 윗글의 [**Nodejs 설치**] 부분 대신 이 부분을 참고하여 진행해주세요

React Native를 실행시키기 위해서 Nodejs가 필요합니다. 

본 프로젝트에서는 nodejs를 직접 설치하는 대신 [nodeenv](https://github.com/ekalinin/nodeenv)라는 프로그램을 사용합니다. nodeenv란 nodejs에 대한 가상환경 (virtual environment)을 지원하는 도구로, node 버전을 유동적으로 설정할 수 있도록 도와줍니다. 자세한 설명은 이 [링크](https://jojoldu.tistory.com/569)를 참고해주세요.

이제 nodeenv를 설치해보겠습니다. 이때 설치를 위해서 python 3.5+ 버전이 필요합니다. python 설치 방법의 경우 윗글이나 인터넷을 통해 설치를 진행해주세요. python 설치 이후 nodeenv를 설치합니다. 아래와 같이 `pip install nodeenv` 명령어를 cmd 혹은 powershell에서 실행합니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/cfb161c4-ca26-4b97-afc9-675a83db9a12)

설치가 성공적으로 수행되었다면 아래와 같이 설치된 버전을 확인해주세요. 이때 설치되는 버전은 개발 환경에 따라 다를 수 있습니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/13c6c057-280e-4c25-8e6a-6f4e1d9f69c6)


# 프로젝트에 nodeenv 적용하기

이제 프로젝트에 nodeenv를 적용해보겠습니다. 
powershell이나 cmd를 열어 프로젝트 루트 위치로 이동해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/af095a40-f605-401c-9db1-dabe58564cfb)

이 위치에서 nodeenv를 통해 가상 환경을 설정합니다. 현재 프로젝트에 필요한 nodejs 버전은 별도로 명시되어 있지 않기 때문에 최신 LTS 버전을 설치합니다. 현재 공개된 최신의 LTS 버전은 `18.17.1`입니다.  아래와 같이 명령어를 작성해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/7a0afd53-490a-4a70-a8a5-205eb5380171)

위 명령어를 실행하면 `env-18.17.1`라는 디렉토리가 생성됩니다.
`env-18.17.1`는 Node 18.7.1 버전을 담고 있는 가상 환경이 구성되어있습니다.
그래서 가상환경 접속을 할때는 이 디렉토리를 통해서 한다고 보시면 됩니다.

> ⚠ 위에서 만든 `env` 파일이 공유 저장소에 올라가지 않도록 주의해주세요.

가상 환경 구성이 되었으니, 아래 명령어를 통해 가상 환경 활성화를 해보겠습니다.
아래와 같이 `env`의 `Script` 디렉토리로 이동합니다. 이후 아래 명령어를 수행합니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/0ae366c8-aa1a-404b-9ae7-863f76b9ea17)

그럼 위 그림처럼 가상 환경이 활성화되는 것을 확인할 수 있습니다.

이제 위 상태에서 [**React Native CLI 설치**]부터 [**안드로이드 스튜디오 SDK 설정**]까지 진행해주세요.

# React Native 실행

본 프로젝트에는 이미 React Native 모듈이 존재하므로 이를 실행하는 방법을 설명하겠습니다.
실행 전에 다시 한번 `adb` 및 node, npm 등이 제대로 설치되어 있는지 확인해주세요.

React Native를 실행하기 전에 먼저 해당 모듈에서 사용하는 환경 설정 파일 (`.env`) 파일을 만들어야 합니다.
이는 외부 설정 파일로써, 보통은 저장소에 commit되지 않기 때문에 개발 환경에서 별도로 만들어주어야 합니다.

아래와 같이 `frontend\rnClient` 디렉토리 내에 `.env` 파일을 생성해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/349871b3-d6d9-45a6-8ed1-ea3a0441b869)

현재 외부 설정 값은 백엔드 API 서버 밖에 없습니다. 아래와 같이 작성해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/c01062bf-8936-489e-bcb9-ce45bc585509)
 
이제 필요한 설정은 모두 끝났습니다. React Native를 실행시켜보겠습니다.

> **참고**: 실행 전에 필요한 종속성이 모두 설치되었는지 확인해주세요. `node_modules`가 존재하지 않거나 실행 과정 중 에러가 발생하였다면 `rnClient` 디렉토리 위치에서 `npm install` 명령어를 수행해주세요.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/c4940050-b849-4a91-b18a-6c20ba988202)

이제 실행시켜보겠습니다. `package.json` 파일을 보면 우리가 실행시킬 수 있는 명령어들이 정의되어 있습니다.
이 중 `react-native run-android`에 해당하는 명령어를 실행시킵니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/73de4099-ae7f-427f-b7ba-0e33d0bb20ad)

수행에 성공할 경우 빌드 과정을 거쳐 아래 그림과 같이 에뮬레이터가 실행되는 것을 확인할 수 있습니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/855d17e4-9d8a-414c-94ed-279ad1e2fe7b)

# 에뮬레이터 사용 방법

여기서는 간단하게 클라이언트에서 요청 및 응답에 대한 상태 값을 에뮬레이터에서 확인하는 방법에 대해 설명하겠습니다.

에뮬레이터를 선택하고 `ctrl + m`을 누르면 DevMenu가 나타납니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/a332035d-2a45-4d03-b94f-dceaa9037ede)

위 메뉴에서 애플리케이션 개발에 필요한 여러 옵션들을 설정할 수 있습니다.
화면에 [Show Element Inspector]를 클릭합니다.

클릭하면 화면 하단에 성능 및 네트워크와 같은 여러 요소를 검사할 수 있는 화면이 나타납니다. 

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/6ec732de-e6dc-4278-9cab-ce1b7c3d2769)

위 화면을 통해 클라이언트의 요청 정보나 서버로부터 오는 응답 정보를 간단하게 확인할 수 있습니다. 
예를 들어 로그인을 요청하는 경우 [network] 탭에서 http 요청 및 응답 정보를 확인할 수 있습니다.

![image](https://github.com/LEE-sh1673/SOS-Service-Backend/assets/67586161/287b6363-dc97-47d1-a149-52eab1782496)
