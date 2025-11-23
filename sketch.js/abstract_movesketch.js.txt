let cols = 6;
let rows = 4;
let colors = [];
let faces = [];

function setup() {
  createCanvas(600, 400);
  frameRate(16);
  colorMode(HSB, 360, 100, 100);
  noStroke();
  for (let i = 0; i < 6; i++) {
    colors.push(color(random(360), 80, 100));
  }
  faces = [
    {x: 120, y: 120},
    {x: 300, y: 80},
    {x: 480, y: 200},
    {x: 220, y: 300},
    {x: 400, y: 320}
  ];
}

function draw() {
  background(0, 0, 95);
  let w = width / cols;
  let h = height / rows;

  for (let i = 0; i < cols; i++) {
    for (let j = 0; j < rows; j++) {
      let x = i * w + w / 2;
      let y = j * h + h / 2;
      let sizeFactor = 0.6 + 0.1 * sin(frameCount * 0.04 + i + j);
      let baseHue = (frameCount + i * 40 + j * 20) % 360;
      let c1 = color(baseHue, 80, 100);
      let c2 = color((baseHue + 100) % 360, 80, 100);
      let amt = (sin(frameCount * 0.02 + i + j) + 1) / 2 * 0.4 + 0.3;
      let c = lerpColor(c1, c2, amt);
      fill(c);
      let shapeType = (i + j) % 4;
      if (shapeType == 0) ellipse(x, y, w * sizeFactor, h * sizeFactor);
      else if (shapeType == 1) { rectMode(CENTER); rect(x, y, w * sizeFactor, h * sizeFactor); }
      else if (shapeType == 2) triangle(
        x - w * sizeFactor / 2, y + h * sizeFactor / 2,
        x, y - h * sizeFactor / 2,
        x + w * sizeFactor / 2, y + h * sizeFactor / 2
      );
      else {
        let s = w * 0.35 * sizeFactor;
        triangle(x, y - s, x - s * 0.866, y + s / 2, x + s * 0.866, y + s / 2);
        triangle(x, y + s, x - s * 0.866, y - s / 2, x + s * 0.866, y - s / 2);
      }
    }
  }

  for (let i = 0; i < faces.length; i++) {
    let f = faces[i];
    let yOffset = sin(frameCount * 0.04 + i) * 6;
    fill(45, 40, 100);
    ellipse(f.x, f.y + yOffset, 95, 95);
    let eyeSize = 22 + sin(frameCount * 0.08 + i) * 2;
    fill(0, 0, 100);
    ellipse(f.x - 18, f.y - 9 + yOffset, eyeSize, eyeSize);
    ellipse(f.x + 18, f.y - 9 + yOffset, eyeSize, eyeSize);
    fill(0);
    ellipse(f.x - 18, f.y - 9 + yOffset, eyeSize / 2, eyeSize / 2);
    ellipse(f.x + 18, f.y - 9 + yOffset, eyeSize / 2, eyeSize / 2);
    fill(0, 80, 80);
    let mouthY = f.y + 23 + sin(frameCount * 0.04 + i) * 1.5 + yOffset;
    triangle(f.x - 10, mouthY, f.x + 10, mouthY, f.x, mouthY + 7);
  }

  stroke(0, 0, 30, 50);
  strokeWeight(1);
  for (let i = 1; i < cols; i++) line(i * w, 0, i * w, height);
  for (let j = 1; j < rows; j++) line(0, j * h, width, j * h);
  noStroke();
}

function keyPressed() {
  if (key === 'f' || key === 'F') saveFrame("frame-####.png");
  if (key === 'g' || key === 'G') saveGif('abstract_animation', 6);
}