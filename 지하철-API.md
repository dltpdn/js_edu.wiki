## 지하철 도착시간 검색 웹앱 개발을 위한 자료
### 노선별 지하철역명 검색
* 안내 페이지 : http://data.seoul.go.kr/openinf/openapiview.jsp?infId=OA-119
* API 호출 : http://openapi.seoul.go.kr:8088/sample/xml/SearchSTNBySubwayLineService/1/5/1
### 열차 도착 정보 검색
* 안내 페이지 : http://data.seoul.go.kr/openinf/openapiview.jsp?infId=OA-103&tMenu=11
* API 호출 : http://openapi.seoul.go.kr:8088/sample/xml/SearchArrivalInfoByIDService/1/5/1004/1/3/
* 결과 화면

![](https://sites.google.com/site/html5edu/home/jihacheolapi/subway.png?attredirects=0)

### 개발에 필요한 마크업
``` html
<div>
<select id="lineNumber" >
<option value="0">노선을 선택하세요.</option>
<option value="1">1호선</option>
<option value="2">2호선</option>
      <option value="3">3호선</option>
      <option value="4">4호선</option>
      <option value="5">5호선</option>
      <option value="6">6호선</option>
      <option value="7">7호선</option>
      <option value="8">8호선</option>
      <option value="9">9호선</option>
      <option value="I">인천1호선</option>
      <option value="K">경의중앙선</option>
      <option value="B">분당선</option>
      <option value="A">공항철도</option>
      <option value="G">경춘선</option>
<option value="SU">수인선</option>
</select>
    <input type="radio" name="direction" value="1" checked="checked" /><label>상행</label>
    <input type="radio" name="direction" value="2" /><label>하행</label>
</div>
  <div class="box list">
    <ul id="line">
    <li>지하철 노선을 선택하세요.</li>
    </ul>
  </div>
  <div class="box">
    <div class="row head">
      <div>도착시간</div>
      <div>출발시간</div>
      <div>종착역</div>
    </div>
    <div id="train">
    
      <span>지하철역을 선택하세요.</span>
    
  </div>
</div>
```

### 개발에 필요한 스타일 시트
``` css
.box{
  border: 1px solid #000;
  min-height : 300px;
  width : 300px; 
}
.list ul{
  padding:0;
  margin : 0px;
}
.list li{
  border : 1px solid #eee;
  height : 20px;
  list-style : none;
  padding : 3px 5px;
  cursor:pointer;
}
.list li:hover{
  background-color:#ddd;
}
.list li.selected{
  background-color:#d3d;
  color : #eee;
}
.head{ 
  background-color:#555; color:#eee}
.row div{
  width:33.3%;
  float:left;
  text-align:center;
}
.row:after{
  content : '';
  clear:both;
  display:block;
}
```
### 완성된 최종 결과
* http://jsfiddle.net/24mevkps/5/