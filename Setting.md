# 설치기 설정하기

MMAI 로 어떻게 쉽게 간편 설치기를 만들까요?

이 방법만 따라하면 쉽게 할 수 있습니다.


## 준비물

MMAI 를 열 수 있는 압축 프로그램

[반디집](http://bandisoft.co.kr/bandizip) 을 추천합니다.(알집의 경우는 jar 파일이 인식되지 않는 경우가 있을 수 있습니다.)

[MMAI](http://github.com/itstake/MinecraftModAutoInstaller/releases)

설치할 모드/맵/리소스팩 혹은 기타 파일

## 설정파일 설정하기

다운받은 MMAI.zip 의 압축을 풉니다.

![](http://i.imgur.com/KvIOczX.png)

반디집을 이용해 MMAI 베이스(MinecraftModAutoInstaller.jar) 파일을 엽니다.

![](http://i.imgur.com/bdzBTpd.png)


settings 폴더로 들어갑니다.

![](http://i.imgur.com/QZYoAKZ.png)


파일을 임의의 폴더로 끌어넣습니다.

![](http://i.imgur.com/hMiW1mK.png)


파일을 엽니다.

![](http://i.imgur.com/7x0a3vU.png)

### 각 설정 항목

#### title

설치기의 제목을 설정합니다.

![](http://i.imgur.com/TGGFsjH.png)
(title=모드 설치기 일때)

#### color

설치기의 색을 설정합니다.

[색 코드](https://github.com/itstake/MinecraftModAutoInstaller/wiki/Color Code) 참조

#### installcom

설치가 완료되었을때 뜨는 메시지를 설정합니다.(\n 으로 새줄을 넘깁니다.)

![](http://i.imgur.com/z0PJPuw.png)(installcom=설치가 완료되었습니다!\n마인크래프트를 켜고 플레이하세요! 일때)


#### unzippath

zip 파일을 압축풀 경로를 설정합니다.(기본 경로는 (사용자)/AppData/Roaming/.minecraft 입니다.)

자세한 정보는 [압축 파일](https://github.com/itstake/MinecraftModAutoInstaller/wiki/Zip File) 참조

#### description

설치할 것의 설명을 설정합니다.(\n 으로 새줄을 넘깁니다.)

![](http://i.imgur.com/idBJyhY.png)(description=모드를 설치합니다. \n설치하시기 전, 런쳐와 마인크래프트를 종료해 주세요. 일때)

#### profilename

마인크래프트 런쳐에 추가될 프로파일을 설정합니다.(없다면 비워두세요.)

![](http://i.imgur.com/J9jk6Qk.png)(profilename=minecraftautoinstall 일때 마인크래프트 런쳐에 기본 설정되는 프로파일)


#### profileversion

추가될 프로파일에 기본 설정될 버전을 설정합니다.(profilename 이 없다면 비워두시고, 있다면 필수입니다.)

![](http://i.imgur.com/ZLSHHtg.png)(profileversion=1.8.5 일때 마인크래프트 런쳐에 기본 설정되는 프로파일 버전)

#### endlink

설치가 완료되면 자동으로 이동될 링크를 설정합니다.(http:// 포함)

만약 endlink=http://naver.com

이라면 설치 완료 버튼을 눌렀을 시 네이버와 http://itstake.tk/mmai 가 함께 표시됩니다.


#### versionlink, versionlocal,updatedescription,updatelink

업데이트 알림 관련 설정입니다.

자세한 정보는 [업데이트](https://github.com/itstake/MinecraftModAutoInstaller/wiki/Update) 참조



## 선택: 아이콘 변경하기

jar 파일을 연 후,
img 폴더를 찾아 그 안에 logonoback.png 이라는 이름으로 아이콘을 바꿔 주세요.
크기는 156x156 이상의 정사각형을 추천합니다


## 선택: exe 로 변환하기

아까 압축을 풀은 MMAI 폴더에 갑니다.

![](http://i.imgur.com/KvIOczX.png)

자신이 설정한 jar 파일의 이름이 MinecraftModAutoInstaller.jar 인지 확인하고,
ExePacking.bat 파일을 실행합니다.


![](http://i.imgur.com/fU3D89Z.png)

파일 생성이 완료되었습니다.