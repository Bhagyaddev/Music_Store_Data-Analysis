# Music Store Analytics: SQL-Driven Business Intelligence 🎵

This comprehensive project delivers deep analytical insights into music store operations through strategic SQL data analysis. Working with a robust 11-table relational database encompassing Employee, Customer, Invoice, InvoiceLine, Track, MediaType, Genre, Album, Artist, PlaylistTrack, and Playlist entities, this initiative uncovers critical business intelligence to drive operational excellence and strategic decision-making.

## Table of Contents
- Overview
- Database Architecture  
- Analytics Framework
  - Foundational Analysis (Beginner Level)
  - Strategic Insights (Intermediate Level)
  - Advanced Intelligence (Expert Level)
- Repository Organization
- Implementation Guide
- Collaboration Opportunities

## Overview
The "Music Store Analytics" initiative transforms raw transactional data into actionable business intelligence, enabling data-driven strategies for inventory optimization, customer segmentation, marketing campaign targeting, and revenue maximization. Through sophisticated SQL querying and exploratory data analysis, this project delivers measurable value for strategic business operations.

## Database Architecture
Our analytics framework leverages an interconnected 11-table database schema featuring comprehensive relationships between Employee, Customer, Invoice, InvoiceLine, Track, MediaType, Genre, Album, Artist, PlaylistTrack, and Playlist entities, providing complete visibility into business operations.

**Entity Relationship Diagram**
[Schema visualization included]

## Analytics Framework

### Foundational Analysis (Beginner Level)
**Q1. Executive Hierarchy Identification**
```sql
SELECT * FROM EMPLOYEE
ORDER BY LEVELS DESC
LIMIT 1;
```

**Q2. Geographic Revenue Distribution**
```sql
SELECT BILLING_COUNTRY, COUNT(*) AS Most_Invoices FROM INVOICE
GROUP BY BILLING_COUNTRY
ORDER BY Most_Invoices DESC;
```

**Q3. Premium Transaction Analysis**
```sql
SELECT TOTAL FROM INVOICE
ORDER BY TOTAL DESC
LIMIT 3;
```

**Q4. Market Opportunity Assessment**
*Identifying optimal locations for promotional music festivals based on revenue concentration*
```sql
SELECT BILLING_CITY, SUM(TOTAL) AS Invoice_Total FROM INVOICE
GROUP BY BILLING_CITY
ORDER BY Invoice_Total DESC
LIMIT 1;
```

**Q5. Customer Value Segmentation**
*Identifying high-value customers for targeted retention strategies*
```sql
SELECT C.CUSTOMER_ID, C.FIRST_NAME, C.LAST_NAME, SUM(I.TOTAL) AS TOTAL_AMOUNT
FROM CUSTOMER AS C
JOIN INVOICE AS I ON C.CUSTOMER_ID = I.CUSTOMER_ID
GROUP BY C.CUSTOMER_ID
ORDER BY TOTAL_AMOUNT DESC
LIMIT 1;
```

### Strategic Insights (Intermediate Level)
**Q1. Genre-Based Customer Segmentation**
*Targeting rock music enthusiasts for specialized marketing campaigns*
```sql
SELECT DISTINCT CUS.EMAIL, CUS.FIRST_NAME, CUS.LAST_NAME
FROM CUSTOMER AS CUS
JOIN INVOICE AS INV ON CUS.CUSTOMER_ID = INV.CUSTOMER_ID
JOIN INVOICE_LINE AS INVL ON INV.INVOICE_ID = INVL.INVOICE_ID
WHERE INVL.TRACK_ID IN(
    SELECT T.TRACK_ID FROM TRACK AS T
    JOIN GENRE AS G ON T.GENRE_ID = G.GENRE_ID
    WHERE G.NAME LIKE 'Rock'
)
ORDER BY CUS.EMAIL;
```

**Q2. Artist Performance Analytics**
*Identifying top-performing rock artists for partnership opportunities*
```sql
SELECT AR.NAME, COUNT(AR.ARTIST_ID) AS NUMBER_OF_SONGS
FROM TRACK AS TR
JOIN ALBUM AS AL ON TR.ALBUM_ID = AL.ALBUM_ID
JOIN ARTIST AS AR ON AL.ARTIST_ID = AR.ARTIST_ID
JOIN GENRE AS GE ON TR.GENRE_ID = GE.GENRE_ID
WHERE GE.NAME LIKE 'Rock'
GROUP BY AR.ARTIST_ID
ORDER BY NUMBER_OF_SONGS DESC LIMIT 10;
```

**Q3. Content Performance Optimization**
*Analyzing track duration preferences for playlist curation*
```sql
SELECT NAME, MILLISECONDS
FROM TRACK
WHERE MILLISECONDS > (
    SELECT AVG(MILLISECONDS) AS AVG_SONG_LENGTH FROM TRACK
)
ORDER BY MILLISECONDS DESC;
```

### Advanced Intelligence (Expert Level)
**Q1. Customer-Artist Revenue Attribution**
*Advanced spend analysis for personalized recommendations*
```sql
WITH BEST_SELLING_ARTIST AS (
    SELECT ART.ARTIST_ID, ART.NAME, SUM(IVL.UNIT_PRICE * IVL.QUANTITY) AS TOTAL_AMOUNT
    FROM INVOICE_LINE AS IVL
    JOIN TRACK AS TRK ON IVL.TRACK_ID = TRK.TRACK_ID
    JOIN ALBUM AS ALB ON TRK.ALBUM_ID = ALB.ALBUM_ID
    JOIN ARTIST AS ART ON ALB.ARTIST_ID = ART.ARTIST_ID
    GROUP BY ART.ARTIST_ID
    ORDER BY TOTAL_AMOUNT DESC LIMIT 1
)
SELECT CUS.CUSTOMER_ID, CUS.FIRST_NAME, CUS.LAST_NAME, BSA.NAME AS ARTIST_NAME, 
       SUM(IVL.UNIT_PRICE * IVL.QUANTITY) AS AMOUNT_SPENT
FROM INVOICE AS INV
JOIN CUSTOMER AS CUS ON INV.CUSTOMER_ID = CUS.CUSTOMER_ID
JOIN INVOICE_LINE AS IVL ON INV.INVOICE_ID = IVL.INVOICE_ID
JOIN TRACK AS TRK ON IVL.TRACK_ID = TRK.TRACK_ID
JOIN ALBUM AS ALB ON TRK.ALBUM_ID = ALB.ALBUM_ID
JOIN BEST_SELLING_ARTIST AS BSA ON ALB.ARTIST_ID = BSA.ARTIST_ID
GROUP BY CUS.CUSTOMER_ID, BSA.NAME;
```

**Q2. Geographic Genre Preference Intelligence**
*Market-specific content strategy development*
```sql
WITH POPULAR_GENRE AS (
    SELECT CU.COUNTRY, COUNT(IL.QUANTITY) AS TOTAL_PURCHASES, GE.NAME AS TOP_GENRE, GE.GENRE_ID,
           ROW_NUMBER() OVER(PARTITION BY CU.COUNTRY ORDER BY COUNT(IL.QUANTITY) DESC) AS ROW_NUM
    FROM CUSTOMER AS CU
    JOIN INVOICE AS IV ON CU.CUSTOMER_ID = IV.CUSTOMER_ID
    JOIN INVOICE_LINE AS IL ON IV.INVOICE_ID = IL.INVOICE_ID
    JOIN TRACK AS TR ON IL.TRACK_ID = TR.TRACK_ID
    JOIN GENRE AS GE ON TR.GENRE_ID = GE.GENRE_ID
    GROUP BY CU.COUNTRY, GE.NAME, GE.GENRE_ID
)
SELECT COUNTRY, TOP_GENRE, TOTAL_PURCHASES
FROM POPULAR_GENRE WHERE ROW_NUM = 1;
```

**Q3. Regional Customer Value Leadership**
*Territory-based VIP customer identification*
```sql
WITH CUSTOMER_WITH_COUNTRY AS (
    SELECT CU.COUNTRY, CU.CUSTOMER_ID, CU.FIRST_NAME, CU.LAST_NAME, SUM(IV.TOTAL) AS AMOUNT_SPENT,
           ROW_NUMBER() OVER(PARTITION BY CU.COUNTRY ORDER BY SUM(IV.TOTAL) DESC) AS ROW_NUM
    FROM INVOICE AS IV
    JOIN CUSTOMER AS CU ON IV.CUSTOMER_ID = CU.CUSTOMER_ID
    GROUP BY CU.COUNTRY, CU.CUSTOMER_ID, CU.FIRST_NAME, CU.LAST_NAME
)
SELECT COUNTRY, CUSTOMER_ID, FIRST_NAME, LAST_NAME, AMOUNT_SPENT
FROM CUSTOMER_WITH_COUNTRY WHERE ROW_NUM = 1;
```

## Repository Organization
```
├── data/                  # Comprehensive dataset repository
├── analytics/             # SQL query library and analysis scripts
└── README.md              # Project documentation and implementation guide
```
