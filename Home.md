<br/>

![unknown](https://user-images.githubusercontent.com/47975991/157647014-db71a751-418f-4c32-bfa2-d9a3943db45d.png)

대표적인 국내 숙소 예약 서비스인 **야놀자**를 데스크탑 화면으로 재구성한 서비스
<br/>
Hotels API를 이용하여 다음 기능을 제공한다. 

* 원하는 키워드로 숙소 검색 
* 최근  숙소를 바탕으로 한 숙소 추천
* 지역별 숙소 추천
* 상세 정보 및 리뷰 조회/등록 
* 숙소 예약

<br/>
<br/>

## 시작하게 된 계기   


### 야놀자를 데스크탑 환경에서 이용할 수 없을까? 🤔


<br/>

<img src="https://user-images.githubusercontent.com/48747805/157668111-58ae1795-2bb5-46b9-94f1-71699dc456ec.png" width="80%" height="80%">

> 모바일 화면만을 제공하고 있는 야놀자 


<br/>



### 야놀자의 Lighthouse 결과는? 🙄

![20220310_190638](https://user-images.githubusercontent.com/47975991/157641514-edb01567-8703-4e37-8330-5144e4851043.png)
  

### 문제는, ###
  - 성능 : 사용되지 않는 js 코드 로드 
  - 접근성 : 이미지 alt 어트리뷰트 부재, 포커스된 요소 시각적 확인 불가, 버튼에 식별 가능한 이름 부재
   


<br/>
<br/>


## 사용 기술
   ![20220310_190638](https://img.shields.io/badge/html-E34F26?style=for-the-badge&logo=html5&logoColor=white)
   ![20220310_190638](https://img.shields.io/badge/css-1572B6?style=for-the-badge&logo=css3&logoColor=white)
   ![20220310_190638](https://img.shields.io/badge/javascript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
   ![20220310_190638](https://img.shields.io/badge/webpack-8DD6F9?style=for-the-badge&logo=webpack&logoColor=black)
   ![20220310_190638](https://img.shields.io/badge/babel-F9DC3E?style=for-the-badge&logo=babel&logoColor=black)
   ![20220310_190638](https://img.shields.io/badge/typescript-informational?style=for-the-badge&logo=typescript&logoColor=black)
   ![20220310_190638](https://img.shields.io/badge/react-black?style=for-the-badge&logo=react&logoColor=9cg)
   ![20220310_190638](https://img.shields.io/badge/redux-white?style=for-the-badge&logo=redux&logoColor=blueviolet)
   ![20220310_190638](https://img.shields.io/badge/node.js-green?style=for-the-badge&logo=node.js&logoColor=black)
   ![20220310_190638](https://img.shields.io/badge/netlify-7fffd4?style=for-the-badge&logo=netlify&logoColor=black)

<br/>

## 프로젝트 목표

- 타입스크립트를 통한 선언된 타입 환경에서의 안정적인 개발
- 기존 서비스에서 아쉬운 사항을 개선하며 사용성 향상
- 스프린트 단위의 목표 수립 및 프로젝트 진행
- React를 통한 CDD 방식의 개발론 적용 

<br/>


## Usecase 
![Untitled_Diagram drawio](https://user-images.githubusercontent.com/47975991/157647713-bb9d6f98-d62c-482c-8fdf-37efa8c68335.png)

<br/>


## UI 설계

<br/>

### 메인 페이지 

<br/> 
<br/>


![main](https://user-images.githubusercontent.com/48747805/157671767-d8e1fc34-86c1-42ab-b6e6-1dd928ba7b66.png)



 <br/>  

### 상세 페이지 

<br/> <br/>


![detail](https://user-images.githubusercontent.com/48747805/157672612-372016da-2998-42f7-8229-ca437f46d1b9.png)


<br/> 

### 예약 페이지 

<br/> 
<br/> 


<img src="https://user-images.githubusercontent.com/48747805/157673391-f4495ba7-1f80-4c1d-b983-8902e5ec84f5.png" width="50%" height="50%">


<br/> 

### 마이 페이지 

<br/> 
<br/>

![mypage](https://user-images.githubusercontent.com/48747805/157673655-b92be386-9140-4412-9a92-eebd96dccef8.png)

<br/>

## API 및 모델 설계 
https://www.miricanvas.com/v/1xjyyg


<br/>

<br/>
