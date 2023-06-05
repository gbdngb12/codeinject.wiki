# codeinject
peinject와 elfinject로 구성되어있습니다.

## peinject 원리
### **전체 과정**
<img src="https://github.com/gbdngb12/codeinject/assets/104804087/63cbe89d-6a34-4a3f-8845-748cf5259b06">

### **1. 코드를 파일끝에 삽입한다.**


<img src="https://github.com/gbdngb12/codeinject/assets/104804087/997caf67-6bdc-48dc-8021-de7bb95fcd0d" height="50%" width="50%">

### **2. Section Header를 추가한다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/5e6b9f35-58fb-443a-aede-f8c441c9818a" height="50%" width="50%">

### 3. PE Header정보를 수정한다.

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/a0c59c2d-badb-4967-b23b-926d1a224e3e" height="50%" width="50%">

### **4. Section의 수를 수정한다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/df9b1321-c26b-412c-9a10-256306b4514c" height="50%" width="50%">


##  elfinject 원리
**전체 과정**

![image](https://github.com/gbdngb12/codeinject/assets/104804087/9d0df193-742a-4487-968c-2036b1574e6b)

**1. 코드를 파일끝에 삽입한다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/ec37d11a-3322-46e5-a7e4-b3808013da52" height="50%" width="50%">

**2. Section Header를 덮어쓴다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/a9835585-a9b2-49b7-874f-e374766ea402" height="50%" width="50%">

또한, 중요한 과정으로 **모든 실행 가능한 섹션의 가상 메모리 주소를 확인**하며 덮어쓴 섹션을 **정렬**하고 이름도 같이 수정한다.


**3. Program Header의 정보를 추가한다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/d269f94c-7b67-4b8e-a923-2458197be370" height="50%" width="50%">

**4. EntryPoint를 수정한다.**

<img src="https://github.com/gbdngb12/codeinject/assets/104804087/aa2d92bc-1925-4ccc-95f5-8bca6170eb12" height="50%" width="50%">


### 하위 섹션

하위 섹션의 본문 내용을 여기에 작성합니다.

## 섹션 3

본문 내용을 여기에 작성합니다.
