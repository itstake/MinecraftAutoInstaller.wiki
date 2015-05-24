# 업데이트

이 문서에서는 업데이트 알림을 하는 방법을 알아봅니다.

[설정으로 돌아가기](https://github.com/itstake/MinecraftModAutoInstaller/wiki/Setting)

## 준비물

업데이트 파일을 올릴 수 있는 서버

MMAI 내부 설정


## 1.업데이트 파일이 있는 서버에 txt 파일을 만들기


먼저 업데이트 기능은 설치기 설정 파일에 적힌 버전과,
서버의 txt 파일에 적힌 버전이 동일한지 검사하고, 동일하지 않으면
설치기에 입력된 업데이트 링크로 들어가도록 되어 있습니다.

그러므로, 서버에 txt 파일을 올려 검사를 하는 것입니다.

서버에 버전 정보(예: 1.0) 이 적힌 txt 파일을 올리면 됩니다.

`1.0`
^ txt 파일 내부

## 2.설치기에서 설정하기

첫번째로 txt 파일이 있는 경로를 설정합니다.


versionlink=http://itstake.tk/mmaitest.txt

다음으로 설치기에 들어있는 모드의 버전을 입력합니다.

versionlocal=1.0

다음으로 업데이트 창의 확인을 누르면 이동할 링크를 설정합니다.

updatelink=http://itstake.tk

완료되었습니다. 이제 업데이트 기능을 사용하실 수 있습니다.



## 어떨 때 업데이트 알림이 울리는가?

versionlink 안에 있는 txt 파일의 내용과,
versionlocal 에 적힌 글자가 동일하지 않다면 업데이트 알림이 울립니다.

만약 versionlink=http://itstake.tk/mmaitest.txt 이고,
mmaitest.txt 안의 내용은

`1.0`

이며,

versionlocal=1.0

이라면 업데이트 알림은 발생하지 않지만,

versionlocal=0.9

이라면 업데이트 알림은 발생합니다.


