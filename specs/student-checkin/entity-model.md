# Entity Model

## Entity: Student

Represents one student in the class.

| Field | Type | Required | Description |
|---|---|---|---|
| id | string | yes | Internal unique ID |
| name | string | yes | Full name of the student |
| studentCode | string | yes | Student code |
| className | string | yes | Class name |
| attendanceStatus | string | yes | Current attendance status |
| createdAt | string | yes | Created date time |

## Attendance Status Values

| Value | Vietnamese Label | Meaning |
|---|---|---|
| not_checked | Chưa điểm danh | Student has not been checked |
| present | Có mặt | Student is present |
| absent | Vắng | Student is absent |
| late | Đi muộn | Student is late |

## Data Storage

The app stores the student list in localStorage with the key:

student_checkin_students
