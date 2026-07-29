# Canvas — шпаргалка

## Настройка
```html
<canvas id="c" width="800" height="600"></canvas>
```
```js
const canvas = document.getElementById('c');
const ctx = canvas.getContext('2d');        // 2D-контекст
// const gl = canvas.getContext('webgl2');  // WebGL-контекст (другой API)

canvas.width = 800;                         // размер холста (сбрасывает содержимое!)
canvas.height = 600;
canvas.style.width = '800px';               // размер на странице (CSS) — может отличаться
```

### Retina / HiDPI
```js
const dpr = window.devicePixelRatio || 1;
canvas.width = 800 * dpr;
canvas.height = 600 * dpr;
canvas.style.width = '800px';
canvas.style.height = '600px';
ctx.scale(dpr, dpr);                        // дальше рисуем в "логических" px
```

## Прямоугольники
```js
ctx.fillRect(x, y, w, h);                   // залитый прямоугольник
ctx.strokeRect(x, y, w, h);                 // обводка
ctx.clearRect(x, y, w, h);                  // очистить область (прозрачно)
ctx.clearRect(0, 0, canvas.width, canvas.height); // очистить весь холст
```

## Стили заливки и обводки
```js
ctx.fillStyle = '#e63946';                  // цвет заливки (CSS-цвет)
ctx.strokeStyle = 'rgba(0,0,0,0.5)';
ctx.lineWidth = 2;
ctx.lineCap = 'round';                      // butt | round | square
ctx.lineJoin = 'round';                     // miter | round | bevel
ctx.setLineDash([5, 3]);                    // пунктир: [штрих, пробел]
ctx.lineDashOffset = 0;
ctx.globalAlpha = 0.8;                      // прозрачность всех последующих операций
```

## Пути (paths)
```js
ctx.beginPath();                            // начать новый путь
ctx.moveTo(x, y);                           // переместить перо (без линии)
ctx.lineTo(x, y);                           // линия до точки
ctx.closePath();                            // замкнуть путь

ctx.fill();                                 // залить текущий путь
ctx.stroke();                               // обвести текущий путь
ctx.clip();                                 // обрезать по текущему пути
```

### Фигуры через пути
```js
// круг
ctx.beginPath();
ctx.arc(cx, cy, r, 0, Math.PI * 2);         // x, y, радиус, начальный угол, конечный угол
ctx.fill();

// дуга/сектор
ctx.arc(cx, cy, r, 0, Math.PI / 2);         // четверть круга (радианы!)
ctx.arc(cx, cy, r, 0, Math.PI, true);       // true = против часовой стрелки

// прямоугольник со скруглёнными углами (Chrome/FF/Safari 16+)
ctx.roundRect(x, y, w, h, 10);

// треугольник
ctx.beginPath();
ctx.moveTo(50, 10);
ctx.lineTo(90, 90);
ctx.lineTo(10, 90);
ctx.closePath();
ctx.fill();

// кривые
ctx.quadraticCurveTo(cpX, cpY, x, y);       // одна контрольная точка
ctx.bezierCurveTo(cp1X, cp1Y, cp2X, cp2Y, x, y); // две контрольные точки
ctx.ellipse(cx, cy, rx, ry, rotation, 0, Math.PI * 2);
```

## Текст
```js
ctx.font = '24px sans-serif';               // как CSS font
ctx.textAlign = 'center';                   // left | right | center | start | end
ctx.textBaseline = 'middle';                // top | middle | alphabetic | bottom
ctx.fillText('Привет', x, y);               // залитый текст
ctx.strokeText('Привет', x, y);             // обводка текста
ctx.fillText('Привет', x, y, maxWidth);     // с ограничением ширины (сжимает)

const metrics = ctx.measureText('Привет');
metrics.width;                              // ширина строки в px
```

## Трансформации
```js
ctx.save();                                 // сохранить текущее состояние (стили + трансформации)
ctx.translate(x, y);                        // сдвинуть систему координат
ctx.rotate(Math.PI / 4);                    // повернуть (радианы, вокруг 0,0)
ctx.scale(sx, sy);                          // масштаб (может быть отрицательным = отражение)
ctx.transform(a, b, c, d, e, f);            // умножить матрицу
ctx.setTransform(1, 0, 0, 1, 0, 0);         // сбросить к единичной матрице
ctx.restore();                              // вернуть сохранённое состояние

// поворот вокруг произвольной точки
ctx.save();
ctx.translate(cx, cy);
ctx.rotate(angle);
ctx.translate(-cx, -cy);
// ... рисуем ...
ctx.restore();
```

## Градиенты и паттерны
```js
// линейный градиент
const grad = ctx.createLinearGradient(x0, y0, x1, y1);
grad.addColorStop(0, '#ff0000');
grad.addColorStop(1, '#0000ff');
ctx.fillStyle = grad;

// радиальный градиент
const rgrad = ctx.createRadialGradient(x0, y0, r0, x1, y1, r1);
rgrad.addColorStop(0, 'white');
rgrad.addColorStop(1, 'black');

// коническая (conic) градиент
const cgrad = ctx.createConicGradient(startAngle, cx, cy);

// паттерн из изображения
const pattern = ctx.createPattern(img, 'repeat'); // repeat | repeat-x | repeat-y | no-repeat
ctx.fillStyle = pattern;
```

## Тени
```js
ctx.shadowColor = 'rgba(0,0,0,0.5)';
ctx.shadowBlur = 10;
ctx.shadowOffsetX = 4;
ctx.shadowOffsetY = 4;
// сбросить, иначе тень будет у всего дальше
ctx.shadowColor = 'transparent';
```

## Изображения
```js
const img = new Image();
img.src = 'photo.png';
img.onload = () => ctx.drawImage(img, x, y);

ctx.drawImage(img, x, y);                             // оригинальный размер
ctx.drawImage(img, x, y, w, h);                        // с масштабированием
ctx.drawImage(img, sx, sy, sw, sh, dx, dy, dw, dh);    // обрезка + масштаб (спрайты)

// из другого canvas / video / bitmap — тоже работает
ctx.drawImage(videoEl, 0, 0, 800, 600);
```

## Работа с пикселями
```js
const imageData = ctx.getImageData(x, y, w, h);  // { data: Uint8ClampedArray, width, height }
const px = imageData.data;                        // [r,g,b,a, r,g,b,a, ...]

for (let i = 0; i < px.length; i += 4) {
  const gray = (px[i] + px[i+1] + px[i+2]) / 3;   // пример: ч/б фильтр
  px[i] = px[i+1] = px[i+2] = gray;
}
ctx.putImageData(imageData, x, y);                // записать обратно

const blank = ctx.createImageData(w, h);          // новое пустое изображение
```

## Композиция (blend modes)
```js
ctx.globalCompositeOperation = 'source-over';     // по умолчанию (рисовать поверх)
// 'destination-over' — под существующим содержимым
// 'source-atop', 'source-in', 'source-out'
// 'multiply', 'screen', 'overlay', 'darken', 'lighten'
// 'xor', 'copy', 'destination-out' (ластик)
```

## Анимация
```js
let x = 0;
function loop(timestamp) {
  ctx.clearRect(0, 0, canvas.width, canvas.height); // очистить кадр
  x += 2;
  ctx.fillRect(x, 50, 40, 40);
  requestAnimationFrame(loop);                      // ~60 fps, синхронно с отрисовкой
}
requestAnimationFrame(loop);

// с dt для независимости от FPS
let last = 0;
function loop(t) {
  const dt = (t - last) / 1000;                     // секунды с прошлого кадра
  last = t;
  x += speed * dt;
  requestAnimationFrame(loop);
}

// остановить
const id = requestAnimationFrame(loop);
cancelAnimationFrame(id);
```

## Мышь / клики / hit-detection
```js
canvas.addEventListener('click', (e) => {
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;                  // координаты внутри canvas
  const y = e.clientY - rect.top;
});

// проверка попадания в путь (без заливки)
ctx.beginPath();
ctx.arc(cx, cy, r, 0, Math.PI * 2);
if (ctx.isPointInPath(mouseX, mouseY)) { /* попал */ }
if (ctx.isPointInStroke(mouseX, mouseY)) { /* попал в обводку */ }
```

## Экспорт
```js
canvas.toDataURL('image/png');              // base64 строка
canvas.toDataURL('image/jpeg', 0.8);        // с качеством (0-1)
canvas.toBlob((blob) => { /* Blob для скачивания/загрузки */ }, 'image/png');
```

## Offscreen Canvas (в Worker)
```js
const offscreen = canvas.transferControlToOffscreen();
worker.postMessage({ canvas: offscreen }, [offscreen]);
// в воркере:
const ctx = offscreen.getContext('2d');
```

## Производительность
```js
// слои: статичный фон рисовать редко, отдельный canvas поверх — для динамики
// избегать save/restore и смены стилей в горячем цикле рендера
// округлять координаты для избежания субпиксельного сглаживания, если не нужно
ctx.imageSmoothingEnabled = false;          // пиксель-арт без блюра
// batch: группировать одинаковые fillStyle/strokeStyle подряд
// requestAnimationFrame вместо setInterval для анимаций
```

## Полезные константы
```js
Math.PI * 2       // 360°
Math.PI           // 180°
Math.PI / 2       // 90°
deg * Math.PI / 180   // градусы → радианы
rad * 180 / Math.PI   // радианы → градусы
```
