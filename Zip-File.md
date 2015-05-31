# 설치 프로파일

[설정 문서로 돌아가기](http://github.com/itstake/MinecraftModAutoInstaller/wiki/Setting)

이 페이지에는 설치 프로파일을 수정하여 경로를 백업/삭제 하거나 새로운 파일을 설치하는 방법을 배웁니다.

## 설치 프로파일 추가


### 설치 프로파일 등록

unzip.properties 에서 압축 파일 설정 파일을 추가합니다.

![](http://i.imgur.com/gH7igRD.png)

(형식은 properties 이름=보여질 이름 입니다.)

보여질 이름은 모드가 여러개 있을 경우 모드 선택 화면에서 보여지게 됩니다.

![](http://i.imgur.com/bWDurBQ.png)

`bc.properties=BouncingChicken a8`

`resource.properties=맑은 고딕 리소스팩(선택)`

으로 설정했을 때 표시되는 화면입니다.

### 설치 프로파일파일 만들기

기본적으로 들어있는 default.properties 파일을 이용해 설정 파일을 만듭니다.
설정 파일의 이름은 위에서 등록한 이름이여야 합니다.

![](http://i.imgur.com/D7fSyTZ.png)

#### unzippath

압축 파일의 압축을 풀 경로를 설정합니다.

예) 포지 모드 파일일 경우: mods

리소스팩 파일일 경우: resourcepacks

#### zippath

압축 파일의 경로를 설정합니다.(jar 파일 안의 /zip/ 경로가 기본입니다.)

예) un.zip 일 경우: jar 파일 안의 zip 폴더 안에 un.zip 이라는 이름으로 넣어야 인식

#### checked

기본적으로 체크되어서 설치 될지 여부를 설정합니다.(설치할 모드가 1개일경우 해당되지 않음)

`checked=false` 체크하지 않음

`checked=true` 기본적으로 체크됨

#### change

체크 여부를 사용자가 설정할 수 있는지 설정합니다.(설치할 모드가 1개일경우 해당하지 않음)

`change=false` 사용자가 바꿀 수 없음

`change=true` 사용자가 바꿀 수 있음

#### deletemode

디렉토리 삭제를 할 것인지 선택합니다.

`deletemode=false` 디렉토리 삭제를 하지 않음

`deletemode=true` 디렉토리 삭제를 함

#### deletepath

디렉토리 삭제를 한다면, 어떤 디렉토리를 삭제할 것인지 선택합니다.


예) 포지 모드 파일일 경우: mods

리소스팩 파일일 경우: resourcepacks


#### nounzip

모드 설치를 할 것인지 설정합니다.(삭제 혹은 백업만 할 때 필요합니다.)

`nounzip=false` 모드 설치를 함

`nounzip=true` 모드 설치를 하지 않음


#### backupmode

백업을 할 것인지 설정합니다.

`backupmode=false` 백업을 하지 않습니다.

`backupmode=true` 백업을 합니다.


#### backupfrompath

어떤 폴더/파일을 백업할 것인지 설정합니다.

예) 포지 모드 폴더일 경우: mods

리소스팩 폴더일 경우: resourcepacks


#### backuptopath

백업 할 파일을 어느 폴더로 옮길지 설정합니다.
비워둘 경우엔 .minecraftbackup 폴더 안에 백업됩니다.

예) 포지 모드 백업일 경우: modsbackup

리소스팩 폴더 백업일 경우: resourcepackbackup


## 압축 파일 만들기

여러분이 설치할 파일들은 괭장히 다양한 파일들일 것입니다.
여러분이 압축한 파일을 어떻게 푸는지 알아보고, 이에 대해 압축 파일을 만드는 방법을 알아봅니다.

MAI 에서 압축 파일은

unzippath 아래에 풀어집니다.
(만약 unzippath 가 versions 라면 versions 아래에 압축 파일이 풀어진다는 것이지요.)


그리고 압축 파일을 풀 때, 별도의 폴더가 생성되지 않습니다.

만약에 zip 파일 안이

![](http://i.imgur.com/fkJbRy3.png)

으로 되어 있다면,

압축을 풀었을 때

versions 안에는
![](http://i.imgur.com/AjgRfSE.png)

이렇게 압축이 풀리는 것입니다.


하지만 versions 안에 저렇게 풀리면

마인크래프트 런쳐 상에는 인식되지 않습니다.

즉 zip 파일 안에 따로 폴더를 만들어야 합니다.

![](http://i.imgur.com/nSRtPpq.png)

이렇게 말이지요.

그럼 직접 한번 만들어 봅시다.



### versions 폴더 안에 넣는 파일일 경우

versions 폴더 안에 넣는 파일이라면,

모드가 적용된 마인크래프트 버전을 설치하는 것일 겁니다.
예를 들면,
AdChat 에서 압축을 풀어 versions 에 붙여넣는 방법이나,
룻트의 한글패치에서 압축을 풀어 versions 에 넣는 것 말이지요.

이 경우에는

압축 파일에는 json 파일 하나와 jar 파일 하나가 있어야 합니다.

즉,

<버전 이름> 폴더
 - <버전 이름>.jar
 - <버전 이름>.json

이 되어야 합니다.


예를 들어 AdChat1.8.3 이라는 버전을 설치하려고 하면,

AdChat1.8.3 이란 폴더를 압축 파일 안에 넣고,

그 안에

AdChat1.8.3.jar
AdChat1.8.3.json

을 넣어 주는 것이지요.


### mods(포지 모드) 에 넣는 파일일 경우

이 경우는 간단합니다.

그냥 포지 모드 자체(jar 혹은 zip)

을 zip 파일에 넣고 압축해 주시면 됩니다.

예를 들어,

OptiFine.jar 라는 포지 모드가 있다면,

zip 파일 안에 그대로 넣어주시면 됩니다.


### saves(맵) 에 넣는 파일일 경우

이 경우도 versions 파일과 동일하게 해주셔야 합니다.

![](http://i.imgur.com/HpEbsL6.png)

이렇게 압축 파일을 열었을때 맵 파일 자체가 보이면 안되며,

![](http://i.imgur.com/BBqU3FN.png)

이렇게 먼저 폴더 하나가 보여야 합니다.

### resourcepack(리소스팩), shaderpack(쉐이더) 에 넣는 파일일 경우

그냥 zip 파일을 넣어서 그대로 압축해주시면 됩니다.

이때 반디집에서는 상단에 새로 압축을 누르신 다음,
해당하는 파일들을 뜨는 창에 끌어 넣어주신 다음에 압축해 주시면 됩니다.


## 압축파일을 설치기 안에 넣기

먼저 압축 파일의 이름을 위에서 설정한 이름 으로 변경해 줍니다.(확장자까지 포함하면 이름.zip)

다음은 MinecraftAutoInstaller.jar 를 반디집으로 열어줍니다.

![](http://i.imgur.com/TDULOQ7.png)


다음으로 zip 폴더 안에 들어갑니다.

![](http://i.imgur.com/iouKxQp.png)

그리고 스샷처럼 이름.zip 파일을 안에 넣어준 다음에 닫습니다.

