<div align="center">

<img src="assets/icon.svg" width="72" alt="remorvi" />

# remorvi

**С remorvi ИИ-контент не теряет охваты**

Соцсети режут охваты ИИ-контенту. remorvi возвращает твоим постам просмотры

<a href="https://t.me/remorvibot?start=site_github_ru"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/remorvi-loop-dark.webp"><img src="assets/remorvi-loop.webp" width="720" alt="ИИ-фото проходит через кольцо remorvi, теряет метку AI и выходит в ленту с 41,1 тыс. лайков" /></picture></a>

<sub>Убирает метку «Создано ИИ» и чистит метаданные ИИ-фото и видео. remorvi удаляет C2PA / Content Credentials, EXIF, IPTC и XMP и ставит данные реальной камеры телефона до публикации в Instagram, TikTok или YouTube</sub>

**[Попробовать бесплатно](https://t.me/remorvibot?start=site_github_ru)** · [remorvi.com](https://remorvi.com/ru/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru) · [English](README.md)

<!-- снимок соцпруфа 18.12.2026, формула бота (база + живые), app/services/social_proof.py -->
**9&#8239;700+** человек обработали **68&#8239;256** файлов через remorvi

</div>

> [!IMPORTANT]
> С 2 декабря Instagram режет рекомендации ИИ-контенту без метки. [Что изменилось и как сохранить охваты](https://remorvi.com/ru/blog/instagram-ai-rules-december-2026/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=instagram-ai-rules-december-2026)

## Коротко в слайдах

<div align="center">
<a href="assets/slides/ru/slide-01.jpg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/slides/ru/slide-01-dark.jpg"><img src="assets/slides/ru/slide-01.jpg" width="19%" alt="Фото уже всё рассказывает: камера, время, локация" /></picture></a>
<a href="assets/slides/ru/slide-02.jpg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/slides/ru/slide-02-dark.jpg"><img src="assets/slides/ru/slide-02.jpg" width="19%" alt="Данные камеры на твоём файле" /></picture></a>
<a href="assets/slides/ru/slide-03.jpg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/slides/ru/slide-03-dark.jpg"><img src="assets/slides/ru/slide-03.jpg" width="19%" alt="Метка ушла, охват ожил" /></picture></a>
<a href="assets/slides/ru/slide-04.jpg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/slides/ru/slide-04-dark.jpg"><img src="assets/slides/ru/slide-04.jpg" width="19%" alt="Профиль камеры за минуту" /></picture></a>
<a href="assets/slides/ru/slide-05.jpg"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/slides/ru/slide-05-dark.jpg"><img src="assets/slides/ru/slide-05.jpg" width="19%" alt="Ray-Ban Meta уже в профилях" /></picture></a>
</div>

<div align="center"><sub>Нажми на слайд, чтобы открыть его целиком</sub></div>

## Как это работает

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gh-privacy-flow-dark.jpg">
  <img src="assets/gh-privacy-flow.jpg" width="760" alt="Файл проходит через кольцо remorvi и возвращается чистым" />
</picture>
</div>

1. **Выбери телефон.** Один снимок с твоего телефона или готовый профиль – и весь контент выглядит снятым на него
2. **Загрузи фото или видео.** remorvi обработает их в исходном качестве
3. **Забирай и публикуй.** Готовый файл без потерь качества и с охватами, как у снятого на телефон

## Что говорят креаторы

> «Раньше на таком контенте постоянно ловил плашку. После обработки в Remorvi уже второе видео выходит без метки. По охватам пока ещё смотрю, но уже сам факт, что плашка больше не вылезает, очень радует.»
> – **Спокойный кот**

> «Залил фото в Instagram, хотя сам сижу с мобильного интернета Украины. В посте поставил гео США, потому что в боте выбрал Флориду, и Instagram нормально это считал – даже показал, что до локации около 0,5 км. Выглядит очень реалистично.»
> – **Находчивый лис**

> «Залил так 9 видосов подряд – гео видите на скринах. Хорошо помогло в настройке гео на двух разных аккаунтах: на новом с первого видоса аудитория пошла на Америку и Корею.»
> – **Шаловливый пёс**

<details>
<summary><b>Посмотреть скрины их аудитории</b></summary>
<br>
<div align="center">
<a href="assets/gh-audience-geo-grid.jpg"><img src="assets/gh-audience-geo-grid.jpg" width="760" alt="Девять скринов аудитории из отзывов: США и Южная Корея выходят в топ гео" /></a>
</div>
</details>

## Что соцсети находят в файле

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/gh-detect-clean-dark.jpg">
  <img src="assets/gh-detect-clean.jpg" width="760" alt="До и после: метка AI слетает, сама фотография не меняется" />
</picture>
</div>

<details>
<summary><b>Открыть таблицу: что читают Instagram, Threads, TikTok, YouTube и X</b></summary>
<br>

| След в файле | Instagram | Threads | TikTok | YouTube | X |
|---|:---:|:---:|:---:|:---:|:---:|
| **Скрытая подпись нейросети**<br><sub>файл сам сообщает, что сделан ИИ</sub> | 🔴 | 🔴 | 🔴 | 🔴 | 🟡 |
| **Ярлык «создано ИИ»**<br><sub>оставляют нейронки и фоторедакторы</sub> | 🔴 | 🔴 | 🔴 | 🟡 | 🟡 |
| **Имя нейросети в свойствах**<br><sub>Midjourney, Sora, Gemini/Nano Banana, GPT, Kling, Seedance…</sub> | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 |
| **Гео и серийник исходного файла**<br><sub>остаются после фоторедакторов</sub> | 🟢 | 🟢 | 🟢 | 🟢 | 🟢 |
| **Файл совсем без данных камеры**<br><sub>так выглядят файлы после онлайн-чистилок и скриншоты</sub> | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 |
| **Файл после remorvi**<br><sub>данные реальной камеры, следов не остаётся</sub> | ✅ | ✅ | ✅ | ✅ | ✅ |

<sub>🔴 несъёмная метка «Создано ИИ», её видят все</sub><br>
<sub>🟡 могут пометить как ИИ или срезать охваты</sub><br>
<sub>🟢 метку за это не повесят, но соцсеть прочитает и запомнит эти данные</sub><br>
<sub>✅ после remorvi файл выглядит как живая съёмка на телефон</sub>

</details>

## №1 для ИИ-креаторов

Соцсети режут охваты контенту из нейросети и вешают AI-лейбл. remorvi делает так, чтобы твои фото и видео выглядели снятыми на телефон и собирали просмотры

<table>
<tr><td><b>Охваты на месте</b></td><td>пост из нейросети показывают так же широко, как снятый на телефон</td></tr>
<tr><td><b>Просмотры не падают</b></td><td>лента не прячет твои ролики и не режет показы</td></tr>
<tr><td><b>Выход из тени</b></td><td>новые посты снова уходят в рекомендации</td></tr>
<tr><td><b>Гарантия качества</b></td><td>файл не пережимается, фото и видео остаются в исходном качестве, по несколько за раз</td></tr>
</table>

**Твои файлы остаются твоими.** remorvi получает файл, только когда ты сам его загрузишь

<details>
<summary><b>Что внутри</b></summary>
<br>

<table>
<tr><td><b>Данные реальной камеры</b></td><td>модель телефона и 200+ параметров с твоего устройства или из 30+ профилей – iPhone, Samsung, Ray-Ban Meta</td></tr>
<tr><td><b>Ни следа нейросети</b></td><td>ИИ-метки и подозрительные метаданные убраны</td></tr>
<tr><td><b>Фото и видео</b></td><td>в исходном качестве, без пережатия</td></tr>
<tr><td><b>Любая локация и время</b></td><td>контент будто снят там, где захочешь</td></tr>
<tr><td><b>Альбомы за раз</b></td><td>отправь альбом и забери всю пачку одним ZIP</td></tr>
</table>

</details>

## Разборы

- [Instagram режет охваты ИИ-контенту: что изменилось 2 декабря](https://remorvi.com/ru/blog/instagram-ai-rules-december-2026/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=instagram-ai-rules-december-2026)
- [Instagram пишет «нельзя рекомендовать»: как вернуть охваты](https://remorvi.com/ru/blog/instagram-cant-be-recommended-ai/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=instagram-cant-be-recommended-ai)
- [Почему Instagram пометил фото как ИИ и как вернуть охваты в 2026](https://remorvi.com/ru/blog/why-instagram-labeled-photo-ai/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=why-instagram-labeled-photo-ai)
- [Правила ИИ-меток в Instagram, TikTok, YouTube и X: таблица 2026](https://remorvi.com/ru/blog/ai-label-rules-instagram-tiktok-youtube/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=ai-label-rules-instagram-tiktok-youtube)
- [Метка ИИ на видео: что Sora, Veo, Kling и Runway пишут в файл](https://remorvi.com/ru/blog/ai-video-what-is-inside-the-file/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=ai-video-what-is-inside-the-file)
- [Почему после Nano Banana 3 у настоящего фото появилась метка ИИ](https://remorvi.com/ru/blog/nano-banana-3-photo-ai-label/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=nano-banana-3-photo-ai-label)

Сравнения: [remorvi или StripShot](https://remorvi.com/ru/blog/remorvi-vs-stripshot/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=remorvi-vs-stripshot) · [remorvi или DeleteFootprints.ai](https://remorvi.com/ru/blog/remorvi-vs-deletefootprints/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=remorvi-vs-deletefootprints) · [все статьи](https://remorvi.com/ru/blog/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru&utm_content=blog)

## Вопросы

<details>
<summary><b>Уберёт ли remorvi метку «Создано ИИ»?</b></summary>
<br>
Да, для этого remorvi и создан. Он убирает скрытые следы нейросетей и редакторов, по которым Instagram, TikTok и YouTube вешают метку. Пост выходит чистым, картинка не портится
</details>

<details>
<summary><b>Вернутся ли просмотры?</b></summary>
<br>
remorvi убирает то, из-за чего соцсети режут охваты ИИ-контенту. Пост показывают так же широко, как снятый на телефон, и он снова уходит в рекомендации
</details>

<details>
<summary><b>Что такое профиль устройства?</b></summary>
<br>
Телефон, на который выглядит снятым весь твой контент. Сделай один снимок своим телефоном или выбери готовый профиль – remorvi применит его ко всем фото и видео дальше
</details>

<details>
<summary><b>Какие метаданные читает и убирает remorvi?</b></summary>
<br>
Манифесты C2PA / Content Credentials, поле IPTC DigitalSourceType, XMP-теги происхождения, имя нейросети в EXIF (Software, UserComment), параметры Stable Diffusion в PNG, а также гео и серийник, оставшиеся после фоторедакторов
</details>

<details>
<summary><b>Как загружать файлы?</b></summary>
<br>
Отправляй файлом, а не сжатым фото – remorvi вернёт контент в исходном качестве, без пережатия
</details>

<details>
<summary><b>Как попробовать бесплатно?</b></summary>
<br>
Жми <a href="https://t.me/remorvibot?start=site_github_ru">«Попробовать бесплатно»</a>, выбери телефон и отправь фото. Первые файлы обработаем бесплатно
</details>

Другие вопросы и ответы – в [обсуждениях](../../discussions), разборы – на [remorvi.com](https://remorvi.com/ru/?utm_source=github&utm_medium=readme&utm_campaign=showcase_ru)

## Что нового

**Декабрь 2026.** Альбом – одна пачка, и вся пачка возвращается одним ZIP. Все обновления – в [релизах](../../releases)

<div align="center">

### Аналогов нет. Есть remorvi

Единственный сервис, после которого ИИ-контент не теряет охваты в Instagram и TikTok. С гарантией качества

**[Попробовать бесплатно](https://t.me/remorvibot?start=site_github_ru)**

<sub>Первые файлы обработаем бесплатно</sub>

<sub><b>remorvi</b> · <a href="https://remorvi.com/ru/?utm_source=github&amp;utm_medium=readme&amp;utm_campaign=showcase_ru">remorvi.com</a></sub>

</div>
