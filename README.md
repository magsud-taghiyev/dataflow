# DataFlow · Intelligent Excel Generator

DataFlow is a portfolio project by Tagiyev Dev, built with AI assistance. It turns text and documents into editable tables and exports Excel workbooks. The app runs in a browser and supports English, Russian, and Azerbaijani.

## Run and connect

Install Python 3.12, run the [shared Windows commands](#windows) in the project folder, and open http://127.0.0.1:8501. After setup, you can also launch the app with `Start DataFlow.cmd`.

To use a phone or another computer on the same trusted Wi-Fi network, run `Start DataFlow Network.cmd` and open the host computer's IPv4 address on port 8502. The host must stay on. The network launcher disables the external AI API. Access from other networks requires a separate deployment. [Streamlit deployment guide](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app)

## Import, review, and export

1. Paste text, open a built-in example, or upload TXT, CSV, JSON, XLSX, DOCX, or a PDF with a text layer.
2. Review missing values and duplicates, edit values, reorder columns, or confirm a merge of sources.
3. Confirm the table, choose an Excel theme, and download an XLSX. DataFlow adds a summary and charts when enabled and suitable for the data.

Use the arrow at the upper left to open the sidebar. The language buttons change the interface and preserve the current table. Source headings and exported values keep their original language. Some technical messages may appear in Russian or English.

## AI and limitations

Local mode handles tables and supported text patterns without an API key. For free-form text, you can configure an [optional AI provider](#configuration). DataFlow asks for consent before sending the selected source.

PDF scans require a text version. XLSX import reads the first suitable visible sheet. DOCX import reads the first suitable table or the document paragraphs. Totals across mixed currencies are omitted. Download your Excel file before reloading the browser to keep your work. See the [shared limits](#limits).

## Demo and tests

Open the **Purchasing** sample to see three items totaling 26,800 AZN. Change the laptop quantity from 15 to 16, confirm the table, and verify the new total of 28,000 AZN. The [examples](examples/) folder contains six synthetic datasets and three ready-made workbooks. See the [test report](TEST_REPORT.md) and the [portfolio case](PORTFOLIO_CASE.md).

<a id="windows"></a>

## Windows setup

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
```

Run the tests with:

```powershell
.\.venv\Scripts\python.exe -m pytest -q
```

<a id="configuration"></a>

## Optional AI configuration

Copy `.env.example` to `.env` and set the following values.

| Setting | Value |
| --- | --- |
| `DATAFLOW_API_KEY` | Provider API key |
| `DATAFLOW_MODEL` | Model identifier |
| `DATAFLOW_API_BASE` | HTTPS API base URL |

The provider must support Chat Completions at `/chat/completions` and JSON responses with `response_format: {"type":"json_object"}`. Keep `.env` out of version control.

## Limits

| Input or output | Limit |
| --- | ---: |
| Uploaded file | 10 MB |
| Local text | 500,000 characters |
| PDF | 100 pages |
| Table | 20,000 rows × 128 columns |
| AI input | 30,000 characters |
| AI output | 1,000 records |
