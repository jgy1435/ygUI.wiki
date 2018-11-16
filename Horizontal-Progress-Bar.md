# Horizontal Progress Bar
 
### Constructor 
#### ProgressBar(options)
  > ProgressBar 객체를 생성한다. (정해지지 않은 값은 default 값으로 처리)
  > ```javascript 
  > var options = {
  >  width: 200,
  >  height: 30,
  >  progressColor: "#84cd99",
  >  backgroundColor: "#e5e5e5"
  > }
  > var progressBar = new ProgressBar(options);
  > ```
  > method chaining으로 객체 생성하기
  > ```javascript
  > var target = document.getElementById('Div ID');
  > var progressBar = new ProgressBar(options)
  >                     .create(target)
  >                     .val(30)
  >                     .heigth(20)
  >                     .width(200)
  >                     .progressColor("#84cd99");
  > ```
  >  ###### Parameters  
  > * `options` <sub><sup>Object</sub></sup> 
  >   * `width` <sub><sup>Number</sub></sup> <sub>: 전체 바의 크기</sub>  
  >   * `height` <sub><sup>Number</sub></sup> <sub>: 전체 바의 높이</sub>
  >   * `barRadius` <sub><sup>Number</sub></sup> <sub>: progress 바의 모서리 radius </sub>
  >   * `progressColor` <sub><sup>Number</sub></sup> <sub>: progress 바의 색깔 (hex코드) </sub>
  >   * `backgroundColor` <sub><sup>Number</sub></sup> <sub>: 배경 색깔</sub>
  >   * `text` <sub><sup>String</sub></sup> <sub>: 내부 텍스트 값 </sub> 
  >   * `textColor` <sub><sup>String</sub></sup> <sub>: 내부 텍스트 색깔 </sub> 
  >   * `textSize` <sub><sup>Number</sub></sup> <sub>: 내부 텍스트 크기 </sub> 
  >   * `value` <sub><sup>Number</sub></sup> <sub>: 퍼센티지 값 </sub> 
  >  ###### Returns  
  > * `ProgressBar` <sub><sup>Object</sub></sup> 
***  
### Methods 

#### create(target)