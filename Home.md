After the initial null correction, we're now facing some issues with data formatting. Although we're receiving the values, they are not in the expected format.

For example, in staging, we previously set the date in ISO format, but now it's coming as a plain string. As a result, some parts of our existing code are not working correctly. (Its just an example)

I've compiled a list of the affected fields, categorized by entity name. Kindly review it when you get a chance.

***

# 1. PraxisTask (Monitor)

![image](https://github.com/user-attachments/assets/a37bef4d-b0ed-45c3-b444-9b1503e13dd1)
![image](https://github.com/user-attachments/assets/bbc435d8-cb77-4d15-b9b9-35b36e8bebe3)

### Diff checker of PraxisTask
Link : https://www.diffchecker.com/YaORObwO/ 
## Issues Found - DEV needs to match STG format

| Props Name | DEV | STG (Expected value/Format) | Note |
|----------|----------|----------|---------------|
| **TaskSchedule._t** | Missing | "TaskSchedule" | (Optional) Need to add _t field with "TaskSchedule" value |
| **TaskSchedule.CreateDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule._id** | "3fc27d9a-c4cc-448b-b251-5c5d2c1e08b4" (as ItemId) | "92a7c06b-edbe-4507-82d1-9b1d5681b8aa" | Need separate _id field, not just ItemId |
| **TaskSchedule.LastUpdateDate** | "2025-05-25T06:41:23.3263523+00:00" | ISODate("2025-05-25T06:42:22.787Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.FromDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.ToDateTime** | "2025-05-25T23:59:59Z" | ISODate("2025-05-25T23:59:59.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.TaskDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.SubmissionDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule.ItemId** | "3fc27d9a-c4cc-448b-b251-5c5d2c1e08b4" | Not present in STG | This field should be removed or renamed to _id |
| **TaskSchedule.LastUpdatedBy** |  |  | Need ISODate wrapper instead of string |

# 2. PraxisOpenItems (ToDo) 
* DEV: TaskSummaryId : "903c4d90-248b-4f7e-82d8-e01649a32a57"
* Create Error Log : https://pastebin.com/BeQ3eJPU 
* We are also facing some error log in dev while trying to update : error log https://pastebin.com/Q0dc2ZWS 
* STG: TaskSummaryId: "ca9624e6-0f22-4541-9c0c-55d04344f160"

### PraxisOpenItems Difference 
https://www.diffchecker.com/cArynrTK/

## PraxisOpenItem Issues Found - DEV needs to match STG format

| Props Name | DEV | STG (Expected value/Format) | Note |
|----------|----------|----------|---------------|
| **TaskSchedule._t** | Missing | "TaskSchedule" | Need to add _t field with "TaskSchedule" value |
| **TaskSchedule.CreatedBy** | null | null | Both null - OK |
| **TaskSchedule.CreateDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule._id** | "5cd26235-07ae-4fb2-9560-d1ed74019df5" (as ItemId) | "f93c6147-6e7e-4978-8b8b-fde14851e301" | Need separate _id field, not just ItemId |
| **TaskSchedule.LastUpdateDate** | "2025-05-25T08:36:11.1367266+00:00" | ISODate("2025-05-25T08:42:41.433Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.FromDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.ToDateTime** | "2025-05-25T23:59:59Z" | ISODate("2025-05-25T23:59:59.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.TaskDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.SubmissionDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule.ItemId** | "5cd26235-07ae-4fb2-9560-d1ed74019df5" | Not present in STG | This field should be removed or renamed to _id |

# 3. PraxisProcessGuides(Guide)
There are also some data format issues in ProcessGuide 
### PraxisProcessGuides Difference
 https://www.diffchecker.com/P9tx8U7C/ 

## PraxisProcessGuide Issues Found - DEV needs to match STG format

| Props Name | DEV | STG (Expected value/Format) | Note |
|----------|----------|----------|---------------|
| **TaskSchedule._t** | Missing | "TaskSchedule" | Need to add _t field with "TaskSchedule" value |
| **TaskSchedule.CreateDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule._id** | "95233338-2df4-41ac-9395-5616ee2da250" (as ItemId) | "d4b3ff29-195d-4b3e-a34c-d2af0864c20e" | Need separate _id field, not just ItemId |
| **TaskSchedule.LastUpdateDate** | "2025-05-25T09:11:19.7612762+00:00" | ISODate("2025-05-25T09:16:01.896Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.FromDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.ToDateTime** | "2025-05-25T23:59:59Z" | ISODate("2025-05-25T23:59:59.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.TaskDateTime** | "2025-05-25T00:00:00Z" | ISODate("2025-05-25T00:00:00.000Z") | Need ISODate wrapper instead of string |
| **TaskSchedule.SubmissionDate** | "0001-01-01T00:00:00" | Date(-62135596800000) | Need Date wrapper instead of string |
| **TaskSchedule.ItemId** | "95233338-2df4-41ac-9395-5616ee2da250" | Not present in STG | This field should be removed or renamed to _id |
