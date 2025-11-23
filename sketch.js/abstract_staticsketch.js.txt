function setup() {
  createCanvas(600, 400);
  background(245); // 밝은 무채색 배경
  noStroke();

  // -----------------------------
  // 배경 도형 (규칙적 패턴, 균형)
  let cols = 6;
  let rows = 4;
  let w = width / cols;
  let h = height / rows;

  let colors = ['#FF0000', '#FF7F00', '#FFFF00', '#00FF00', '#0000FF', '#FF69B4'];

  for (let i = 0; i < cols; i++) {
    for (let j = 0; j < rows; j++) {
      let x = i * w + w / 2;
      let y = j * h + h / 2;
      let sizeFactor = random(0.4, 0.7);
      let choice = (i + j) % 4; // 육각형 제거

      if (choice == 0) {
        fill(random(colors));
        ellipse(x, y, w * sizeFactor, h * sizeFactor);
      } else if (choice == 1) {
        fill(random(colors));
        rect(x - w*sizeFactor/2, y - h*sizeFactor/2, w * sizeFactor, h * sizeFactor);

        // 사각형 안 작은 사각형 하나만
        fill(random(colors));
        let smallSize = w * 0.3;
        rect(x - smallSize/2, y - smallSize/2, smallSize, smallSize);

      } else if (choice == 2) {
        fill(random(colors));
        triangle(x - w*sizeFactor/2, y + h*sizeFactor/2, x, y - h*sizeFactor/2, x + w*sizeFactor/2, y + h*sizeFactor/2);
      } else if (choice == 3) {
        // 세모 두 개 겹쳐 별
        let s = w * 0.35;
        fill(random(colors));
        triangle(x, y - s, x - s*0.866, y + s/2, x + s*0.866, y + s/2);
        fill(random(colors));
        triangle(x, y + s, x - s*0.866, y - s/2, x + s*0.866, y - s/2);
      }
    }
  }

  // -----------------------------
  // 얼굴 요소 (둥둥 떠 있는 느낌)
  let faces = [
    {x: 120, y: 120},
    {x: 300, y: 80},
    {x: 480, y: 200},
    {x: 220, y: 300},
    {x: 400, y: 320}
  ];

  for (let i = 0; i < faces.length; i++) {
    let f = faces[i];
    fill('#FFDD99');
    ellipse(f.x, f.y, 100, 100); // 얼굴

    // 눈
    fill('#ffffff');
    ellipse(f.x - 20, f.y - 10, 25, 25);
    ellipse(f.x + 20, f.y - 10, 25, 25);
    fill('#000000');
    ellipse(f.x - 20, f.y - 10, 12, 12);
    ellipse(f.x + 20, f.y - 10, 12, 12);

    // 입 (단순 삼각형)
    fill('#cc0000');
    triangle(f.x - 12, f.y + 25, f.x + 12, f.y + 25, f.x, f.y + 32);
  }

  // -----------------------------
  // 규칙적 리듬선 (연하게)
  stroke(100, 100, 100, 80);
  strokeWeight(1.5);
  for (let i = 1; i < cols; i++) {
    line(i * w, 0, i * w, height);
  }
  for (let j = 1; j < rows; j++) {
    line(0, j * h, width, j * h);
  }
  noStroke();

  // -----------------------------
  // PNG 저장
  saveCanvas('abstract_art_final', 'png');
}
