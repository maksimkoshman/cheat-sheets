# JS-анимации — шпаргалка

## requestAnimationFrame (базовый цикл)
```js
let rafId;
function loop(timestamp) {
  // timestamp — DOMHighResTimeStamp, мс с начала загрузки страницы
  rafId = requestAnimationFrame(loop);
  // ... логика кадра ...
}
rafId = requestAnimationFrame(loop);
cancelAnimationFrame(rafId);                // остановить
```

### Анимация независимая от FPS (delta time)
```js
let last = performance.now();
function loop(now) {
  const dt = (now - last) / 1000;           // секунды с прошлого кадра
  last = now;

  x += speed * dt;                          // движение не зависит от частоты кадров

  requestAnimationFrame(loop);
}
requestAnimationFrame(loop);
```

### Анимация с длительностью и прогрессом (0..1)
```js
function animate({ duration, onUpdate, onComplete, easing = t => t }) {
  const start = performance.now();
  function frame(now) {
    let t = Math.min((now - start) / duration, 1); // прогресс 0..1
    onUpdate(easing(t));
    if (t < 1) requestAnimationFrame(frame);
    else onComplete?.();
  }
  requestAnimationFrame(frame);
}

animate({
  duration: 500,
  easing: easeOutCubic,
  onUpdate: t => { el.style.transform = `translateX(${t * 200}px)`; },
});
```

## Функции плавности (easing)
```js
const linear       = t => t;
const easeInQuad   = t => t * t;
const easeOutQuad  = t => t * (2 - t);
const easeInOutQuad = t => t < 0.5 ? 2 * t * t : -1 + (4 - 2 * t) * t;

const easeInCubic  = t => t * t * t;
const easeOutCubic = t => --t * t * t + 1;
const easeInOutCubic = t =>
  t < 0.5 ? 4 * t * t * t : (t - 1) * (2 * t - 2) * (2 * t - 2) + 1;

const easeOutElastic = t =>
  t === 0 ? 0 : t === 1 ? 1 :
  Math.pow(2, -10 * t) * Math.sin((t - 0.075) * (2 * Math.PI) / 0.3) + 1;

const easeOutBounce = t => {
  const n1 = 7.5625, d1 = 2.75;
  if (t < 1 / d1) return n1 * t * t;
  if (t < 2 / d1) return n1 * (t -= 1.5 / d1) * t + 0.75;
  if (t < 2.5 / d1) return n1 * (t -= 2.25 / d1) * t + 0.9375;
  return n1 * (t -= 2.625 / d1) * t + 0.984375;
};

// CSS cubic-bezier эквивалент через canvas/DOM недоступен напрямую в JS —
// для сложных кривых используйте библиотеку или CSS transition-timing-function
```

## Web Animations API (WAAPI)
```js
const anim = el.animate(
  [
    { transform: 'translateX(0)', opacity: 1 },      // keyframe 0%
    { transform: 'translateX(200px)', opacity: 0.5 }, // keyframe 100%
  ],
  {
    duration: 500,
    easing: 'ease-out',            // linear | ease | ease-in | ease-out | cubic-bezier(...)
    iterations: 1,                 // Infinity — бесконечно
    direction: 'normal',           // normal | reverse | alternate | alternate-reverse
    fill: 'forwards',              // сохранить состояние конечного кадра
    delay: 0,
    endDelay: 0,
  }
);

anim.play();
anim.pause();
anim.reverse();
anim.cancel();                    // сброс к исходному состоянию
anim.finish();                    // мгновенно завершить
anim.playbackRate = 2;            // ускорить в 2 раза

await anim.finished;              // Promise, резолвится по завершении
anim.onfinish = () => { /* ... */ };

anim.currentTime = 250;           // перемотать на 250мс (скраббинг)
anim.updatePlaybackRate(0.5);     // плавно изменить скорость

// несколько свойств + промежуточные keyframes (offset)
el.animate([
  { transform: 'scale(1)', offset: 0 },
  { transform: 'scale(1.2)', offset: 0.5 },
  { transform: 'scale(1)', offset: 1 },
], { duration: 600, iterations: Infinity });
```

## CSS-анимации, управляемые из JS
```js
// transition: изменение через класс/стиль запускает переход, если он описан в CSS
el.classList.add('is-open');       // CSS: .box { transition: transform .3s ease; }

// принудительный reflow, чтобы transition сработал после смены display
el.style.display = 'block';
el.offsetHeight;                   // форсировать reflow ("трюк")
el.classList.add('fade-in');

// подписка на события transition/animation
el.addEventListener('transitionend', (e) => { e.propertyName; });
el.addEventListener('animationend', () => {});
el.addEventListener('animationiteration', () => {});

// программный запуск CSS @keyframes
el.style.animation = 'none';
requestAnimationFrame(() => { el.style.animation = 'shake 0.4s'; });
```

## Точная привязка к времени (setTimeout / setInterval — избегать для анимаций)
```js
// НЕ рекомендуется: дрейфует, не синхронизирован с отрисовкой, работает в фоновой вкладке
setInterval(() => { x += 1; render(); }, 16);

// requestAnimationFrame сам приостанавливается в неактивной вкладке — экономит батарею/CPU
```

## Троттлинг тяжёлых обработчиков (scroll/resize) через rAF
```js
let ticking = false;
window.addEventListener('scroll', () => {
  if (!ticking) {
    requestAnimationFrame(() => {
      updateOnScroll();
      ticking = false;
    });
    ticking = true;
  }
});
```

## FLIP-техника (плавный переход layout-изменений)
```js
// First: запомнить начальную позицию
const first = el.getBoundingClientRect();

el.classList.add('moved');       // изменение, вызывающее layout-shift

// Last: позиция после изменения
const last = el.getBoundingClientRect();

// Invert: сдвинуть визуально обратно в исходную позицию
const dx = first.left - last.left;
const dy = first.top - last.top;
el.style.transform = `translate(${dx}px, ${dy}px)`;
el.style.transition = 'none';

// Play: в следующем кадре анимировать к нулю (к реальной позиции)
requestAnimationFrame(() => {
  el.style.transition = 'transform 300ms ease';
  el.style.transform = '';
});
```

## Пружинная анимация (spring, без библиотек)
```js
function spring({ stiffness = 0.1, damping = 0.8, onUpdate, target }) {
  let value = 0, velocity = 0;
  function step() {
    const force = (target - value) * stiffness;
    velocity = (velocity + force) * damping;
    value += velocity;
    onUpdate(value);
    if (Math.abs(target - value) > 0.01 || Math.abs(velocity) > 0.01) {
      requestAnimationFrame(step);
    }
  }
  requestAnimationFrame(step);
}
```

## IntersectionObserver + анимация при появлении
```js
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible'); // запускает CSS transition/animation
      observer.unobserve(entry.target);      // один раз
    }
  });
}, { threshold: 0.2 });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
```

## matchMedia — уважать prefers-reduced-motion
```js
const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

if (reduceMotion) {
  el.style.transform = 'translateX(200px)';   // сразу конечное состояние, без анимации
} else {
  el.animate([...], { duration: 500 });
}
```

## Производительность
```js
// анимировать только transform и opacity — не вызывают layout/reflow
el.style.transform = 'translateX(100px)';   // хорошо (composite-слой на GPU)
el.style.left = '100px';                    // плохо (layout на каждый кадр)

// подсказать браузеру заранее выделить composite-слой
el.style.willChange = 'transform, opacity';
// снять после анимации, иначе лишний расход памяти
el.style.willChange = 'auto';

// избегать чтения layout-свойств (offsetTop, getBoundingClientRect) внутри цикла rAF
// вперемешку с записью стилей — вызывает layout thrashing (принудительный reflow)

// группировать: сначала все чтения, потом все записи
const rects = elements.map(el => el.getBoundingClientRect()); // читаем
elements.forEach((el, i) => { el.style.transform = `...`; }); // потом пишем
```

## requestIdleCallback (некритичная работа между кадрами)
```js
requestIdleCallback((deadline) => {
  while (deadline.timeRemaining() > 0 && tasks.length) {
    doWork(tasks.pop());
  }
}, { timeout: 1000 });
```
