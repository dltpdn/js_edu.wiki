# Snake Game 만들기 초안 

``` html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Snake Game</title>
<style type="text/css">
canvas{ border:1px solid #000; background:#ccc;}
.control{
max-width : 30%;
}
.control { float:left;}
.control > button{
    position: relative;
    display:block;
}
#btnUp{ left : 50px;}
#btnLeft{ left: 20px;}
#btnRight{ top : -20px; left:80px; }
#btnDown{left:50px; top:-20px;}
.status{float:right; background:#eee; max-width:70%; width:70%;height:100%;
border: 1px solid #888;
font: 11px serif;}
</style>
<script type="text/javascript">
var snakeXa=[3,3,3];//뱀시작좌표
var snakeYa=[5,4,3];//뱀시작좌표
var direction='d';// 방향 u,d,l,r
var nextDirection='d';//다음방향 u,d,l,r
var score=0;//획득점수
var bodyIncreaseCount=0;//먹이 먹은 후 몸통 늘어날 횟수
var foodx=10;//먹이 좌표
var foody=10;//먹이 좌표
var xwidth=10;//뱀한칸 길이
var yheight=10;//뱀한칸 길이
var sleepInterval = 500;//움직이는 시간 간격
var alive=true;//게임 가능여부. 몸통이나 벽이 부딛히면 false.

window.onload = function(){
    var canvas = document.getElementById('canvas');
    context = canvas.getContext('2d');
    //document.addEventListener("deviceready", deviceready, true);

    init();
}
function init(){
    alive = true;
    foodx=10;
    foody=10;
    snakeXa=[3,3,3];//뱀시작좌표
    snakeYa=[5,4,3];//뱀시작좌표
    score=0;//획득점수
    bodyIncreaseCount=0;//먹이 먹은 후 몸통 늘어날 횟수
    direction=nextDirection='d';
    animate();
}
function animate() {
    move();//뱀좌표이동
    checkFood();//먹이 먹었으면 먹이 새좌표제공
    checkCollision();//몸통, 벽과 충돌검사
    draw();//현 상황 그리기
    if( alive ){ //충돌안했으면 간격주고 다시 동작
        timer=setTimeout(animate, sleepInterval);
    }else{
        if(confirm("Try Again?"))  init();
    }
}

function move(){
    direction=nextDirection;
    //debug("방향: "+direction);
    
    if(bodyIncreaseCount>0){
        bodyIncreaseCount--;
    }else{
        snakeXa.pop();//꼬리x좌표삭제
        snakeYa.pop();//꼬리y좌표삭제
    }
    var lx = snakeXa[0];
    var ly = snakeYa[0];

    switch(direction){
    case 'd': ly=snakeYa[0]+1;//아래쪽
        break;
    case 'u': ly=snakeYa[0]-1;//윗쪽
        break;
    case 'l': lx=snakeXa[0]-1;//왼쪽
        break;
    case 'r': lx=snakeXa[0]+1;//오른쪽
        break;
    }
    snakeXa.unshift(lx);//머리x좌표추가
    snakeYa.unshift(ly);//머리y좌표추가
    debug('dir:'+ direction +", x:"+lx +", y:" +ly);
}

function checkFood() {
    if(snakeXa[0]==foodx&&snakeYa[0]==foody){
        debug('status',"먹이 먹음~");
        score+=10;//점수올림.
        debug('score',score);
        bodyIncreaseCount+=5;//몸통 늘어날 횟수
        if(sleepInterval>100)
            sleepInterval-=25;//움직이는 속도 높이기
        debug("sleepInterval= "+sleepInterval)
        newFood();
    }
}

function checkCollision() {
    //머리좌표추출
    var x0=snakeXa[0];
    var y0=snakeYa[0];
    for ( var i = 1; i < snakeXa.length; i++) {
        //머리와 몸통이 겹쳐지나?
        if(x0==snakeXa[i] && y0==snakeYa[i] ){
            alive=false;
            debug('status', "몸과 충돌~");
            return;
        }
    }
    //벽과 충돌했나?
    if(x0<0 || x0*xwidth>=400 || y0<0 || y0*yheight>=400){
        debug('status',"벽과 충돌~");
        alive=false;
        clearTimeout(timer);
    }
}

function newFood() {
    var mycollision=false;//겹치는지 여부
    while( true ){
        foodx=Math.floor(Math.random()*1000%20);
        foody=Math.floor(Math.random()*1000%20);
        console.log("==========================================");
        console.log("먹이좌표~ FOODX="+foodx+",FOODY="+foody);
        console.log("snakeXa 길이 = "+snakeXa.length);
        var snakeLength=snakeXa.length;
        console.log("********** 몸 충돌 검사전 mycollision = "+mycollision);
        if( mycollision )
            return;
        for ( var i = 0; i < snakeLength; i++) {
            //새로운 먹이과 뱀영역이 겹쳐지나?
            if(foodx==snakeXa[i] && foody==snakeYa[i] ){
                mycollision=true; 
                console.log("몸과 충돌 발견: index="+i);
                break;
            }
        }//end for
        console.log("********** 몸 충돌 검사후 mycollision = "+mycollision);
        console.log(mycollision?'### 새로운 먹이 죄표 몸과 충돌 했음':'');
        if( !mycollision ){
            return;//새로운 먹이 죄표와 뱀영역이 겹치지 않으면 탈출.
        }
        console.log("snakeXa = "+snakeXa)
        console.log("snakeYa = "+snakeYa)
        console.log("==========================================");
    }//end while
}

function draw() {
    context.clearRect(0, 0, 400, 400);
    //debug('-----------------');
    //내부스타일
    if(alive)
        context.fillStyle = "cyan";
    else
        context.fillStyle = "gray";
    //테두리스타일
    context.strokeStyle = "black";
    for ( var i = 0; i < snakeXa.length; i++) {
        var sx=snakeXa[i];
        var sy=snakeYa[i];
        var dx=sx*xwidth;
        var dy=sy*yheight;
        //debug(dx+','+dy);
        //내부채우기
        context.fillRect(dx,dy , xwidth, yheight);
        //외곽테두리그리기
        context.strokeRect(dx,dy , xwidth, yheight);
    }
     //draw FOOD
    context.fillStyle = "blue";
    context.fillRect(foodx*xwidth,foody*yheight , xwidth, yheight);
}


function moveLeft(){
    if(direction!='r')//반대방향일경우 무시
        nextDirection='l';
    debug('direction',direction);
}
function moveRight(){
    if(direction!='l')//반대방향일경우 무시
        nextDirection='r';
    debug('direction',direction);
}
function moveUp(){
    if(direction!='d')//반대방향일경우 무시
        nextDirection='u';
    debug('direction',direction);
}
function moveDown(){
    if(direction!='u')//반대방향일경우 무시
        nextDirection='d';
    debug('direction',direction);
}

function debug(did,message){
    var log = null;
    if(arguments.length == 2){
        log = document.getElementById(did);
        log.innerHTML=message;
    }else{
        log = document.getElementById('log');
        log.innerHTML = did;
    }
}



</script>
</head>
<body>
<canvas id="canvas" width="400" height="400"></canvas>
<div>
<div class="control">
<button id="btnUp" onclick="moveUp()" >Up</button>
<button id="btnLeft" onclick="moveLeft()">Left</button>
<button id="btnRight" onclick="moveRight()">Right</button>
<button id="btnDown" onclick="moveDown()">Down</button>
</div>
<div class="status">
    <div id='log'></div>
    <div>점수 = <span id="score">0</span></div>
    <div>
    현재방향: <span id="direction"></span>
    </div>
    <div>
    Message: <span id="status"></span>
    </div>

</div>
</div>
</body>
</html>
```