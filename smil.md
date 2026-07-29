# SMIL (SVG-анимации) — шпаргалка

SMIL (Synchronized Multimedia Integration Language) — декларативные анимации прямо внутри SVG,
без JS и CSS. Поддерживается во всех современных браузерах, кроме старого IE/Edge Legacy.
Элементы `<animate>`, `<set>`, `<animateTransform>`, `<animateMotion>` вставляются внутрь SVG-тега,
который нужно анимировать.

## Базовый `<animate>`
```xml
<svg width="200" height="200">
  <circle cx="50" cy="50" r="20" fill="red">
    <animate
      attributeName="cx"          <!-- какой атрибут анимировать -->
      from="50"                   <!-- начальное значение -->
      to="150"                    <!-- конечное значение -->
      dur="2s"                    <!-- длительность -->
      repeatCount="indefinite"    <!-- количество повторов | indefinite -->
    />
  </circle>
</svg>
```

## Основные атрибуты тайминга
```xml
<animate
  attributeName="opacity"
  values="0;1;0"                  <!-- несколько ключевых значений через ; -->
  dur="3s"
  begin="0s"                      <!-- когда начать -->
  end="10s"                       <!-- принудительный конец -->
  repeatCount="indefinite"        <!-- или число, напр. "3" -->
  repeatDur="10s"                 <!-- общая длительность повторов -->
  fill="freeze"                   <!-- freeze = остаться на последнем кадре; remove = вернуться (по умолч.) -->
  restart="always"                <!-- always | whenNotActive | never -->
/>
```

## `values` + `keyTimes` + `keySplines` (тайминг и плавность)
```xml
<animate
  attributeName="r"
  values="20;40;20"                    <!-- 3 ключевых кадра -->
  keyTimes="0;0.5;1"                   <!-- позиции кадров, 0..1, должны совпадать по кол-ву с values -->
  keySplines="0.42 0 0.58 1; 0.42 0 0.58 1" <!-- cubic-bezier между кадрами, на 1 меньше чем values -->
  calcMode="spline"                    <!-- обязателен для keySplines -->
  dur="2s"
  repeatCount="indefinite"
/>
```

### `calcMode` (режим интерполяции)
```
linear    — равномерно (по умолчанию для чисел)
discrete  — резкий скачок между значениями, без интерполяции
paced     — равномерная скорость визуального изменения (игнорирует keyTimes)
spline    — по кривым Безье из keySplines
```

## `<set>` — мгновенная смена значения (без интерполяции)
```xml
<rect width="50" height="50" fill="blue">
  <set attributeName="fill" to="red" begin="click" dur="1s" fill="freeze" />
</rect>
```

## `<animateTransform>` — трансформации
```xml
<!-- вращение -->
<rect x="50" y="50" width="40" height="40">
  <animateTransform
    attributeName="transform"
    type="rotate"                    <!-- rotate | scale | translate | skewX | skewY -->
    from="0 70 70"                   <!-- угол + центр вращения (cx cy) -->
    to="360 70 70"
    dur="2s"
    repeatCount="indefinite"
  />
</rect>

<!-- масштабирование -->
<animateTransform attributeName="transform" type="scale" from="1" to="1.5" dur="1s"
                   begin="0s" fill="freeze" additive="sum" />

<!-- перемещение -->
<animateTransform attributeName="transform" type="translate" from="0 0" to="100 0" dur="1s" />

<!-- несколько трансформаций одновременно (каждая — отдельный animateTransform) -->
<!-- additive="sum" суммирует с текущей трансформацией, не заменяет её -->
```

## `<animateMotion>` — движение по траектории
```xml
<circle r="8" fill="green">
  <animateMotion
    path="M 10,10 C 50,10 50,90 90,90"   <!-- SVG path, как в атрибуте d -->
    dur="3s"
    repeatCount="indefinite"
    rotate="auto"                        <!-- auto | auto-reverse | угол в градусах -->
  />
</circle>

<!-- движение вдоль существующего <path>, определённого отдельно -->
<circle r="8" fill="green">
  <animateMotion dur="3s" repeatCount="indefinite">
    <mpath href="#myPath" />
  </animateMotion>
</circle>
<path id="myPath" d="M 10,10 Q 90,10 90,90" fill="none" stroke="#ccc" />
```

## Триггеры `begin`/`end` (события)
```xml
<!-- по клику на сам элемент -->
<animate begin="click" ... />

<!-- по событию другого элемента (синтаксис id.event) -->
<animate begin="myButton.click" ... />

<!-- задержка после события -->
<animate begin="myButton.click+0.5s" ... />

<!-- по окончании другой анимации -->
<animate id="anim1" attributeName="x" ... dur="1s" />
<animate begin="anim1.end" attributeName="y" ... />

<!-- по наведению мыши -->
<animate begin="mouseover" end="mouseout" ... />

<!-- по загрузке документа -->
<animate begin="0s" ... />                <!-- сразу -->
<animate begin="indefinite" ... />        <!-- запускается только вручную через beginElement() -->
```

## Управление из JS
```js
const anim = document.querySelector('animate');
anim.beginElement();        // запустить анимацию с begin="indefinite"
anim.endElement();          // принудительно завершить

// получить текущее состояние элемента (например время)
svgElement.getCurrentTime();
svgElement.setCurrentTime(1.5);  // перемотать всю SVG-таймлайн на 1.5с
svgElement.pauseAnimations();
svgElement.unpauseAnimations();
```

## Пример: спиннер загрузки
```xml
<svg width="50" height="50" viewBox="0 0 50 50">
  <circle cx="25" cy="25" r="20" fill="none" stroke="#3498db" stroke-width="5"
          stroke-dasharray="90 30" stroke-linecap="round">
    <animateTransform attributeName="transform" type="rotate"
                       from="0 25 25" to="360 25 25" dur="1s" repeatCount="indefinite" />
  </circle>
</svg>
```

## Пример: рисование линии (stroke-dash анимация)
```xml
<svg width="200" height="50">
  <path id="line" d="M10,25 L190,25" stroke="black" stroke-width="3"
        stroke-dasharray="200" stroke-dashoffset="200">
    <animate attributeName="stroke-dashoffset" from="200" to="0"
             dur="2s" fill="freeze" />
  </path>
</svg>
```

## Множественные анимации одного атрибута (аддитивность)
```xml
<rect width="30" height="30">
  <!-- accumulate="sum" — каждый повтор добавляется к предыдущему результату -->
  <animateTransform attributeName="transform" type="translate"
                     from="0 0" to="20 0" dur="1s"
                     repeatCount="5" additive="sum" accumulate="sum" />
</rect>
```

## Особенности и подводные камни
```
- SMIL считается "в поддержке, но не развивается" — для новых проектов чаще советуют
  CSS-анимации/Web Animations API поверх SVG, а SMIL — для standalone .svg файлов без JS.
- begin/end поддерживают списки через ";" — сработает первое подходящее событие.
- fill="freeze" держит конечное состояние только пока элемент в DOM;
  при повторной вставке SVG анимация сбрасывается.
- Анимация transform в CSS и SMIL одновременно на одном элементе может конфликтовать —
  не смешивать.
- Внутри <symbol>/<use> анимации SMIL работают независимо в каждом экземпляре <use>.
```
