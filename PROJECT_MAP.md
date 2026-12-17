# PROJECT_MAP — Cimateck (OpenCart 3)

Справочник кастомной части витрины. Стандартные файлы движка здесь не перечисляются: если шаблона нет в теме `SplitPlus`, OpenCart берёт его из `public/catalog/view/theme/default/`.

Документ-корень сайта: `public/`. Локальный адрес: `http://climateck.local/`. База `climateck`, префикс таблиц `oc_`.

Целевая структура страниц — `SITE_ARCHITECTURE.md`. Стандарт оформления — `DESIGN_SYSTEM.md`. Текущая вёрстка SplitPlus этим документам ещё не приведена.

Статический макет витрины: `_mockup/`. Главная — `index.html`, `css/home.css`. Категория — `category.html`, `css/category.css`, `js/category.js`. Карточка товара — `product.html`, `css/product.css`, `js/product.js`: галерея, пять характеристик, опции, покупка «под ключ», вкладки и липкая панель на мобильном. Подбор по площади — `quiz.html`, услуги — `services.html`, монтаж — `installation.html`; их общие стили — `css/pages.css`, сценарий подбора и заявки — `js/pages.js`. Корзина — `cart.html`, оформление — `checkout.html`, общие стили `css/checkout.css`. Пересчёт корзины и промокод `CLIMA` — `js/cart.js` (состав пишется в `sessionStorage`, ключ `climateckMockCart`). Форма заказа — `js/checkout.js`: одна страница под модуль `custom`, блоки `data-custom` = `customer`, `shipping`, `comment`, `payment`, `cart`, `total`. Блок `login` не выводится, регистрация не нужна. Контентные страницы — `css/info.css`, `js/info.js`: работы (`works.html`, фильтр типа объекта и разворот в модалке), о компании (`about.html`), контакты (`contacts.html`), гарантия (`warranty.html`), акции (`specials.html`), вопрос-ответ (`faq.html`). Сравнение товаров — `compare.html`, `css/compare.css`, `js/compare.js`: таблица 4 моделей со sticky-шапкой карточек, переключатель «Только различия» (JS-фильтр строк), кнопка «Очистить список», пустое состояние `compare.html#empty`. Характеристики строго по `SITE_ARCHITECTURE.md`: площадь, тип компрессора, шум, охлаждение, обогрев, энергоэффективность, Wi-Fi, цена оборудования, цена монтажа, итого «под ключ». Избранное — `wishlist.html`, `js/wishlist.js`: сетка карточек с активным сердечком, клик удаляет карточку с анимацией и обновляет счётчик, кнопка «Очистить избранное», пустое состояние `wishlist.html#empty` с переходами в каталог и подбор. Страница без формы авторизации (модификатор избранного для гостей). Блог — `blog.html`, `css/blog.css`, `js/blog.js`: рубрики, сетка из трёх колонок, пагинация по 6 карточек. Статья — `article.html` на тех же стилях: колонка чтения, оглавление, таблица «инвертор / on/off», три карточки моделей с ценой техники и монтажа, форма подбора в сайдбаре и блок «Читайте также». В макете все карточки статей ведут на `article.html`. Общие токены, шапка, подвал и карточка — `css/tokens.css`, `css/components.css`, `js/mockup.js`. Перед подвалом на всех страницах макета стоит сквозной блок `#cta`: слева кадр `img/cta-banner.png` (семья и внутренний блок), справа форма «Заказать консультацию и подбор за 5 минут» (имя, телефон, согласие 152-ФЗ, кнопка «Подобрать»). Заявка идёт в тот же обработчик `data-lead`, что и попап шапки. На главной прежний блок «Не знаете, какую модель взять» заменён этим CTA. Полоса доверия `.trust__list` на главной: когда блок доскроллили, цифры быстро пробегают от единицы до итога (`js/mockup.js`). Секции ниже первого экрана, нижние блоки карточки и страниц, CTA и подвал проявляются при доскролле за 0,5 с со сдвигом 16 px (`js/mockup.js` и `css/components.css`). То, что уже на экране, не ждёт анимацию. В левой колонке первого экрана баннер «Заказать консультацию и подбор» ведёт к `#cta`. Шапка, подвал и мобильное меню на всех страницах ведут на одни и те же файлы: каталог `category.html`, подбор `quiz.html`, услуги `services.html`, монтаж `installation.html`, работы `works.html`, о компании `about.html`, контакты `contacts.html`, блог `blog.html` (в верхней полосе сразу после «Контакты», в подвале — колонка «Информация»), акции `specials.html`, гарантия `warranty.html`, вопрос-ответ `faq.html`, доставка и оплата `faq.html#delivery`, сравнение `compare.html`, избранное `wishlist.html`, корзина `cart.html`. Карточки ведут на `product.html`, «В корзину» показывает уведомление, «Заказать под ключ» — на `checkout.html`. В левом нижнем углу сворачиваемая панель «Навигация по макету» (`js/mockup.js`, стили в `css/components.css`): все 18 страниц плюс пустые состояния корзины, сравнения и избранного. Пути к CSS, JS и страницам относительные. Папка в `.gitignore`, в тему OpenCart не подключена. Открывать через локальный сервер из корня проекта: `/_mockup/index.html`, `/_mockup/category.html`, `/_mockup/product.html`, `/_mockup/quiz.html`, `/_mockup/services.html`, `/_mockup/installation.html`, `/_mockup/cart.html`, `/_mockup/checkout.html`, `/_mockup/works.html`, `/_mockup/about.html`, `/_mockup/contacts.html`, `/_mockup/warranty.html`, `/_mockup/specials.html`, `/_mockup/faq.html`, `/_mockup/compare.html`, `/_mockup/wishlist.html`, `/_mockup/blog.html`, `/_mockup/article.html`.

## Общая информация

| | |
| --- | --- |
| Движок | OpenCart **3.0.3.8** (`public/index.php`, константа `VERSION`). Русская сборка: `tweak.ocmod.xml`, `tweak-54fz.ocmod.xml` |
| Магазин | **Cimateck**, язык витрины `ru-ru` |
| Активная тема | **SplitPlus** (`oc_setting.config_theme`). Каталог темы включён: `theme_SplitPlus_status = 1`, `theme_SplitPlus_directory = SplitPlus` |
| Запасная тема | `default` — полный набор шаблонов движка (~131 `.twig`). В `SplitPlus` переопределены только файлы из списка ниже |

### Пути темы SplitPlus

Корень: `public/catalog/view/theme/SplitPlus/`

| Что | Путь | Как подключается |
| --- | --- | --- |
| Шаблоны | `template/**/*.twig` | Контроллеры через `$this->load->view(...)`. При отсутствии файла — fallback в `default` |
| Стили (исходники) | `stylesheet/style.scss`, `stylesheet/product.scss` | Правки вносить в `.scss`, затем компилировать в соседний `.css` |
| Стили (на сайте) | `stylesheet/style.css`, `stylesheet/product.css` | Жёстко в `<head>` шапки: `template/common/header.twig` |
| Стили, не используемые шапкой | `stylesheet/style.min.css` (старый минифицированный снимок), `stylesheet/stylesheet.css` (пустой файл) | На витрину не подключены |
| Скрипты темы | `javascript/script.js`, `javascript/product.js` | Подключаются в конце `template/common/footer.twig` |
| Общие скрипты движка | `public/catalog/view/javascript/jquery/jquery-2.1.1.min.js`, `bootstrap`, `common.js` | Тоже из `header.twig` |
| Шрифт | `fonts/` (Suisse Intl) | `@font-face` в `style.scss` |
| Картинки темы | `image/` (иконки соцсетей, корзины, сравнения, избранного) | Прямые пути в шаблонах шапки и корзины |

Кэш модификаторов (то, что реально исполняется после «Обновить модификаторы»): `public/system/storage/modification/`. Исходники править в `public/catalog` и `public/system/*.ocmod.xml`, не в кэше.

## Карта ключевых разделов сайта

Главная (`common/home`) сама почти пустая: `template/common/home.twig` выводит шапку, `{{ content_top }}`, `{{ content_bottom }}` и подвал. Блоки главной задаются макетом **«Главная / Home»** (`oc_layout.layout_id = 1`, маршрут `common/home`), позиция `content_top`, порядок сверху вниз.

| Элемент интерфейса | Шаблон (.twig) | Контроллер (.php) | Модель / стили / данные |
| --- | --- | --- | --- |
| Каркас страницы, `<head>`, логотип CLIMATECK, телефон, соцсети, сравнение, избранное | `SplitPlus/template/common/header.twig` | `catalog/controller/common/header.php` | Счётчики корзины / избранного / сравнения считаются в контроллере. Стили: `style.css` |
| Верхнее меню (О компании, Услуги, Доставка и оплата, Акции, Вопрос-ответ, Контакты) | HTML собирает `catalog/controller/extension/ctmenu_tpl/list.php` | `catalog/controller/extension/ctmenu.php` → `header.php` вызывает `ctmenu` с `id = 1` | Модель `catalog/model/extension/ctmenu.php`. Пункты в `oc_ctmenu` / `oc_ctmenu_link` / `oc_ctmenu_link_description`, меню «Меню в шапке» |
| Кнопка «Каталог» и мегаменю категорий (3 уровня) | `SplitPlus/template/common/menu.twig` (варианты `menu-v1.twig`, `menu--old.twig` на сайт не выводятся) | `catalog/controller/common/menu.php` | Модель `catalog/model/catalog/category.php`. Берутся корневые категории с `top = 1`. Мобильная копия верхнего меню: `ctmenu` `id = 1`, шаблон `ctmenu_tpl/header__menu--mobile.php`. Логика открытия: inline-script в `menu.twig` и `javascript/script.js` |
| Поиск в шапке | `SplitPlus/template/common/search.twig` | `catalog/controller/common/search.php` | Модуль `live_search` установлен в `oc_extension`, но в шаблон поиска темы не подключён |
| Мини-корзина (попап) | `SplitPlus/template/common/cart.twig` | `catalog/controller/common/cart.php` | Иконка `image/site/svg/cart.svg` |
| Попап «Обратный звонок» и попап «Заявка оставлена» | Разметка и JS в `SplitPlus/template/common/footer.twig` | Отправка: `catalog/controller/common/header.php` → `send_form()` (`index.php?route=common/header/send_form`) | Письмо на `config_email`, тема «Заявка с сайта climateck.ru». Кнопка в шапке: `.btn--popup` / `data-popup="popup--callback"` |
| Подвал: колонка «Каталог», колонки меню, контакты | `SplitPlus/template/common/footer.twig` | `catalog/controller/common/footer.php` | Каталог — корневые категории (`model catalog/category`). Колонки «Услуги» и «Информация» — `ctmenu` `id = 2`, шаблон `ctmenu_tpl/footer__item.php`. Телефон, email, адрес — настройки магазина. Меню `oc_ctmenu.id = 3` («Информация») в шаблоны не подключено |
| **Главная.** Слайдер + форма «Подобрать кондиционер» | `SplitPlus/template/extension/module/slideshow.twig` | `catalog/controller/extension/module/slideshow.php` | Макет: модуль `slideshow.27` «Home Page». Картинки — баннер модуля. Форма захардкожена в twig (имя, телефон) и уходит в тот же `header/send_form`, класс `.form-callback`. Стили: `.banner-callback` в `style.scss` |
| **Главная.** Карусель брендов | `SplitPlus/template/extension/module/carousel.twig` | `catalog/controller/extension/module/carousel.php` | Модуль `carousel.29` «Бренды на главной - Карусель». Стили: `.carousel` |
| **Главная.** Плитки категорий | `SplitPlus/template/extension/module/category.twig` | `catalog/controller/extension/module/category.php` | Модуль макета `category` (без id). Контроллер отдаёт корневые категории и картинку 650×650. Сейчас на витрине: Кондиционирование, Вентиляция, Отопление, Услуги. Стили: `.categories` |
| **Главная.** Баннер | `SplitPlus/template/extension/module/banner.twig` | `catalog/controller/extension/module/banner.php` | Модуль `banner.32` «Баннер на главной». Стили: `.banner` |
| **Главная.** Блок товаров «Хит продаж» | `SplitPlus/template/extension/module/bestseller.twig` | `catalog/controller/extension/module/bestseller.php` | Модуль `bestseller.33` «Хиты продаж на главной». Заголовок на витрине из языка: `catalog/language/ru-ru/extension/module/bestseller.php` → «Хит продаж». Товары — `model catalog/product`, `getBestSellerProducts` |
| **Главная.** «Услуги», «Как заказать», статья о компании, «Напишите нам» | Обёртка `SplitPlus/template/extension/module/html.twig` (`.block.block--custom`) | `catalog/controller/extension/module/html.php` | HTML хранится в `oc_module.setting`, не в файлах. Модули: `html.34` Услуги (`.services`), `html.35` Как заказать (`.how-order`), `html.37` статья о компании, `html.36` Напишите нам (`.write`). Стили этих секций — в `style.scss` |
| Страница категории: хлебные крошки, подкатегории, сортировка, сетка карточек со сменой фото | `SplitPlus/template/product/category.twig` | `catalog/controller/product/category.php` | Доп. изображения товара для ховера собираются в контроллере (`images`, ресайз 300×300). Слайдер ховера: `javascript/script.js`. Фильтр слева — модуль OCFilter на макете «Категории» (`column_left`). OCMOD OCFilter дописывает разметку фильтра в этот twig (копия в `storage/modification/.../SplitPlus/template/product/category.twig`) |
| Карточка товара: галерея, опции, характеристики, цена, доставка, вкладки, формы | `SplitPlus/template/product/product.twig` | `catalog/controller/product/product.php` | Стили `product.scss` / `product.css`, поведение вкладок, зума и превью — `javascript/product.js`. Вкладка «Доставка и оплата» — статья `information_id = 10` (`delivery_info`). Отзывы подключаются из темы default: `default/template/product/review.twig`. Блок «Возникли вопросы?» вызывает `handleSubmit` — функции в `script.js` / `product.js` нет. Кнопки «Консультация инженера» и «Быстрый заказ» в шаблоне есть, отдельных обработчиков в JS темы нет |
| Контакты, покупатель, оформление заказа, поиск, производители | Шаблоны **default**, своих twig в SplitPlus нет | Стандартные контроллеры `information/contact`, `checkout/*`, `product/search`, `product/manufacturer` | Оформление заказа переопределено модулем `custom` (простое оформление). Согласие с политикой на контактах и регистрации — OCMOD `tweak-54fz` |

## Модификаторы и модули

### Файлы OCMOD в `public/system/`

Они подхватываются при обновлении модификаторов вместе с записями из `oc_modification`.

| Файл | Что делает на витрине |
| --- | --- |
| `modification.xml` | Системный модификатор OpenCart: подмена `require/include` и чтение twig из кэша модификаций. Не трогать |
| `ocfilter.ocmod.xml` | **OCFilter 4.8.2.** Фильтр в категориях, поиске, производителях и акциях; SEO-страницы фильтра; правки `product/category`, `product/product`, `seo_url`, `catalog/product`. На макете категории модуль висит в `column_left` |
| `tweak.ocmod.xml` | Русская сборка 3.0.3.8. Почти целиком админка: меню, файловый менеджер, форма товара, маркетплейс. На витрину влияет точечно (`catalog/controller/tool/upload.php`, `catalog/controller/mail/affiliate.php`) |
| `tweak-54fz.ocmod.xml` | 152-ФЗ: чекбокс согласия на контактах, регистрации и в письмах. Правит `catalog/controller/information/contact.php`, регистрацию и `default/template/information/contact.twig` |
| `simplepars.ocmod.xml` | Только пункт «SimplePars» в левом меню админки. Парсер товаров, на вёрстку витрины не влияет |

### Модификаторы из админки (`oc_modification`, статус включён)

Их XML лежит в базе, результат уже в `storage/modification/`.

| Имя | Код | Зачем |
| --- | --- | --- |
| Admin Quick Edit PRO 6.2.4 | `admin_quick_edit` | Быстрое редактирование в списках админки. Витрину не рисует |
| Закладки без регистрации | `dev_opencart_com_wishlist_without_register` | Избранное для гостя. Поэтому шапка считает wishlist из сессии |
| Простое оформление заказа | `dev_opencart_com_just_oform_zakaz` | Модуль `custom`: контроллеры `catalog/controller/extension/module/custom/` и `catalog/controller/extension/module/custom.php`. Подменяет стандартный checkout |
| SVG-support 0.2 | `SVG-support` | Загрузка SVG в менеджере файлов |

### Кастомные модули и сущности

| Модуль | Где код | Состояние |
| --- | --- | --- |
| **ctmenu** | `catalog/controller/extension/ctmenu.php`, `ctmenu_tpl/*.php`, `catalog/model/extension/ctmenu.php` | Своё меню магазина. Таблицы `oc_ctmenu`, `oc_ctmenu_link`, `oc_ctmenu_link_description`. В `oc_extension` записи нет — вызывается напрямую из шапки, меню и подвала |
| **OCFilter** | `catalog/controller/extension/module/ocfilter.php`, `catalog/model/extension/module/ocfilter.php`, `system/library/ocfilter/`, шаблон модуля в теме default: `default/template/extension/module/ocfilter48/` | Установлен, фильтр на категориях. Таблицы `oc_ocfilter_*` |
| **HTML / Banner / Carousel / Slideshow / Bestseller / Category** | Стандартные контроллеры модулей + переопределённые twig в SplitPlus | Включены на главной, см. таблицу разделов |
| **custom** (простое оформление) | `catalog/controller/extension/module/custom.php` и подпапка `custom/` | В `oc_extension` (`module.custom`), включается модификатором «Простое оформление заказа» |
| **live_search** | `catalog/controller/extension/module/live_search.php`, `catalog/view/javascript/live_search/` | В `oc_extension` есть, в шапке SplitPlus не подключён |
| **sms_alert** | `catalog/controller/extension/module/sms_alert.php`, админ-контроллер рядом | Файлы на месте, в `oc_extension` записи нет |
| **SimplePars** | `admin/controller/catalog/simplepars.php` | Админский парсер, пункт меню через `simplepars.ocmod.xml` |
| **service** | `admin/controller/catalog/service.php` | Админский контроллер по образцу категорий. На витрину SplitPlus не выведен |

Установленные в `oc_extension` модули витрины: `account`, `banner`, `bestseller`, `carousel`, `category`, `custom`, `featured`, `html`, `live_search`, `ocfilter`, `slideshow`. Тема `SplitPlus` и `default` тоже зарегистрированы как расширения `theme`.

### Кастомные контроллеры, которые правим чаще всего

- `public/catalog/controller/common/header.php` — меню ctmenu, счётчики, `send_form()`
- `public/catalog/controller/common/footer.php` — категории подвала, ctmenu `id = 2`, контакты
- `public/catalog/controller/common/menu.php` — дерево каталога на 3 уровня
- `public/catalog/controller/extension/module/category.php` — картинки плиток на главной
- `public/catalog/controller/product/category.php` — дополнительные фото карточки в списке
- `public/catalog/controller/product/product.php` — проверка категории в URL, вкладка доставки из статьи 10

## Журнал изменений

Сюда дописывается запись после каждой сессии правок: дата, суть, список файлов.

| Дата | Суть | Файлы |
| --- | --- | --- |
| 2026-11-15 | Создан справочник проекта. Код витрины не менялся | `PROJECT_MAP.md` |
| 2026-11-15 | Подготовка к GitHub: `.gitignore`, шаблоны конфигов без доступов к БД. Рабочие `config.php` и кэш в репозиторий не входят | `.gitignore`, `public/config-dist.php`, `public/admin/config-dist.php`, `PROJECT_MAP.md` |
| 2026-11-16 | Задана целевая структура страниц и дизайн-система витрины. Код темы не менялся | `SITE_ARCHITECTURE.md`, `DESIGN_SYSTEM.md`, `.cursorrules`, `PROJECT_MAP.md` |
| 2026-11-16 | Собран изолированный макет главной, шапки, подвала и карточки товара. Тема SplitPlus не менялась | `_mockup/index.html`, `_mockup/css/tokens.css`, `_mockup/css/components.css`, `_mockup/css/home.css`, `_mockup/js/mockup.js`, `.gitignore`, `PROJECT_MAP.md` |
| 2026-11-16 | Собран макет страницы категории: фильтр в логике OCFilter, чипы площади, сетка/список, пустая выдача. Тема SplitPlus не менялась | `_mockup/category.html`, `_mockup/css/category.css`, `_mockup/js/category.js`, `PROJECT_MAP.md` |
| 2026-11-16 | Собран макет карточки товара: галерея, покупка с монтажом, вкладки, похожие модели, липкая панель. Тема SplitPlus не менялась | `_mockup/product.html`, `_mockup/css/product.css`, `_mockup/js/product.js`, `PROJECT_MAP.md` |
| 2026-11-16 | Собраны макеты подбора по площади, услуг и монтажа на общих стилях. Тема SplitPlus не менялась | `_mockup/quiz.html`, `_mockup/services.html`, `_mockup/installation.html`, `_mockup/css/pages.css`, `_mockup/js/pages.js`, `_mockup/index.html`, `_mockup/category.html`, `_mockup/product.html`, `PROJECT_MAP.md` |
| 2026-11-16 | Собран макет корзины и одностраничного оформления под модуль `custom`: монтаж в строке, итоги, пустая корзина, согласие 152-ФЗ. Иконка корзины в макете ведёт на `cart.html`. Тема SplitPlus не менялась | `_mockup/cart.html`, `_mockup/checkout.html`, `_mockup/css/checkout.css`, `_mockup/js/cart.js`, `_mockup/js/checkout.js`, `_mockup/index.html`, `_mockup/category.html`, `_mockup/product.html`, `PROJECT_MAP.md` |
| 2026-11-16 | Собраны макеты работ, о компании, контактов, гарантии, акций и вопрос-ответа на общем `info.css`. Шапка и подвал макета ведут на эти страницы. Тема SplitPlus не менялась | `_mockup/works.html`, `_mockup/about.html`, `_mockup/contacts.html`, `_mockup/warranty.html`, `_mockup/specials.html`, `_mockup/faq.html`, `_mockup/css/info.css`, `_mockup/js/info.js`, `_mockup/index.html`, `_mockup/category.html`, `_mockup/product.html`, `_mockup/quiz.html`, `_mockup/services.html`, `_mockup/installation.html`, `_mockup/cart.html`, `_mockup/checkout.html`, `PROJECT_MAP.md` |
| 2026-11-17 | Макет связан в кликабельный прототип: единые шапка и подвал, карточки на `product.html`, корзина и оформление, попап «Заявка принята», панель «Навигация по макету». Отдельной страницы доставки нет — пункт ведёт на `faq.html#delivery`. Тема SplitPlus не менялась | `_mockup/*.html`, `_mockup/css/components.css`, `_mockup/css/home.css`, `_mockup/js/mockup.js`, `_mockup/js/cart.js`, `_mockup/js/product.js`, `_mockup/js/checkout.js`, `PROJECT_MAP.md` |
| 2026-12-09 | Добавлены страницы сравнения и избранного. Сравнение: таблица 4 моделей, sticky-карточки, переключатель «Только различия», кнопка очистки, пустое состояние. Характеристики по SITE_ARCHITECTURE: площадь, тип компрессора, шум, охлаждение, обогрев, энергоэффективность, Wi-Fi, цены, итого. Избранное: сетка карточек с анимированным удалением по сердечку, счётчик, кнопка «Очистить», пустое состояние с переходами в каталог и подбор. Во всех 14 старых HTML обновлены ссылки: иконка «Сравнение» → `compare.html`, «Избранное» → `wishlist.html`. Панель навигации по макету дополнена 4 пунктами (Сравнение, Пустое сравнение, Избранное, Пустое избранное). Тема SplitPlus не менялась | `_mockup/compare.html`, `_mockup/css/compare.css`, `_mockup/js/compare.js`, `_mockup/wishlist.html`, `_mockup/js/wishlist.js`, `_mockup/*.html` (все 16), `PROJECT_MAP.md` |
| 2026-12-17 | В попапе «Заявка принята» зелёная галочка: круг проявляется, обводка и штрих дорисовываются. Анимация повторяется при каждой успешной заявке. Тема SplitPlus не менялась | `_mockup/css/components.css`, `_mockup/js/mockup.js`, `_mockup/*.html`, `PROJECT_MAP.md` |
| 2026-12-17 | Затемнение попапа и других полноэкранных шторок закрывает и место под полосу прокрутки, белой полосы справа больше нет. Тема SplitPlus не менялась | `_mockup/css/components.css`, `PROJECT_MAP.md` |
| 2026-12-17 | Аватар «ИП» в блоке «Вопрос эксперту» на карточке больше не сжимается в овал: круг фиксированного размера. Тема SplitPlus не менялась | `_mockup/css/product.css`, `PROJECT_MAP.md` |
| 2026-12-17 | При открытом попапе нет белой полосы справа: место скроллбара компенсируется `padding-right` на `body`, затемнение покрывает всё окно. Тема SplitPlus не менялась | `_mockup/css/components.css`, `_mockup/js/mockup.js`, `PROJECT_MAP.md` |
| 2026-12-17 | В попапе «Заявка принята» галочка успеха рисуется после открытия окна: круг, затем штрих. При `prefers-reduced-motion` галочка сразу в конечном виде. Тема SplitPlus не менялась | `_mockup/js/mockup.js`, `_mockup/css/components.css`, `PROJECT_MAP.md` |
| 2026-12-17 | Курсор `pointer` при наведении на чекбокс и на подпись, в которой он стоит. Неактивный чекбокс остаётся со стрелкой. Тема SplitPlus не менялась | `_mockup/css/components.css`, `PROJECT_MAP.md` |
| 2026-12-17 | Сквозной CTA с баннером заказчика перед подвалом на всех страницах макета. Слева кадр `img/cta-banner.png`, справа форма консультации и подбора. На главной в первом экране добавлен баннер-ссылка на эту форму, нижний повтор заявки заменён тем же блоком. Файла `info-pages.html` в макете нет: блок стоит на `about`, `works`, `contacts`, `faq`, `warranty`, `specials` и остальных страницах, включая `checkout`. Тема SplitPlus не менялась | `_mockup/img/cta-banner.png`, `_mockup/css/components.css`, `_mockup/css/home.css`, `_mockup/*.html`, `PROJECT_MAP.md` |
| 2026-12-17 | На ширине смартфона скрыто десктопное мегаменю каталога: четыре колонки не сжимались и растягивали страницу вправо, из-за этого появлялась горизонтальная прокрутка. Тема SplitPlus не менялась | `_mockup/css/components.css`, `PROJECT_MAP.md` |
| 2026-12-17 | Появление блоков при доскролле удлинено до 0,5 с и сдвига 16 px, чтобы движение успевало прочитаться. Тема SplitPlus не менялась | `_mockup/css/tokens.css`, `_mockup/css/components.css`, `DESIGN_SYSTEM.md`, `PROJECT_MAP.md` |
| 2026-12-17 | Блоки макета коротко проявляются при доскролле: 8 px и прозрачность за 0,18 с, один раз. Первый экран, фильтр, сетка и форма заказа, если уже видны, не прячутся. При `prefers-reduced-motion` анимации нет. Тема SplitPlus не менялась | `_mockup/js/mockup.js`, `_mockup/css/components.css`, `DESIGN_SYSTEM.md`, `PROJECT_MAP.md` |
| 2026-12-17 | Полоса доверия на главной: при появлении в зоне видимости цифры быстро меняются от небольших до итоговых (12 лет, 4 800, 36 мес., 20 брендов). Ширина строки зафиксирована по итогу. При `prefers-reduced-motion` сразу итог. Структура сквозного CTA `#cta` записана в дизайн-систему. Тема SplitPlus не менялась | `_mockup/js/mockup.js`, `_mockup/css/home.css`, `DESIGN_SYSTEM.md`, `PROJECT_MAP.md` |
| 2026-12-09 | Микроанимации и плавные переходы для всего макета. Добавлены токены движения в `tokens.css` (`--ease-out`, `--t-fast/base/slow`, `--shadow-card-hover`, `--focus-glow`). Кнопки и чипы: плавный ховер + тактильный `scale(0.98)` на `:active`. Карточки: подъём `translateY(-3px)` и усиленная тень при наведении, кроссфейд фото вместо `display` переключения. Поля: мягкое свечение при фокусе. Мегаменю, попап, тост, город: `opacity`+`visibility`+`transform` вместо `display:none/block`. Аккордеоны FAQ: `max-height`+`opacity`. Drawer: `--t-base` вместо хардкода. `prefers-reduced-motion: reduce` отключает трансформации. Правила зафиксированы в `DESIGN_SYSTEM.md` (раздел «Движение и микроанимации»). Тема SplitPlus не менялась | `_mockup/css/tokens.css`, `_mockup/css/components.css`, `_mockup/css/home.css`, `_mockup/css/category.css`, `_mockup/css/product.css`, `_mockup/css/pages.css`, `_mockup/css/checkout.css`, `_mockup/css/info.css`, `_mockup/css/compare.css`, `DESIGN_SYSTEM.md`, `PROJECT_MAP.md` |
| 2026-12-17 | В макет добавлен раздел «Блог»: пункт в верхней полосе шапки сразу после «Контакты», в колонке «Информация» подвала, в мобильном меню и в панели навигации по макету. Список статей с рубриками, сеткой и пагинацией; статья с оглавлением, таблицей инвертор/on/off, карточками моделей, формой подбора и блоком «Читайте также». Маршруты записаны в архитектуру. Тема SplitPlus не менялась | `_mockup/blog.html`, `_mockup/article.html`, `_mockup/css/blog.css`, `_mockup/js/blog.js`, `_mockup/css/components.css`, `_mockup/*.html`, `SITE_ARCHITECTURE.md`, `PROJECT_MAP.md` |
| 2026-12-17 | В макете серые заглушки фото заменены тематическими SVG. Карточки кондиционеров: внутренний блок фронтом, в ракурсе 3/4 и сбоку, шильдик бренда и мощности. Плитки категорий на главной: настенные, мульти-сплит, кассетные, канальные, вентиляция, монтаж — схема в интерьере и крупное название. «Наши работы», монтаж и «О компании»: иллюстрации объектов с плашками «тип, площадь • модель» и макеты сертификатов дилера. Спрайт в `_mockup/img/art.svg`, в HTML он встроен скрытым блоком, чтобы картинки открывались вместе со страницей. Тема SplitPlus не менялась | `_mockup/img/art.svg`, `_mockup/*.html`, `_mockup/css/components.css`, `_mockup/css/home.css`, `_mockup/css/product.css`, `_mockup/css/info.css`, `_mockup/css/pages.css`, `_mockup/css/checkout.css`, `_mockup/css/compare.css`, `PROJECT_MAP.md` |
