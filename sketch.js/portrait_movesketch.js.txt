let blink = false;
let bgColor;
let hatColor;
let blinkTimer = 0;

function setup() {
  createCanvas(720, 480);
  frameRate(30);
  bgColor = color(255, 247, 150);
  hatColor = color(255, 100, 180);
}

function draw() {
  background(bgColor);
  push();
  translate(width / 2, height / 2 + 20);

  drawHair();
  drawFace();
  drawEars();

  // 눈 깜빡임
  if (frameCount - blinkTimer < 3 && blink) {
    drawBlinkingEyes();
  } else {
    drawEyes();
    drawEyelashes();
  }

  drawEyebrows();
  drawWinterHat();
  drawNose();
  drawMouth();
  drawBlush();
  drawEarrings();
  pop();

  // 일정 주기로 깜빡이기
  if (frameCount % 60 === 0) {
    blink = true;
    blinkTimer = frameCount;
  }
  if (frameCount - blinkTimer > 3) blink = false;
}

function mousePressed() {
  // 배경색, 모자색 랜덤 변경
  bgColor = color(random(180, 255), random(180, 255), random(180, 255));
  hatColor = color(random(255), random(180), random(200));
}

function keyPressed() {
  // PNG 이미지 저장
  if (key === 'f' || key === 'F') {
    saveFrame("frame-####.png");
  }
  // GIF 저장 (10초짜리)
  if (key === 'g' || key === 'G') {
    saveGif('myAnimation', 10);
  }
}

// ===== 얼굴 요소 그리기 함수들 =====

function drawFace() {
  stroke(40, 30);
  strokeWeight(1.4);
  fill(255, 224, 189);
  ellipse(0, 0, 264, 325);
}

function drawEars() {
  noStroke();
  fill(255, 224, 189);
  ellipse(-130, 12, 36, 52);
  ellipse(130, 12, 36, 52);
}

function drawHair() {
  noStroke();
  fill(20, 20, 20);
  beginShape();
  vertex(-140, -120);
  bezierVertex(-160, -60, -150, 40, -120, 150);
  bezierVertex(-70, 180, -30, 180, 0, 160);
  bezierVertex(30, 180, 70, 180, 120, 150);
  bezierVertex(150, 40, 160, -60, 140, -120);
  endShape(CLOSE);

  stroke(40, 40, 40);
  strokeWeight(2);
  arc(-70, -40, 50, 100, PI + 0.5, TWO_PI - 0.2);
  arc(70, -40, 50, 100, PI + 0.2, TWO_PI - 0.5);
  noStroke();
}

function drawWinterHat() {
  noStroke();
  fill(hatColor);
  beginShape();
  vertex(-140, -165);
  bezierVertex(-130, -250, 130, -250, 140, -165);
  vertex(140, -120);
  vertex(-140, -120);
  endShape(CLOSE);

  fill(255, 255, 255);
  ellipse(0, -250, 30, 30);

  fill(20, 20, 20);
  beginShape();
  vertex(-132, -120);
  vertex(132, -120);
  vertex(132, -90);
  vertex(-132, -90);
  endShape(CLOSE);
}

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
  fill(255);
  ellipse(-58, -24, 7, 7);
  ellipse(50, -24, 7, 7);
}

function drawBlinkingEyes() {
  noStroke();
  fill(0);
  rect(-54 - 31, -18 - 2.5, 62, 5, 5);
  rect(54 - 31, -18 - 2.5, 62, 5, 5);
}

function drawEyelashes() {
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

function drawEyebrows() {
  noFill();
  stroke(30);
  strokeWeight(4);
  arc(-54, -58, 60, 26, PI + 0.8, TWO_PI - 0.8);
  arc(54, -58, 60, 26, PI + 0.8, TWO_PI - 0.8);
  noStroke();
}

function drawNose() {
  stroke(80, 60);
  strokeWeight(1.6);
  noFill();
  line(0, -2, 0, 22);
  arc(0, 28, 24, 16, 180, 360);
  noStroke();
}

function drawMouth() {
  noStroke();
  fill(200, 60, 90);
  arc(0, 68, 138, 65, 0, PI, CHORD);
  fill(255, 200, 210, 120);
  rectMode(CENTER);
  rect(0, 64, 70, 6, 4);
}

function drawBlush() {
  noStroke();
  fill(255, 140, 150, 160);
  ellipse(-84, 34, 50, 32);
  ellipse(84, 34, 50, 32);
}

function drawEarrings() {
  noStroke();
  fill(230, 180, 60);
  ellipse(-130, 58, 12, 20);
  ellipse(130, 58, 12, 20);
}