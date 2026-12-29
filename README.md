Capstone 3: South Region Sales
This Power BI report analyzes EmporiUm in-store and online sales in Florida, South Carolina, and Texas from 2022 through 2025.

(Files)
- Davis_capstone3.pbix: two-page Power BI report
- Capstone3_Sample_Sales.xlsx: supplied sales and product data
- book list.txt: supplied general-audience book titles and authors
Report and preparation
The Sales overview page shows monthly trends, product-category sales, and each state's share. The General books page ranks the top 10 matched general-audience titles by sales, with authors.

In Power Query, online sales are filtered by ship-to state. Store sales are joined to South-region store locations. The sources are appended and related to Products by product number.
Book authors are matched to product names, with title variants normalized. The book ranking uses matched titles in Books (General), excluding textbooks.
Refresh and validation
The report's source paths currently point to the original files in Downloads. To refresh on another computer, use Power BI Data source settings to point to the workbook and book list in this folder.
Regional sales totals have not been independently reconciled against the source.

Video recording: pending.
