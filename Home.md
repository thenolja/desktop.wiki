<br/>

![unknown](https://user-images.githubusercontent.com/47975991/157647014-db71a751-418f-4c32-bfa2-d9a3943db45d.png)

기존에 모바일 화면만 제공하는 야놀자 서비스를 데스크탑 화면으로 재구성한 서비스

## 시작하게 된 계기
- 기존에 모바일 환경만 제공하여 데스크탑 사용자로서 불편함을 느낌
- lighthouse 검사 결과 성능, 접근성 부분에서 낮은 수치로 검사돼 이것을 개선
  - 성능 : 사용되지 않는 js 코드 로드 
  - 접근성 : 이미지 alt 어트리뷰트 부재, 포커스된 요소 시각적 확인 불가, 버튼에 식별 가능한 이름 부재
   
![20220310_190638](https://user-images.githubusercontent.com/47975991/157641514-edb01567-8703-4e37-8330-5144e4851043.png)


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


## 프로젝트 목표

- 타입스크립트를 통한 선언된 타입 환경에서의 안정적인 개발
- 기존 서비스에서 아쉬운 사항을 개선하며 사용성 향상
- 스프린트 단위의 목표 수립 및 프로젝트 진행
- React를 통한 CDD 방식의 개발론 적용 

## Usecase 
![Untitled_Diagram drawio](https://user-images.githubusercontent.com/47975991/157647713-bb9d6f98-d62c-482c-8fdf-37efa8c68335.png)


## UI 설계
https://www.miricanvas.com/workspace/design
메인 화면 <br/>
<img src="https://user-images.githubusercontent.com/47975991/157648600-be074d7a-52c7-44f4-b296-e62ac94dd1c6.png" width="40%" height="40%">

검색 화면 <br/>
<img src="https://user-images.githubusercontent.com/47975991/157648940-d39c9239-01a7-4aef-a015-f4f4fef527fe.png" width="40%" height="40%">

상세 페이지 (객실) <br/>
<img src="https://user-images.githubusercontent.com/47975991/157649025-5269fdb1-0307-4a0b-b25d-cfdcf25d2393.png" width="40%" height="40%">

상세 페이지 (편의시설) <br/>
<img src="https://user-images.githubusercontent.com/47975991/157649139-ad6a9129-dddb-44ed-83d8-6e91f96acb03.png" width="40%" height="40%">

상세 페이지 (후기) <br/>
<img src="https://user-images.githubusercontent.com/47975991/157649172-99bfeeeb-8bf3-4f49-9b57-18ff67926ef8.png" width="40%" height="40%">

예약 페이지 <br/>
<img src="https://user-images.githubusercontent.com/47975991/157649288-6e23e2d8-1543-4aa0-9dde-3404fdc49c5a.png" width="40%" height="40%">

마이 페이지 <br/>
<img src="https://user-images.githubusercontent.com/47975991/157649733-2fd129c6-28c3-40ff-a61d-559fe14c2d84.png" width="40%" height="40%">

후기 남기기<br/>
<img src="https://user-images.githubusercontent.com/47975991/157649287-cdd1f679-50bc-4fff-b9db-644d1dca3681.png" width="40%" height="40%">

## API
https://www.miricanvas.com/v/1xjyyg
