# DataFlow · Intelligent Excel Generator

[English](#english) · [Русский](#русский) · [Azərbaycanca](#azərbaycanca)

## English

DataFlow is a browser-based portfolio project built with AI assistance by Tagiyev Dev. It converts text and documents into editable tables and exports Excel workbooks with optional formulas, summaries, and charts.

- Import TXT, CSV, JSON, XLSX, DOCX, or PDFs with selectable text. You can also paste text or open a built-in sample.
- Review missing values and duplicates, edit the table, and confirm an export.
- Choose English, Russian, or Azerbaijani above the workspace. The arrow at the upper left opens the sidebar.

Run the Windows commands below from the project folder with Python 3.12, then open `http://127.0.0.1:8501`. Local processing works without an API key. Optional AI extraction requires a configured HTTPS provider and consent before each request.

## Русский

DataFlow — портфолио-проект Tagiyev Dev, созданный с помощью ИИ. Он превращает текст и документы в редактируемые таблицы и выгружает книги Excel с формулами, сводками и диаграммами.

- Вставьте текст, откройте пример или загрузите TXT, CSV, JSON, XLSX, DOCX либо PDF с текстовым слоем.
- Проверьте пропуски и дубликаты, отредактируйте таблицу и подтвердите выгрузку.
- Переключатель языка расположен над рабочей областью. Боковое меню открывается стрелкой слева вверху.

Выполните команды ниже в папке проекта с Python 3.12 и откройте `http://127.0.0.1:8501`. Для локальной обработки ключ API не нужен. Отправка данных настроенному ИИ-провайдеру требует подтверждения.

## Azərbaycanca

DataFlow Tagiyev Dev tərəfindən süni intellektin köməyi ilə hazırlanmış portfel layihəsidir. Tətbiq mətn və sənədləri redaktə oluna bilən cədvəllərə çevirir və onları düsturlar, yekunlar və diaqramlarla Excel kitabı kimi ixrac edir.

- Mətn yapışdırın, nümunə açın və ya TXT, CSV, JSON, XLSX, DOCX və mətn qatı olan PDF faylı yükləyin.
- Boş və təkrarlanan dəyərləri yoxlayın, cədvəli redaktə edin və ixracı təsdiqləyin.
- Dil seçimi iş sahəsinin yuxarısındadır. Yan menyu sol yuxarı küncdəki oxla açılır.

Python 3.12 ilə aşağıdakı əmrləri layihə qovluğunda icra edin və `http://127.0.0.1:8501` ünvanını açın. Lokal emal API açarı olmadan işləyir. Xarici provayderə mətn göndərmək üçün razılıq tələb olunur.

## Windows

~~~powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
~~~
