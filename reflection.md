I recreated the Fake Trillionaire API, then rebuilt the ETL pipeline that merges REST/JSON items and SOAP/XML orders into one SQLite table. I started by converting sku_id from an integer to a string with the "SPTBG-" prefix during transformation, leaving the source API untouched. I changed the model column to String and updated both normalizers. What surprised me was how small the change was once transformation held the rule. I learned the old database would need to be deleted after a model change. Curl results: the ETL trigger succeeded, and all 100 items and 100 orders showed values like "SPTBG-1" and "SPTBG-76". I would like to learn more about schema migrations.

---

## Curl Test Results
```
curl -X POST http://localhost:8080/api/unified/trigger-etl
```
Output
```
{"message":"ETL pipeline executed successfully."}
(etl_env) 
```
---
```
curl "http://localhost:8080/api/unified/records?source_type=items"
```
Output
```
[{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":1,"quantity":13,"sku_id":"SPTBG-1","sku_name":"North Answer","source_type":"items","status":"available","total_price":2957202.5,"transaction_date":"2026-10-05T23:43:27.512922","unit_price":2957202.5},{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":2,"quantity":14,"sku_id":"SPTBG-2","sku_name":"Keep Away","source_type":"items","status":"available","total_price":2356276.72,"transaction_date":"2026-05-26T23:43:27.512922","unit_price":2356276.72},{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":3,"quantity":40,"sku_id":"SPTBG-3"
```
---
```
curl "http://localhost:8080/api/unified/records?source_type=orders"
```
Output
```
[{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":101,"quantity":7,"sku_id":"SPTBG-76","sku_name":"Wide Quickly","source_type":"orders","status":"shipped","total_price":5006317.12,"transaction_date":"2026-10-19T19:40:10.062267","unit_price":715188.16},{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":102,"quantity":1,"sku_id":"SPTBG-4","sku_name":"Wish Short","source_type":"orders","status":"completed","total_price":9199045.07,"transaction_date":"2026-11-29T17:57:51.062267","unit_price":9199045.07},{"created_at":"2026-12-01T04:44:50.080344","currency":"USD","id":103,"quantity":1,"sku_id":"SPTBG-67",
```
