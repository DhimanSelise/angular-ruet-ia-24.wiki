After the initial null correction, we're now facing some issues with data formatting. Although we're receiving the values, they are not in the expected format.

For example, in staging, we previously set the date in ISO format, but now it's coming as a plain string. As a result, some parts of our existing code are not working correctly. (Its just an example)

I've compiled a list of the affected fields, categorized by entity name. Kindly review it when you get a chance.

***

# 1.PraxisTask 

![image](https://github.com/user-attachments/assets/a37bef4d-b0ed-45c3-b444-9b1503e13dd1)
![image](https://github.com/user-attachments/assets/bbc435d8-cb77-4d15-b9b9-35b36e8bebe3)

| Props Name | DEV | STG (Expected value/ Format)| Note |
|----------|----------|----------|---------------|
| FromDateTime  | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z")  | Need this with ISO wrapper |
| ToDateTime | "2025-05-25T00:00:00Z"  | ISODate("2025-05-25T23:59:59.000Z") | Need this with ISO wrapper |
|TaskDateTime | | | Need in ISO wrapper |
|LastUpdateDate | | | Need in ISO wrapper |
|LastUpdatedBy | | | Need in ISO wrapper |
|SubmissionDate | "0001-01-01T00:00:00" | Date(-62135596800000) | Need in Date wrapper | 
