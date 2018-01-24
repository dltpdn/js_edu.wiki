## Progress Bar UI Component 작성
### 작성을 위한 기본 Markup
``` html
<div>
<button id="create">create</button>
<input type="number" id="percent"/>
<button id="apply">apply</button>
</div>
<div id="placeHolder">
  <div id="progress">
     <span>50%</span>
     <div>
        <span>50%</span>
     </div>
  </div>
</div>
```

### 작성을 위한 기본 Style
``` css
.progress {
	height: 20px;
	width: 300px;
	border: 1px solid #000;
	position: relative;
	background: #f00 linear-gradient(top, #f1f1f1, #cdcdcd);
	background: #f00 -moz-linear-gradient(top, #f1f1f1, #cdcdcd);
	background: #f00 -webkit-linear-gradient(top, #f1f1f1, #cdcdcd);
	font: 12px gulim;
}

.progress > div {
	width: 50%;
	transition : width 1s;
	height: 100%;
	background: #0f0 linear-gradient(top, #2864A1, #72A4C3);
	background: #0f0 -moz-linear-gradient(top, #2864A1, #72A4C3);
	background: #0f0 -webkit-linear-gradient(top, #2864A1, #72A4C3);
	position: absolute;
	left: 0px;
	top: 0px;
	overflow: hidden;
}

.progress span {
	display: inline-block;
	text-align: center;
	virtical-align: middle;
	line-height: 20px;
	width: 100%;
}

.progress > div > span {
	width: 300px;
	color: #fff;
	width: 300px;
}
```

### 작성 예시
(https://jsfiddle.net/dltpdn/yq1not8s/)