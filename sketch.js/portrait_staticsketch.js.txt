function setup() {
  createCanvas(720, 480);
  noLoop();
}

function draw() {
  background(255, 247, 150);

  push();
  translate(width / 2, height / 2 + 20);

  drawHair();     
  drawFace();     
  drawEars();     
  drawEyes();     
  drawEyelashes();
  drawEyebrows();
  drawWinterHat(); // 겨울 모자 + 앞머리
  drawSnowflakes(); // 눈꽃
  drawNose();     
  drawMouth();    
  drawBlush();    
  drawEarrings(); 

  pop();

  // 실행하자마자 PNG로 저장
  saveCanvas('my_portrait', 'png');
  noLoop();
}

// 얼굴
function drawFace() {
  stroke(40, 30);
  strokeWeight(1.4);
  fill(255, 224, 189);
  ellipse(0, 0, 264, 325);
}

// 귀
function drawEars() {
  noStroke();
  fill(255, 224, 189);
  ellipse(-130, 12, 36, 52);
  ellipse(130, 12, 36, 52);
}

// 머리 (뒤쪽 단발)
function drawHair() {
  noStroke();
  fill(20, 20, 20);

  // 단발 윤곽
  beginShape();
  vertex(-140, -120); 
  bezierVertex(-160, -60, -150, 40, -120, 150); 
  bezierVertex(-70, 180, -30, 180, 0, 160); 
  bezierVertex(30, 180, 70, 180, 120, 150); 
  bezierVertex(150, 40, 160, -60, 140, -120); 
  endShape(CLOSE);

  // 옆머리 흐름
  stroke(40, 40, 40);
  strokeWeight(2);
  arc(-70, -40, 50, 100, PI + 0.5, TWO_PI - 0.2);
  arc(70, -40, 50, 100, PI + 0.2, TWO_PI - 0.5);
  noStroke();
}

// 겨울 모자 + 앞머리
function drawWinterHat() {
  noStroke();
  
  // 모자 색상
  fill(255, 100, 180); // 핑크

  // 모자 기본
  beginShape();
  vertex(-140, -165);
  bezierVertex(-130, -250, 130, -250, 140, -165);
  vertex(140, -120);
  vertex(-140, -120);
  endShape(CLOSE);

  // 일자 앞머리
  fill(20, 20, 20);
  beginShape();
  vertex(-132, -120);
  vertex(132, -120);
  vertex(132, -90);
  vertex(-132, -90);
  endShape(CLOSE);
}

// 눈
function drawEyes() {
  stroke(40);
  strokeWeight(1.4);
  fill(255);
  ellipse(-54, -18, 62, 43);
  ellipse(54, -18, 62, 43);

  noStroke();
  fill(0);
  ellipse(-54, -18, 31, 31);
  ellipse(54, -18, 31, 31);

  fill(0);
  ellipse(-54, -18, 14, 14);
  ellipse(54, -18, 14, 14);

  fill(255);
  ellipse(-58, -24, 7, 7);
  ellipse(-50, -12, 5, 5);
  ellipse(-54, -18, 3, 3);
  ellipse(50, -24, 7, 7);
  ellipse(58, -12, 5, 5);
  ellipse(54, -18, 3, 3);
}

// 속눈썹
function drawEyelashes(){
  stroke(30);
  strokeWeight(2);
  line(-82, -35, -92, -42);
  line(-68, -38, -75, -45);
  line(-56, -40, -60, -46);
  line(82, -35, 92, -42);
  line(68, -38, 75, -45);
  line(56, -40, 60, -46);
  noStroke();
}

// 눈썹
function drawEyebrows(){
  noFill();
  stroke(30);
  strokeWeight(4);
  arc(-54, -58, 60, 26, PI + 0.8, TWO_PI - 0.8);
  arc(54, -58, 60, 26, PI + 0.8, TWO_PI - 0.8);
  noStroke();
}

// 코
function drawNose(){
  stroke(80, 60);
  strokeWeight(1.6);
  noFill();
  line(0, -2, 0, 22);
  arc(0, 28, 24, 16, 180, 360);
  noStroke();
}

// 입
function drawMouth(){
  noStroke();
  fill(200, 60, 90);
  arc(0, 68, 138, 65, 0, PI, CHORD);

  fill(255, 200, 210, 120);
  rectMode(CENTER);
  rect(0, 64, 70, 6, 4);
}

// 볼터치
function drawBlush(){
  noStroke();
  fill(255, 140, 150, 160);
  ellipse(-84, 34, 50, 32);
  ellipse(84, 34, 50, 32);
}

// 귀걸이
function drawEarrings(){
  noStroke();
  fill(230, 180, 60);
  ellipse(-130, 58, 12, 20);
  ellipse(130, 58, 12, 20);
}

// 눈꽃 (모자 안 랜덤 배치)
function drawSnowflakes(){
  fill(255);
  stroke(255);
  strokeWeight(2);

  let snowflakeCount = 3;
  for(let i = 0; i < snowflakeCount; i++){
    let x = random(-120, 120); // 모자 너비 내
    let y = random(-240, -165); // 모자 높이 내
    drawSnowflake(x, y, 20);
  }
}

// 눈꽃 가닥 10개
function drawSnowflake(x, y, s){
  push();
  translate(x, y);
  for(let i=0; i<10; i++){
    line(0,0,0,s);
    rotate(TWO_PI/10);
  }
  pop();
}
