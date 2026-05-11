# Страница технических работ

Анимированная игра-динозаврик на HTML и CSS без JavaScript. С кнопкой прыжка.

<a href="https://boykopovar.github.io/DinoTech">
    <img src="./demo.png" alt="Demo" width="600">
</a>

<a href="https://boykopovar.github.io/DinoTech">
    <img src="./demo_no-js.png" alt="JS disabled" width="600">
</a>

## Логика работы

Дорожка и кактусы перемещаются через `shift-track`.

Динозаврик реализован одним HTML-элементом с помощью `box-shadow`. Анимация `animate-legs` переключает состояния ног.

Прыжок выполняется через `leap-motion`. Во время прыжка основная анимация приостанавливается.

`reveal-end` и `reveal-end-text` управляют появлением сообщений.

После нескольких неудачных прыжков возможно накопление рассинхронизации `reveal-end` из-за смещения основной анимации (так как она ставится на паузу). Чтобы это исправить нужна точная калибровка интервал `reveal-end`:

```css
@keyframes reveal-end {
  0% {
    opacity: 0;
    pointer-events: none;
  }
  9% {
    opacity: 0;
  }
  10% {
    opacity: 1;
  }
  11% {
    opacity: 0;
  }
  17% {
    opacity: 0;
  }
  21% {
    opacity: 0;
  }
  25% {
    opacity: 0;
  }
  28% {
    opacity: 1;
  }
  31% {
    opacity: 0;
  }
  36% {
    opacity: 1;
  }
  39% {
    opacity: 0;
  }
  40% {
    opacity: 1;
  }
  41% {
    opacity: 0;
  }
  49% {
    opacity: 0;
  }
  50% {
    opacity: 1;
  }
  51% {
    opacity: 0;
  }
  59% {
    opacity: 0;
  }
  60% {
    opacity: 1;
  }
  61% {
    opacity: 0;
  }
  69% {
    opacity: 0;
  }
  70% {
    opacity: 1;
  }
  71% {
    opacity: 0;
  }
  79% {
    opacity: 0;
  }
  80% {
    opacity: 1;
  }
  81% {
    opacity: 0;
  }
  89% {
    opacity: 0;
  }
  90% {
    opacity: 1;
  }
  91% {
    opacity: 0;
  }
  100% {
    opacity: 0;
  }
}
```
