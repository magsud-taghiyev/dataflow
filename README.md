# DataFlow · Intelligent Excel Generator

[English](#english) · [Русский](#russian) · [Azərbaycanca](#azerbaijani)

<a id="english"></a>

## English

DataFlow is a portfolio project by Tagiyev Dev, built with AI assistance. It turns text and documents into editable tables and exports Excel workbooks. The app runs in a browser and supports English, Russian, and Azerbaijani.

### Run and connect

Install Python 3.12, run the [shared Windows commands](#windows) in the project folder, and open http://127.0.0.1:8501. After setup, you can also launch the app with `Start DataFlow.cmd`.

To use a phone or another computer on the same trusted Wi-Fi network, run `Start DataFlow Network.cmd` and open the host computer's IPv4 address on port 8502. The host must stay on. The network launcher disables the external AI API. Access from other networks requires a separate deployment. [Streamlit deployment guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app)

### Import, review, and export

1. Paste text, open a built-in example, or upload TXT, CSV, JSON, XLSX, DOCX, or a PDF with a text layer.
2. Review missing values and duplicates, edit values, reorder columns, or confirm a merge of sources.
3. Confirm the table, choose an Excel theme, and download an XLSX. DataFlow adds a summary and charts when enabled and suitable for the data.

Use the arrow at the upper left to open the sidebar. The language buttons change the interface and preserve the current table. Source headings and exported values keep their original language. Some technical messages may appear in Russian or English.

### AI and limitations

Local mode handles tables and supported text patterns without an API key. For free-form text, you can configure an [optional AI provider](#configuration). DataFlow asks for consent before sending the selected source.

PDF scans require a text version. XLSX import reads the first suitable visible sheet. DOCX import reads the first suitable table or the document paragraphs. Totals across mixed currencies are omitted. Download your Excel file before reloading the browser to keep your work. See the [shared limits](#limits).

### Demo and tests

Open the **Purchasing** sample to see three items totaling 26,800 AZN. Change the laptop quantity from 15 to 16, confirm the table, and verify the new total of 28,000 AZN. The [examples](examples/) folder contains six synthetic datasets and three ready-made workbooks. See the [test report](TEST_REPORT.md) and the [portfolio case](PORTFOLIO_CASE.md).

<a id="russian"></a>

## Русский

DataFlow — портфолио-проект Tagiyev Dev, созданный с помощью ИИ. Он превращает текст и документы в редактируемые таблицы и выгружает книги Excel. Приложение работает в браузере и поддерживает русский, английский и азербайджанский языки.

### Запуск и подключение

Установите Python 3.12, выполните [общие команды для Windows](#windows) в папке проекта и откройте http://127.0.0.1:8501. После настройки приложение можно запускать через `Start DataFlow.cmd`.

Для доступа с телефона или другого компьютера в той же доверенной сети Wi-Fi запустите `Start DataFlow Network.cmd` и откройте IPv4-адрес компьютера с портом 8502. Компьютер должен оставаться включённым. Сетевой запуск отключает внешний ИИ API. Для доступа из других сетей требуется отдельное развёртывание. [Инструкция по развёртыванию Streamlit](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app)

### Импорт, проверка и выгрузка

1. Вставьте текст, откройте встроенный пример или загрузите TXT, CSV, JSON, XLSX, DOCX либо PDF с текстовым слоем.
2. Проверьте пропуски и дубликаты, отредактируйте значения, измените порядок столбцов или подтвердите объединение источников.
3. Подтвердите таблицу, выберите оформление Excel и скачайте XLSX. DataFlow добавляет сводку и диаграммы, если они включены и подходят для данных.

Стрелка слева вверху открывает боковое меню. Кнопки выбора языка меняют интерфейс и сохраняют текущую таблицу. Заголовки источников и выгруженные значения остаются на исходном языке. Некоторые технические сообщения могут отображаться на русском или английском.

### ИИ и ограничения

Локальный режим обрабатывает таблицы и поддерживаемые шаблоны текста без API-ключа. Для произвольного текста можно настроить [внешнего ИИ-провайдера](#configuration). DataFlow запрашивает согласие перед отправкой выбранного источника.

Для сканов PDF потребуется текстовая версия. При импорте XLSX читается первый подходящий видимый лист. При импорте DOCX читается первая подходящая таблица или абзацы документа. Общий итог по разным валютам пропускается. Скачайте книгу Excel перед обновлением страницы, чтобы сохранить работу. См. [общие лимиты](#limits).

### Демонстрация и тесты

Откройте пример **Закупки**. В нём три позиции на 26 800 AZN. Измените количество ноутбуков с 15 до 16, подтвердите таблицу и проверьте новый итог 28 000 AZN. В папке [examples](examples/) находятся шесть синтетических наборов данных и три готовые книги. См. [отчёт о тестах](TEST_REPORT.md) и [кейс для портфолио](PORTFOLIO_CASE.md).

<a id="azerbaijani"></a>

## Azərbaycanca

DataFlow Tagiyev Dev tərəfindən süni intellektin köməyi ilə hazırlanmış portfel layihəsidir. Tətbiq mətn və sənədləri redaktə oluna bilən cədvəllərə çevirir və Excel kitablarını ixrac edir. Tətbiq brauzerdə işləyir və Azərbaycan, ingilis və rus dillərini dəstəkləyir.

### İşə salma və qoşulma

Python 3.12 quraşdırın, layihə qovluğunda [Windows üçün ümumi əmrləri](#windows) icra edin və http://127.0.0.1:8501 ünvanını açın. Quraşdırmadan sonra tətbiqi `Start DataFlow.cmd` faylı ilə də işə sala bilərsiniz.

Eyni etibarlı Wi-Fi şəbəkəsində telefondan və ya başqa kompüterdən istifadə etmək üçün `Start DataFlow Network.cmd` faylını işə salın və əsas kompüterin IPv4 ünvanını 8502 portu ilə açın. Əsas kompüter açıq qalmalıdır. Şəbəkə rejimində xarici süni intellekt API-si söndürülür. Digər şəbəkələrdən giriş üçün tətbiqi ayrıca yerləşdirmək lazımdır. [Streamlit yerləşdirmə təlimatı](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app)

### İdxal, yoxlama və ixrac

1. Mətn yapışdırın, hazır nümunə açın və ya TXT, CSV, JSON, XLSX, DOCX, yaxud mətn qatı olan PDF faylı yükləyin.
2. Boş və təkrarlanan dəyərləri yoxlayın, dəyərləri redaktə edin, sütunların sırasını dəyişin və ya mənbələrin birləşdirilməsini təsdiqləyin.
3. Cədvəli təsdiqləyin, Excel tərtibatını seçin və XLSX faylını endirin. Aktiv edildikdə və məlumatlara uyğun olduqda DataFlow yekun cədvəli və diaqramları əlavə edir.

Sol yuxarı küncdəki ox yan menyunu açır. Dil düymələri interfeysi dəyişir və cari cədvəli saxlayır. Mənbə başlıqları və ixrac olunan dəyərlər ilkin dilində qalır. Bəzi texniki bildirişlər rus və ya ingilis dilində görünə bilər.

### Süni intellekt və məhdudiyyətlər

Lokal rejim cədvəlləri və dəstəklənən mətn şablonlarını API açarı olmadan emal edir. Sərbəst mətni emal etmək üçün [xarici süni intellekt provayderini](#configuration) sazlamaq olar. DataFlow seçilmiş mənbəni göndərməzdən əvvəl razılıq istəyir.

Skan edilmiş PDF faylları üçün mətn versiyası tələb olunur. XLSX idxalı uyğun ilk görünən vərəqi oxuyur. DOCX idxalı uyğun ilk cədvəli və ya sənədin abzaslarını oxuyur. Müxtəlif valyutalar üzrə ortaq yekun hesablanmır. İşinizi saxlamaq üçün brauzer səhifəsini yeniləməzdən əvvəl Excel kitabını endirin. [Ümumi limitlərə](#limits) baxın.

### Nümayiş və testlər

**Satınalma** nümunəsini açın. Üç mövqenin ümumi məbləği 26 800 AZN-dir. Noutbukların sayını 15-dən 16-ya dəyişin, cədvəli təsdiqləyin və yekunun 28 000 AZN olduğunu yoxlayın. [examples](examples/) qovluğunda altı sintetik məlumat dəsti və üç hazır Excel kitabı var. [Test hesabatına](TEST_REPORT.md) və [portfel təsvirinə](PORTFOLIO_CASE.md) baxın.

<a id="windows"></a>

## Windows · Python 3.12

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
```

**Tests / Тесты / Testlər**

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

<a id="configuration"></a>

## AI configuration / Настройка ИИ / Süni intellektin sazlanması

Copy / Скопируйте / Kopyalayın `.env.example` → `.env`.

| Setting / Параметр / Parametr | Value / Значение / Dəyər |
| --- | --- |
| `DATAFLOW_API_KEY` | Provider key / Ключ провайдера / Provayder açarı |
| `DATAFLOW_MODEL` | Model identifier / Идентификатор модели / Modelin identifikatoru |
| `DATAFLOW_API_BASE` | HTTPS API base / Базовый адрес API по HTTPS / API-nin HTTPS əsas ünvanı |

Chat Completions · `/chat/completions` · `response_format: {"type":"json_object"}`

<a id="limits"></a>

## Limits / Лимиты / Limitlər

| Input / Входные данные / Giriş məlumatları | Limit / Лимит / Limit |
| --- | ---: |
| File / Файл / Fayl | 10 MB |
| Local text / Локальный текст / Lokal mətn | 500 000 characters / символов / simvol |
| PDF | 100 pages / страниц / səhifə |
| Table / Таблица / Cədvəl | 20 000 × 128 |
| AI text / Текст для ИИ / Süni intellekt üçün mətn | 30 000 characters / символов / simvol |
| AI output / Результат ИИ / Süni intellektin nəticəsi | 1 000 records / записей / qeyd |


