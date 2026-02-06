# 📊 Research Trend Analyzer

A web-based tool to analyze research paper datasets and discover trends, keywords, and concept relationships.

## Features

- Drag-and-drop CSV upload
- Top keyword extraction
- Yearly publication trends
- Concept co-occurrence analysis
- Built-in sample data for demo

## 📋 CSV Format Requirements

Your CSV file **must** include these columns:

| Column | Required | Description |
|--------|----------|-------------|
| `Title` | ✅ Yes | The title of the research paper |
| `Year` | ✅ Yes | Publication year (e.g., 2023) |
| `Abstract` | ❌ Optional | Paper abstract (not analyzed yet) |

### Example CSV Structure

```csv
Title,Abstract,Year
"استخدام الذكاء الاصطناعي في الجامعات", "دراسة ميدانية...", 2023
"أثر الرقمنة على الإدارة العمومية", "تحليل لتجربة...", 2021
"الطاقات المتجددة في الصحراء", "دراسة جدوى...", 2022
```

### Important Notes

1. **Header Row**: First row must contain column names
2. **Encoding**: Use UTF-8 encoding (especially for Arabic text)
3. **Quotes**: Wrap text containing commas in double quotes
4. **Year Format**: Use 4-digit year numbers (2023, not 23)

### Creating from Excel

1. Open your Excel file
2. File → Save As
3. Choose "CSV UTF-8 (Comma delimited)"
4. Upload the `.csv` file to the analyzer

## Usage

1. Open `index.html` in any browser
2. Either:
   - Drag and drop your CSV file
   - Click to browse and select
   - Click "استخدم بيانات تجريبية" for demo
3. View results:
   - 📝 Top Keywords
   - 📈 Yearly Distribution
   - 🔗 Concept Connections

## Offline Usage

This is a fully client-side application. No server required.
All processing happens in your browser.

## License

MIT
