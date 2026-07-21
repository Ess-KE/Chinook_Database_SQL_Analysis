# Chinook SQL Analysis
## Project Overview

This project was completed as part of the Data Analytics Internship Program at AnalystLab Africa (Batch C).
The objective was to practice SQL querying and database analysis using the Chinook database in PostgreSQL.

## Skills Demonstrated
- Aggregate Functions (SUM, AVG, COUNT)
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- Window Functions (RANK)
- Query Optimization using Indexes

## Database Relationships

Artist
  ->
Album
  ->
Track
  ->
Invoice_Line
  
Genre -> Track 

Media_Type -> Track

Employee
  ->
Customer
  ->
Invoice
  ->
Invoice_Line

Track
   ->
Playlist_Track
   <-
Playlist

## Business Questions Answered
- Top customers by revenue
- Revenue trends over time
- Top-performing artists
- Most popular genres
- Best-selling tracks

## Key Insights
- Helena generated the highest customer revenue.
- Iron Maiden generated the highest artist revenue.
- Rock was the highest revenue-generating genre.
- Revenue remained relatively stable with a few notable peaks and dips.

## Files Included
- <a href="https://github.com/Ess-KE/Netflix-Content-Analysis-Project/blob/main/Chinook%20final.sql">chinook_sql_analysis</a>
- <a href="https://github.com/Ess-KE/Netflix-Content-Analysis-Project/blob/main/Chinook%20documentation.pdf">Project Report</a>

## Tools Used
- PostgreSQL
pgAdmin
