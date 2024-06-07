Welcome to the Automate-NSE-Site wiki!

### Use Case Document

**Objective:**
Automate the process of downloading and analyzing stock reports based on specific days and conditions.

**Procedure:**
1. **Day Check:**
   - Verify if the current day is Monday, Wednesday, or Friday.
   - Proceed only if the day matches.

2. **Outlook Email Check:**
   - Open Outlook.
   - Check for an email received today with the subject “Stock exchange report”.
   - Download the report attached to the email.

3. **NSE India Data Download:**
   - Open Chrome and navigate to the NSE India website.
   - Go to Market Data > Market Watch > Equity & SME Market.
   - Download the stock report as a CSV file for NIFTY 200 stocks.

4. **Stock Comparison:**
   - Compare the stock names from the downloaded CSV with the report from the email.
   - Keep only the stocks present in both reports.

5. **Report Generation:**
   - Based on the %CHNG column:
     - Create two separate reports for stocks with positive change and stocks with negative change.
   - Sort both reports in descending order.
   - Calculate the average % change for both positive and negative stocks.

6. **File Management:**
   - Save the reports as “Nifty50_PositiveStocks” and “Nifty50_NegativeStocks”.
   - Create a folder with the current month and year in the format ‘May-2022’.
   - Create a subfolder for the current day inside the month folder.
   - Save both reports in the current day folder.

7. **Email Notification:**
   - Send an email with the details of the average % change for positive and negative stocks.
   - Attach both reports to the email.

This concise description outlines the steps to automate the process, suitable for a GitHub repository README.