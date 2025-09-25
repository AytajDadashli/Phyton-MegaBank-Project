# Python ATM Transaction Analysis Project

Bu layihədə ATM əməliyyatlarını Python vasitəsilə analiz etmək məqsəd qoyulub.
Layihədə müxtəlif CSV faylları birləşdirərək statistik və vizual analizlər aparılmışdır. 
Məqsəd, müştərilər və ATM-lər üzrə əməliyyat nümunələrini anlamaq və vizuallaşdırmaqdır.

Layihə aşağıdakı addımları əhatə edir:

1. Tranzaksiya CSV fayllarının (`Texas.csv` və digər fayllar) birləşdirilməsi.
2. Dimensional cədvəllərin (`Dim_customers`, `Dim_transaction_type`, `Dim_atm_location`) əsas tranzaksiya datasetinə qoşulması.
3. Analizlər:
   - Məbləğlərin minimum, maksimum, orta və standart sapmasının hesablanması.
   - Hər bir tranzaksiyanın müddətini əks etdirən yeni sütunun yaradılması.
   - Pivot table-lar vasitəsilə ATM və tranzaksiya tipinə görə analiz.
   - Ən yüksək ümumi əməliyyat məbləği olan kart sahibinin müəyyənləşdirilməsi.
   - Qadın və kişilərin tranzaksiya məbləğləri arasında fərqin hipotez testi ilə araşdırılması.
   - Əməliyyatların `Location Name` üzrə qruplaşdırılması.
   - Tranzaksiya məbləğlərinin bar diaqramları və histogramlar ilə vizuallaşdırılması.
   - Tranzaksiya tipləri üzrə pie chart-ların yaradılması.
   - "No of ATMs" və "Transaction Amount" arasındakı əlaqənin səpələnmə qrafiki ilə göstərilməsi.
   - Null dəyərlərin yoxlanması və dublikatların silinməsi.
   - Outlier-lərin tapılması və analizi.

---

# Python ATM Transaction Analysis Project

This project aims to analyze ATM transactions using Python. 
Multiple CSV files are merged to perform statistical and visual analyses. 
The goal is to understand transaction patterns across customers and ATMs and to visualize key insights.

The project includes the following steps:

1. Merging transaction CSV files (`Texas.csv` and others).
2. Joining dimensional tables (`Dim_customers`, `Dim_transaction_type`, `Dim_atm_location`) with the main transaction dataset.
3. Analyses performed:
   - Calculating minimum, maximum, average, and standard deviation of transaction amounts.
   - Creating a new column representing the duration of each transaction.
   - Using pivot tables to analyze by ATM and transaction type.
   - Identifying the cardholder with the highest total transaction amount.
   - Testing for differences between transaction amounts of females and males using hypothesis testing.
   - Grouping transactions by `Location Name`.
   - Visualizing transaction amounts using bar charts and histograms.
   - Creating pie charts for transaction types.
   - Showing the relationship between "No of ATMs" and "Transaction Amount" with a scatter plot.
   - Handling null values and removing duplicate data.
   - Detecting and analyzing outliers.
