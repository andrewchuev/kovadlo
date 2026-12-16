# Kovadlo

**CAD для 3D-печати. Бесплатно, в браузере.**

[English](README.md) · [Українська](README.uk.md) · **Русский**

[**Открыть Kovadlo**](https://kovadlo.pro/app/) · [Сайт](https://kovadlo.pro/ru/) · [История изменений](CHANGELOG.md) · версия 1.60.10

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/hero-dark.jpg">
  <img alt="Рабочее окно Kovadlo с корпусом Raspberry Pi 5 и крышкой с вентиляцией" src="screenshots/hero-light.jpg">
</picture>

Kovadlo - бесплатный параметрический 3D CAD для любителей и мейкеров, включая новичков, которые сами проектируют свои детали: корпуса, кронштейны, держатели, ручки, таблички. Эскиз с живыми размерами, выдавливание, отверстия, скругление, экспорт в STL или 3MF. Без установки, аккаунт не нужен.

## От эскиза до печати

| | |
| --- | --- |
| **1. Эскиз.** Размеры видны при рисовании: введите значение, и оно станет размером. | **2. Выдавливание.** На расстояние, в две стороны, насквозь или до грани. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-sketch-dark.jpg"><img alt="Эскиз с ограничениями и размерами" src="screenshots/step-sketch-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-extrude-dark.jpg"><img alt="Панель выдавливания с полем расстояния" src="screenshots/step-extrude-light.jpg"></picture> |
| **3. Скругление.** Скруглите рёбра или снимите фаску с живым предпросмотром. | **4. Оболочка.** Сделайте тело полым с заданной толщиной стенки. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-fillet-dark.jpg"><img alt="Панель скругления с выбранными рёбрами" src="screenshots/step-fillet-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-shell-dark.jpg"><img alt="Полый корпус со стенками 2 мм" src="screenshots/step-shell-light.jpg"></picture> |
| **5. Стойки и отверстия.** Красным видно, что удалит вырез. | **6. Эскиз боковых портов.** По прямоугольнику на каждое отверстие, с шириной и высотой. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-standoffs-dark.jpg"><img alt="Отверстия под винты, показанные красным поверх стоек" src="screenshots/step-standoffs-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-sketch-dark.jpg"><img alt="Эскиз трёх отверстий под порты с размерами" src="screenshots/step-ports-sketch-light.jpg"></picture> |
| **7. Вырез сквозь стенку.** Extrude с Cut и Through all: красное показывает, что уйдёт. | **8. Эскиз передних портов.** Паз под USB-C и два прямоугольника под micro-HDMI. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-cut-dark.jpg"><img alt="Отверстия под порты, показанные красным сквозь боковую стенку" src="screenshots/step-ports-cut-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-front-sketch-dark.jpg"><img alt="Эскиз отверстий USB-C и micro-HDMI" src="screenshots/step-front-sketch-light.jpg"></picture> |
| **9. Вырезаем их.** Ещё один вырез насквозь открывает питание и видео. | **10. Все порты открыты.** Последний эскиз и вырез дают слот для SD-карты. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-front-cut-dark.jpg"><img alt="Отверстия USB-C и HDMI, показанные красным сквозь переднюю стенку" src="screenshots/step-front-cut-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-ports-dark.jpg"><img alt="Корпус с вырезами под порты" src="screenshots/step-ports-light.jpg"></picture> |
| **11. Крышка.** Второе тело с вентиляцией и выгравированной надписью. | **12. Экспорт.** STL или 3MF в миллиметрах, готовые для слайсера. |
| <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-lid-dark.jpg"><img alt="Готовый корпус, рядом крышка" src="screenshots/step-lid-light.jpg"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="screenshots/step-export-dark.jpg"><img alt="Диалог экспорта с форматом и качеством" src="screenshots/step-export-light.jpg"></picture> |

## Возможности

- **Инструменты эскиза**: линии, дуги, окружности, прямоугольники, многоугольники, пазы, точки; размеры прямо при рисовании.
- **Ограничения и проекция**: параллельность, касание, равенство, концентричность, симметрия и другие; проекция рёбер тела в эскиз.
- **Правка эскиза**: обрезка, удлинение, скругление углов, смещение, зеркало, прямоугольные и круговые массивы.
- **Текст и SVG**: рельефный или гравированный текст латиницей или кириллицей; вставка логотипа или контура из SVG.
- **Выдавливание и вращение**: новое тело, объединение, вырез или пересечение; тяните стрелку или введите расстояние.
- **Отверстия**: простые, с цековкой и с зенковкой, на глубину или насквозь.
- **Скругление, фаска, оболочка** с живым предпросмотром.
- **Зеркало и массивы** тел и операций.
- **Тела**: объединение, вычитание, пересечение, разделение, перемещение, поворот и копирование.
- **Вспомогательная геометрия**: плоскости со смещением, под углом и посередине, оси.
- **Измерения и сечение**: расстояния, углы, площади, объём и масса; вид в сечении.
- **Параметрическая история**: правка, переименование, отключение и порядок операций, именованные параметры, отмена и повтор.

## Как начать

1. Откройте [kovadlo.pro/app](https://kovadlo.pro/app/) в Chrome или Edge 130+, Firefox 133+ или Safari 18+ (WebGL2). Устанавливать ничего не нужно.
2. Создайте проект и начните эскиз на одной из базовых плоскостей.
3. Нарисуйте замкнутый контур, введите размеры и завершите эскиз.
4. Выдавите контур в тело, затем добавьте отверстия, скругления или оболочку.
5. Экспортируйте STL или 3MF и откройте в своём слайсере.

Проекты хранятся в вашем браузере. Сохраните файл `.kvd`, чтобы иметь копию, или войдите в аккаунт, чтобы синхронизировать проекты между устройствами. Интерфейс доступен на русском, украинском и английском.

## Моделирование с Claude (MCP)

У Kovadlo есть MCP-сервер: Claude Code и другие MCP-клиенты строят модели теми же командами, что и интерфейс.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="screenshots/ai-stand-dark.jpg">
  <img alt="Подставка для смартфона с бортиком и пазом для кабеля, построенная Claude Code" src="screenshots/ai-stand-light.jpg">
</picture>

1. Установите Node.js 20 или новее.
2. В папке, где будут лежать ваши модели, выполните:

   ```bash
   claude mcp add kovadlo -- npx -y "https://kovadlo.pro/mcp/kovadlo-mcp-1.60.10.tgz"
   ```

3. Запустите Claude Code в этой папке, проверьте сервер командой `/mcp` и попросите деталь, например: *Сделай подставку для смартфона шириной 70 мм: спинка с наклоном 70°, бортик спереди 12 мм и паз под зарядный кабель. Экспортируй в STL.*

Сервер читает и записывает файлы только в этой папке.

## Условия

Kovadlo можно бесплатно использовать для личных и коммерческих целей. Ваши модели и напечатанные по ним детали принадлежат вам. Это проприетарная программа: см. [LICENSE](LICENSE). Исходный код не публикуется; в этом репозитории лежат описание и история изменений. Исходники используемых LGPL-библиотек есть на [kovadlo.pro](https://kovadlo.pro/source/README.txt).

## Обратная связь

Нашли ошибку или не хватает функции? [Создайте issue](https://github.com/andrewchuev/kovadlo/issues) или напишите через кнопку обратной связи на [kovadlo.pro](https://kovadlo.pro/ru/).

---

Сделано в [reslab](https://reslab.pro).
