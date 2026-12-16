# Kovadlo

**CAD для 3D-друку. Безкоштовно, у браузері.**

[English](README.md) · **Українська** · [Русский](README.ru.md)

[**Відкрити Kovadlo**](https://kovadlo.pro/app/) · [Сайт](https://kovadlo.pro/uk/) · [Історія змін](CHANGELOG.md) · версія 1.60.10

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.jpg">
  <img alt="Робоче вікно Kovadlo з корпусом Raspberry Pi 5 та кришкою з вентиляцією" src="screenshots/hero-light.jpg">
</picture>

Kovadlo - безкоштовний параметричний 3D CAD для аматорів і мейкерів, зокрема початківців, які самі проєктують свої деталі: корпуси, кронштейни, тримачі, ручки, таблички. Ескіз із живими розмірами, видавлювання, отвори, заокруглення, експорт у STL або 3MF. Без встановлення, акаунт не потрібен.

## Від ескізу до друку

| | |
| --- | --- |
| **1. Ескіз.** Розміри видно під час малювання: введіть значення, і воно стане розміром. | **2. Видавлювання.** На відстань, у два боки, наскрізь або до грані. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-sketch-dark.jpg"><img alt="Ескіз з обмеженнями й розмірами" src="screenshots/step-sketch-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-extrude-dark.jpg"><img alt="Панель видавлювання з полем відстані" src="screenshots/step-extrude-light.jpg"></picture> |
| **3. Заокруглення.** Заокругліть ребра або зніміть фаску з живим попереднім переглядом. | **4. Оболонка.** Зробіть тіло порожнистим із заданою товщиною стінки. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-fillet-dark.jpg"><img alt="Панель заокруглення з вибраними ребрами" src="screenshots/step-fillet-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-shell-dark.jpg"><img alt="Порожнистий корпус зі стінками 2 мм" src="screenshots/step-shell-light.jpg"></picture> |
| **5. Стійки й отвори.** Червоним видно, що видалить виріз. | **6. Ескіз бічних портів.** По прямокутнику на кожен отвір, з шириною та висотою. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-standoffs-dark.jpg"><img alt="Отвори під гвинти, показані червоним поверх стійок" src="screenshots/step-standoffs-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-sketch-dark.jpg"><img alt="Ескіз трьох отворів під порти з розмірами" src="screenshots/step-ports-sketch-light.jpg"></picture> |
| **7. Виріз крізь стінку.** Extrude з Cut і Through all: червоне показує, що зникне. | **8. Ескіз передніх портів.** Паз під USB-C і два прямокутники під micro-HDMI. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-cut-dark.jpg"><img alt="Отвори під порти, показані червоним крізь бічну стінку" src="screenshots/step-ports-cut-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-front-sketch-dark.jpg"><img alt="Ескіз отворів USB-C і micro-HDMI" src="screenshots/step-front-sketch-light.jpg"></picture> |
| **9. Вирізаємо їх.** Ще один виріз наскрізь відкриває живлення та відео. | **10. Усі порти відкриті.** Останній ескіз і виріз дають слот для SD-карти. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-front-cut-dark.jpg"><img alt="Отвори USB-C і HDMI, показані червоним крізь передню стінку" src="screenshots/step-front-cut-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-dark.jpg"><img alt="Корпус з вирізами під порти" src="screenshots/step-ports-light.jpg"></picture> |
| **11. Кришка.** Друге тіло з вентиляцією та гравірованим написом. | **12. Експорт.** STL або 3MF у міліметрах, готові для слайсера. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-lid-dark.jpg"><img alt="Готовий корпус, поруч кришка" src="screenshots/step-lid-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-export-dark.jpg"><img alt="Діалог експорту з форматом і якістю" src="screenshots/step-export-light.jpg"></picture> |

## Можливості

- **Інструменти ескізу**: лінії, дуги, кола, прямокутники, багатокутники, пази, точки; розміри під час малювання.
- **Обмеження й проєкція**: паралельність, дотик, рівність, концентричність, симетрія та інші; проєкція ребер тіла в ескіз.
- **Редагування ескізу**: обрізання, подовження, заокруглення кутів, зміщення, дзеркало, прямокутні й колові масиви.
- **Текст і SVG**: рельєфний або гравірований текст латиницею чи кирилицею; вставка логотипа або контуру з SVG.
- **Видавлювання й обертання**: нове тіло, об'єднання, виріз або перетин; тягніть стрілку або введіть відстань.
- **Отвори**: прості, з цекуванням і з зенкуванням, на глибину або наскрізь.
- **Заокруглення, фаска, оболонка** з живим попереднім переглядом.
- **Дзеркало й масиви** тіл та операцій.
- **Тіла**: об'єднання, віднімання, перетин, розділення, переміщення, поворот і копіювання.
- **Допоміжна геометрія**: площини зі зміщенням, під кутом і посередині, осі.
- **Вимірювання й переріз**: відстані, кути, площі, об'єм і маса; вигляд у перерізі.
- **Параметрична історія**: редагування, перейменування, вимкнення й порядок операцій, іменовані параметри, скасування й повтор.

## Як почати

1. Відкрийте [kovadlo.pro/app](https://kovadlo.pro/app/) у Chrome або Edge 130+, Firefox 133+ чи Safari 18+ (WebGL2). Встановлювати нічого не треба.
2. Створіть проєкт і почніть ескіз на одній з базових площин.
3. Намалюйте замкнений контур, введіть розміри та завершіть ескіз.
4. Видавіть контур у тіло, потім додайте отвори, заокруглення або оболонку.
5. Експортуйте STL або 3MF і відкрийте у своєму слайсері.

Проєкти зберігаються у вашому браузері. Збережіть файл `.kvd`, щоб мати копію, або увійдіть в акаунт, щоб синхронізувати проєкти між пристроями. Інтерфейс доступний українською, англійською та російською.

## Моделювання з Claude (MCP)

Kovadlo має MCP-сервер: Claude Code та інші MCP-клієнти будують моделі тими самими командами, що й інтерфейс.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ai-stand-dark.jpg">
  <img alt="Підставка для смартфона з бортиком і пазом для кабелю, побудована Claude Code" src="screenshots/ai-stand-light.jpg">
</picture>

1. Встановіть Node.js 20 або новіший.
2. У теці, де лежатимуть ваші моделі, виконайте:

   ```bash
   claude mcp add kovadlo -- npx -y "https://kovadlo.pro/mcp/kovadlo-mcp-1.60.10.tgz"
   ```

3. Запустіть Claude Code у цій теці, перевірте сервер командою `/mcp` і попросіть деталь, наприклад: *Зроби підставку для смартфона шириною 70 мм: спинка з нахилом 70°, бортик спереду 12 мм і паз під зарядний кабель. Експортуй у STL.*

Сервер читає та записує файли лише в цій теці.

## Умови

Kovadlo можна безкоштовно використовувати для особистих і комерційних цілей. Ваші моделі та надруковані за ними деталі належать вам. Це пропрієтарна програма: див. [LICENSE](LICENSE). Вихідний код не публікується; у цьому репозиторії лежать опис та історія змін. Вихідні коди використаних LGPL-бібліотек є на [kovadlo.pro](https://kovadlo.pro/source/README.txt).

## Зворотний зв'язок

Знайшли помилку або бракує функції? [Створіть issue](https://github.com/andrewchuev/kovadlo/issues) або напишіть через кнопку зворотного зв'язку на [kovadlo.pro](https://kovadlo.pro/uk/).

---

Зроблено в [reslab](https://reslab.pro).
