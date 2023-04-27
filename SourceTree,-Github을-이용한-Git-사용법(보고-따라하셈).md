# 서론
혼자서 간단한 프로그램을 개발한다 치면 평소에 하던 대로 본인 컴퓨터에 프로그램 파일을 저장하고  
개발을 할 때마다 프로그램 파일을 열어서 수정하고 저장하면 끝이다.  
  
그런데 **대형 프로젝트를 진행하거나 여러 사람과 협업을 할 때**는 이러한 방식으로 개발하기 곤란하다.  
그럴 때 **Git과 같은 분산 저장소를 이용하면 편하다.**  
왜 이걸 쓰느냐

## Git을 쓰는 이유  
> - **버전 관리 및 백업용**  
> 만약 본인이 새로운 기능을 추가해봤는데 무시무시한 에러를 일으켜서 프로그램이 개판이 되었다.  
> 그래서 이전 버전으로 되돌리고 싶은데 여러 파일을 이미 저장해버려서 돌이킬 수가 없다면?  
> Git을 이용하면 프로그램이 개판 나기 전 상태로 되돌아갈 수 있다.  
> - **참여하는 개발자들의 파일 공유**
> 개발자 A가 기능 A를 개발했고 개발자 B가 기능 B를 개발했다.  
> 둘이 만든 기능을 통합하려면 어떻게 할까?  
> Git을 이용하면 개발자 A가 기능 A의 코드를 Git에 올리고 개발자 B가 기능 B의 코드를 Git에 올린다.  
> 그러면 원더풀! Git이 두 개발자의 코드를 자동으로 통합해준다!  
> 이제 개발자 A와 B는 각자 컴퓨터에서 Git에 올라온 통합 코드를 각자 내려받아 바로 확인해볼 수 있다!  

## 용어 정리
Git은 다양한 분산 저장소 기술 중 하나이고  
GitHub은 이 Git을 웹 상에서 사용할 수 있게끔 해주는 웹사이트이며
SourceTree는 Git을 GUI로 사용할 수 있게끔 해주는 프로그램이다.  
(Git <-> SourceTree 관계가 DB로 따지면 MySQL <-> MySQL Workbench임)  

## 글 작성 의도  
처음 Git, Github 등을 사용하려면 매우 복잡하게 보인다.  
심지어 구글에 검색해보면 사람들이 겁나게 복잡하게 써놔서 봐도 감이 안 잡힌다.  
이 글을 보고 따라하면서 감을 익혀보자.  

# 사용법
이제 사용법을 알아보자.  

## 1. Github(원격)에서 내 콤퓨타(로컬)에 개발 코드 다운 받기

### 1-1 내 콤퓨터에 적절한 작업 폴더를 하나 만들어준다.
<img width="806" alt="0" src="https://user-images.githubusercontent.com/96714275/234843189-eb73ca6a-e3ce-4832-8208-f9382fee5e44.png">  

  
**작업할 빈 폴더를 생성한다.**
본인은 Documents 디렉토리에 Gi_Project로 폴더를 만들어봤다.  

### 1-2 SourceTree를 켠 후 새 탭을 연다.
<img width="690" alt="1" src="https://user-images.githubusercontent.com/96714275/234843507-0aa947d2-42a3-485b-9a42-d66efc5fc94f.png">   

빨갛게 표시된 **Create 버튼을 누른다.**   
만약 SourceTree를 켰는데 위 같은 화면이 안 뜬다면 상단에 New tab 옆에 보이는 + 버튼을 누르면 된다.  

### 1-3 Git과 작업 폴더를 연동한다.
<img width="690" alt="2" src="https://user-images.githubusercontent.com/96714275/234843469-d31dea06-01ad-4054-b573-f6ca5364fac6.png">  

그러면 위와 같은 화면이 뜨는데 숫자에 맞게 아래 과정을 거친다.  
① **작업 폴더 선택** : 아까 생성한 작업 폴더(본인은 Gi_Project)를 선택한다.  
② **원격 저장소 선택** : 당연히 Git, Github을 쓸 것이므로 Git을 선택한다.  
③ **생성** : 다 됐으면 생성 버튼을 누른다.    

<img width="690" alt="3" src="https://user-images.githubusercontent.com/96714275/234844448-08eea18d-2926-480b-9c83-f1366f317877.png">  

생성 버튼을 누르면 위와 같이 겁을 주는데 이미 만들어진 폴더에다 Git 연동할거냐 묻는 메시지이다.  
우리는 빈 작업 폴더를 미리 만들어 둔 것이므로 무시까고  
**예를 누른다.**  


### 1-4 GitHub(원격)과 내 콤퓨타의 작업 폴더(로컬)를 연동한다.
<img width="690" alt="4" src="https://user-images.githubusercontent.com/96714275/234844811-f40f6cf3-9f39-4512-83e2-6aa886c62cf7.png">  

위의 과정이 잘 이루어졌다면 위 화면과 같이 뜰 것이다.  
오른쪽 위에 원격 버튼에 느낌표를 띄우며 어그로를 끌고 있다.  
**원격 버튼을 눌러보자.**  


<img width="690" alt="5" src="https://user-images.githubusercontent.com/96714275/234845502-00cfbe12-0929-495c-9b37-f27ce1fd43d6.png">  
  
뭔가 또 겁을 주는데 모르겠고  
**설정을 누른다.**  

<img width="690" alt="6" src="https://user-images.githubusercontent.com/96714275/234845585-93a0b451-1d7d-4f7e-a769-6a63ba6d9cb2.png">  
  
① **원격 탭을 선택하고**  
② **추가 버튼을 누른다.**  
  
<img width="800" alt="7" src="https://user-images.githubusercontent.com/96714275/234845767-109e70cb-08c3-4d07-8ae5-7a8b19a028eb.png">  
  
웹 브라우저를 하나 띄워서
받아올 소스코드가 포함된 Github의 레포지토리로 접속한다.  
우리는 본인의 Github 계정 hcm1206의 Gi 레포지토리를 메인 원격 저장소로 둘 것이다.  
해당 **Github 주소를 복사한다.**  
  
<img width="690" alt="8" src="https://user-images.githubusercontent.com/96714275/234846219-673be7af-fe63-4dc1-8a40-b3d871ccacbf.png">  
  
다시 SourceTree로 돌아와서  
① URL/경로에 아까 그 **주소를 붙여넣기한다.**  
② 다 됐으면 **확인**  
  
<img width="690" alt="9" src="https://user-images.githubusercontent.com/96714275/234846725-4e5f8179-ce10-4fd7-a72f-1156fe3802f1.png">  
  
원격 저장소 경로에 입력한 주소가 잘 뜨면 된 것이다.  
제대로 되었으면 **확인**  
  
<img width="690" alt="10" src="https://user-images.githubusercontent.com/96714275/234846873-49b2fd98-7bf7-4b61-a0cb-c57f7e81b5c1.png">  
  
이제 원격 저장소와 로컬 폴더가 연동이 되었다.  
원격 저장소의 파일을 받아오기 위해 **Pull을 누른다.**  
  
<img width="690" alt="11" src="https://user-images.githubusercontent.com/96714275/234847028-5aacfd74-0c20-40e2-b50b-f1c6d576b2d6.png">  
  
① 먼저 **새로고침**을 누른다. 안 누르면 원격 브랜치가 안 뜰 수 있음  
② 그리고 **가져오기 위한 원격 브랜치를 눌러보자.**  
  
<img width="686" alt="12" src="https://user-images.githubusercontent.com/96714275/234847362-823c1176-cb54-4c76-938e-1b2aba2ba556.png">  
  
그러면 원격 branch 목록이 뜰 것이다.  
여기서 **적절한 branch를 선택**한다.  
지금은 main 밖에 없으니 main을 선택한다.  
이 branch에 관해선 아래에서 좀 더 설명함  
  
<img width="690" alt="13" src="https://user-images.githubusercontent.com/96714275/234847584-3a5c100d-8a38-4651-92e1-22f760df4739.png">  
  
잘 선택되었는지 확인하고  
**Pull 버튼 클릭**  
  
<img width="690" alt="14" src="https://user-images.githubusercontent.com/96714275/234847671-414550e2-b859-4866-bff0-f215dda71159.png">  
  
다 됐으면 받아와졌는지 확인해보기 위해  
왼쪽의 **Histroy 탭 클릭**  
  
<img width="1280" alt="15" src="https://user-images.githubusercontent.com/96714275/234847809-9aba2ef9-c630-4224-9013-e18fc55a20f3.png">
  
문제 없이 진행했다면 주황색 부분처럼  
**원격(origin/뭐시기)와 로컬(master)이 동기화되어 같은 라인에 위치할 것이다.**
이제 작업 폴더에 들어가보면 Github에 올라온 파일과 동일한 파일들이 다운로드되어 있을 것이다.  
빙고!  

## 2. 원격 Branch와 로컬 Branch 생성  

### 왜 Branch를 쓰는가  
지금까지 원격 저장소(Github)의 최종본 버전 파일(origin/main)과 로컬 저장소(느그 콤퓨타)의 최종 본 버전 파일(master) 상에서 Git을 조작했다.  
그런데 실제 프로젝트에서는 이러면 안 된다.  
말 그대로 (원격)origin/main과 (로컬)master의 최종 본이 와야 하는데  
한창 개발 중인 버전의 코드를 저따가 몽땅 박아버리면 코드가 작살 날 확률이 높다.  
따라서 **branch를 만들고** 최종본용, 통합 테스트용, 개인 개발용 등등의 **역할을 나누어 코드를 관리하는 것**이다.  
  
그럼 어떻게 하는지 알아보자  
  
### 2-1 원격 Branch 생성  
<img width="1280" alt="20" src="https://user-images.githubusercontent.com/96714275/234849602-31db8f06-39a9-4b1c-8c8a-3f4a9c652987.png">  
  
먼저 본인이 작업할 용도의 원격 Branch를 생성해보자.  
Github의 Gi 레포지토리 페이지에 들어가서 상단 가운데에 보이는 **branch를 눌러보자.**  
  

<img width="1280" alt="21" src="https://user-images.githubusercontent.com/96714275/234849917-2dcb00d5-a8f8-4438-8f8c-6e534663c529.png">  
  
우상단의 **New Branch 클릭**  
  
<img width="1280" alt="22" src="https://user-images.githubusercontent.com/96714275/234849994-82dbdf4e-5411-4362-bb52-8748e4044313.png">  
  
① **branch 이름을 넣는다.**  
② **Create branch 클릭**  
본인은 본인 아이디 hcm1206을 브랜치 명으로 함  
  
<img width="1280" alt="23" src="https://user-images.githubusercontent.com/96714275/234850258-9c50d036-cf48-4aee-9868-e9d0de6533aa.png">  
  
만들었다면 **파란색으로 표시된 부분에 님이 생성한 branch가 보일 것이다.**  

### 2-2 로컬 Branch 생성  
<img width="1280" alt="24" src="https://user-images.githubusercontent.com/96714275/234850427-af8c1262-224b-4401-9764-65f74699b8de.png">  
  
원격 Branch를 생성했다면 이제 느그 콤퓨타에도 동일한 Branch를 생성해서 연동해야겠지?  
SourceTree를 켜서 상단의 **패치를 누른다**.  
  
<img width="1280" alt="25" src="https://user-images.githubusercontent.com/96714275/234852089-52121bd5-bf9a-4383-ae2f-bf8b3e6c337f.png">  
  
패치는 원격 저장소에서 변경된 사항이 있다면 그걸 표시해주는 기능이다.  
**Git과 관련된 작업을 시작하기 전에 항상 패치를 누르는 것을 강력히 권장한다.**  
  
패치를 했다면 **주황색 표시된 부분에 아까 생성한 원격 브랜치(origin/{브랜치 명})이 뜰 것**이다.  
확인했으면 상단에 **브랜치 클릭**  
  
<img width="1280" alt="26" src="https://user-images.githubusercontent.com/96714275/234852312-721e8409-ff49-4b34-bd80-178aac36e71b.png">  
  
원격 브랜치와 비슷하게 하면 된다.  
① **브랜치명 입력**  
② **브랜치 생성 클릭**  
브랜치명은 안 헷갈리게 원격 브랜치와 동일한 이름으로 하는게 좋을 것이다.  
우리는 똑같은 이름의 로컬 브랜치와 원격 브랜치를 서로 연동할 것이다.  
  
<img width="1280" alt="27" src="https://user-images.githubusercontent.com/96714275/234852831-5a15adee-b312-4ac8-9712-72d0a7fc2cdb.png">  
  
로컬 브랜치가 잘 생성되었다면 주황색과 같이 뜬다.  
지금은 원격 브랜치와 로컬 브랜치가 모두 동일한 상태에 있기 때문에 같은 라인에 뜬다.  
그런데 브랜치 상태에 따라 주황색으로 표시된 브랜치가 다른 위치에 있을 수 있다.  
이는 아래에 이어지는 설명을 보면서 이해해보도록 한다.  

어쨌든 우리는 원격 브랜치와 로컬 브랜치를 생성에 성공했다.  
지화자!  
  
## 3. 로컬 폴더(브랜치)에서 작업 후 원격 브랜치로 업로드(Push)  
  
브랜치가 갖춰졌으면 이제 본인 로컬 폴더에서 작업을 하면 된다.  
이제 작업한 결과를 원격 Git에 업로드하는 방법을 살펴본다.  
**이 파트가 앞으로 가장 많이 수행할 Git 관련 작업이므로 확실하게 알아두고 모르겠으면 다시 와서 보도록**  
  
### 3-1 본인 콤퓨타에서 작업 종료 이후

<img width="801" alt="28" src="https://user-images.githubusercontent.com/96714275/234854032-857030d6-5f10-4035-b7b4-e9d972ac5fc9.png">  
  
머리를 쥐어뜯으며 완성한 나의 버러지같은 작업 내용을 로컬 폴더에 저장했다고 치자.  
본인은 머리를 쥐어뜯으며 작성한 텍스트 파일을 위와 같이 저장하였다.  
  
<img width="1280" alt="29" src="https://user-images.githubusercontent.com/96714275/234854343-f78757f3-1301-4821-ac22-dbf99d14f921.png">  
  
작업 내용을 저장했다면 위와 같이 **저장하지 않은 변경사항이 뜰 것**이다.  
님이 새로 작성한 코드가 Git(로컬, 원격 모두)에 반영되지 않았다는 뜻이다.  
그럼 반영을 해야겠지?  
  
**그 전에 왼쪽에서 브랜치가 제대로 선택되었는지 꼭 확인해야 한다.**  
아까 님이 만들어뒀던 **개인 로컬 브랜치(위 화면의 경우 hcm1206 브랜치)를 선택해서 굵게 강조되어 있는 상태로 만들어야 한다.**

### 3-2 작업 내용을 로컬 브랜치에 연동(커밋)
<img width="1280" alt="29" src="https://user-images.githubusercontent.com/96714275/234856325-8a714c37-c89a-4033-b2fe-d204c8cdc72a.png">  
  
아까 그 화면에서 왼쪽 위에 어그로를 끌고 있는 **커밋을 누른다.**  
  
<img width="1280" alt="30" src="https://user-images.githubusercontent.com/96714275/234856722-96582100-1275-4215-a5b3-bb9e87c9b7dd.png">  
  
그러면 **스테이지에 올라가지 않은 파일 부분에**  
**님이 수정한 파일 목록이 뜬다.**  
위 화면의 경우 내가 수정한 텍스트 파일이 수정되었다고 뜨고 있다.  
**모두 스테이지에 올리기를 클릭한다.**  
  
<img width="1280" alt="31" src="https://user-images.githubusercontent.com/96714275/234857288-34751007-f7d4-451c-9447-6787d064d0c4.png">  
  
그러면 파란색 표시된 부분과 같이  
**스테이지에 올라간 파일 부분에 님이 수정한 파일 목록이 올라간다.**  
  
올라간 걸 확인했으면  
**아래 텍스트 입력 공간에 수정한 내용을 적어준다.**  
이 텍스트 공간은 다른 개발자에게 님이 뭘 수정했는지 알려주는 주석 역할을 한다.  
제대로 된 프로젝트는 저 부분도 정해진 양식을 따라야 한다고 하는데  
우리는 그딴 거 없고 그냥 알아볼 수 있게만 적어주면 된다.  
  
다 했으면 오른쪽 아래 **커밋 버튼 클릭**  
  
<img width="1280" alt="32" src="https://user-images.githubusercontent.com/96714275/234858274-dfaec9c1-51b4-4276-9c69-19eb727021c3.png">
  
커밋이 됐으면 이제 님 로컬 브랜치와 아까 작업한 내용이 연동이 되었다.  
"저장하지 않은 변경사항" 부분이 없어지고 로컬 브랜치(위 화면에서는 hcm1206)가 상단으로 올라와 있다.  
저렇게 되었으면 성공이라 보면 된다.  
  
### 3-3 로컬 브랜치를 원격 브랜치에 연동(푸쉬)  
<img width="1280" alt="32" src="https://user-images.githubusercontent.com/96714275/234859174-879fc5ee-49c3-49aa-a291-f2e9324b38e8.png">  
  
왼쪽 위에 Push를 누른다.  
  
<img width="1280" alt="33" src="https://user-images.githubusercontent.com/96714275/234859729-13896ac0-258a-4eca-be3b-2c16d745135a.png">  
  
그럼 위 화면이 뜨는데 여기서 잘 생각해야 한다.  
우리는 로컬 브랜치 hcm1206에서 원격(리모트) 브랜치 hcm1206으로 변경한 코드 내용을 업로드하려 한다.  
이에 맞게 **①에 해당하는 부분을 잘 설정한다.**  
  
앞서 언급한 내용을 잘 상기하자.  
동일한 이름의 로컬 브랜치와 원격 브랜치를 서로 연동해야 한다.  
우리는 hcm1206 로컬 브랜치에 커밋했으니 똑같은 이름의 hcm1206 원격 브랜치로 설정하면 된다.  

잘 설정되었는지 체크하고 **Push 클릭**
  
<img width="1280" alt="34" src="https://user-images.githubusercontent.com/96714275/234860901-ee92bf3d-b37f-416e-9839-059f14100283.png">  
  
잘 되었으면 주황색 부분처럼  
로컬 브랜치(hcm1206)과 원격 브랜치(origin/hcm1206)이 동일한 위치에 있다.  
원격 브랜치는 origin/으로 시작하니 잘 구분해두도록  
  
아무튼 여기까지 했으면 님이 작업한 내용이 원격 브랜치에 잘 저장되었다는 뜻이다.  
님이 개인적으로 작업한 파일은 이 3번 과정만 거쳐서 Git에 올리면 된다.  
나머지 각자 코드 통합이나 브랜치 관리같은 과정은 같이 모여서 진행해야 하니까 이 정도만 스스로 할 줄 알면 될 듯  
  
## 4. 브랜치 통합 예시(원격 개인 브랜치 <- 원격 최종(main) 브랜치 통합 예시)

원격 브랜치 통합은 주로 본인이 주도해서 할 것이지만 뭐 참고해두면 Git 사용에 도움이 될 것이다.  
님이 직접 할 필요는 없으니 이해 안 되면 넘어가도 됨  
  
지금부터 우리가 할 일은 로컬 최종본(master) 브랜치에 개인 작업본(hcm1206) 브랜치의 내용을 반영하여  
master 브랜치에 hcm1206 브랜치의 내용을 통합할 것이다.  
  
아래와 같은 과정을 거칠 것이다.  
> - 0. 먼저 master 로컬 브랜치와 main 원격 브랜치가 서로 동기화가 되어있다고 가정한다.  
> 동기화가 안되어있다면 패치, 풀을 통해 동기화를 해준다.  
> - 1. hcm1206 원격 브랜치를 master 로컬 브랜치에 Push한다.((원격)hcm1206과 (로컬)master 브랜치 동기화)  
> - 2. master 로컬 브랜치를 main 원격 브랜치에 Push한다.((로컬)master와 (원격)master 브랜치 동기화)  
  
참고로 로컬은 master, 원격은 main이 서로 동기화되어야 할 최종본 브랜치이다.  
  
### 4-1 (원격)개인 브랜치의 내용을 (로컬)마스터 브랜치에 반영(Pull)

<img width="1280" alt="40" src="https://user-images.githubusercontent.com/96714275/234863826-028491d5-54e8-40cb-bff3-1a21835245ca.png">  
  
먼저 아래 과정을 거친다.  
① **패치 클릭** : 늘 그렇듯이 Git으로 뭔가 하기 전에는 무조건 패치부터 누르자.    
② **로컬 브랜치 확인** : 우리는 master 브랜치를 건드릴 것이므로 master 브랜치를 선택한다.  
③ **Pull** 클릭 : 준비가 되었으면 Pull을 눌러 코드를 받을 준비를 하자.  

<img width="1280" alt="41" src="https://user-images.githubusercontent.com/96714275/234865257-53926bd5-8ae8-44d7-a024-39b5cfbe1292.png">
  
다시 우리가 할 작업을 생각해보자.  
- 1. hcm1206 원격 브랜치를 master 로컬 브랜치에 Push한다.((원격)hcm1206과 (로컬)master 브랜치 동기화)  
위 내용에 맞게** ①번 부분을 세팅**한다.  
확인해보고 제대로 되었으면 **② Pull 클릭**  
  
<img width="1280" alt="42" src="https://user-images.githubusercontent.com/96714275/234867057-c670c562-d7d8-47f6-94c1-f965811b29a6.png">  
  
주황색 표시한 부분처럼  
- (원격)hcm1206과 (로컬)master 브랜치 동기화  
가 완료되었다.  

### 4-2 (로컬)마스터 브랜치의 내용을 (원격)메인 브랜치에 반영(Pull)
  
<img width="1280" alt="42" src="https://user-images.githubusercontent.com/96714275/234868482-83fbe89b-8032-45f4-85bd-0fbb4f1970cc.png">  
  
왼쪽 위의 **Push 클릭**  
  
<img width="1280" alt="43" src="https://user-images.githubusercontent.com/96714275/234870056-b7507143-2547-4058-b7df-e0de50ef7873.png">
  
이번에 우리가 할 작업은 아래와 같다.  
- 2. master 로컬 브랜치를 main 원격 브랜치에 Push한다.((로컬)master와 (원격)master 브랜치 동기화)  
마찬가지로 이에 맞게 ** ①번 부분을 세팅**한다.  
확인해보고 제대로 되었으면 **② Pull 클릭**  
  
<img width="1280" alt="44" src="https://user-images.githubusercontent.com/96714275/234872419-55c139ff-c716-4551-b982-327027d3512f.png">
  
오 뷰티풀!  
로컬 master 브랜치와 원격 main 브랜치가 연동되었다.  

# 결론
처음에 하면 겁나게 복잡하다.  
모르겠으면 언제든지 물어보고   
정 애매하면 작업 내용을 그냥 저장만 해놓고 나중에 Git을 쓰고자할 때 본인을 호출하면 된다.  

브랜치 왔다갔다 하며 Pull도 해보고 Push도 해보면 감이 올 것이다.  
다만 님은 master, origin/main을 건들지 말고 님이 만든 로컬 브랜치와 원격 브랜치만 건들면 될 것이다.