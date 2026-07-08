# Proposal: Add Attendance Filter

## Problem

When the student list becomes long, the lecturer needs a quick way to view students by attendance status.

## Proposed Change

Add a filter above the student table with these options:

- Tất cả
- Chưa điểm danh
- Có mặt
- Vắng
- Đi muộn

## Impact

### UI

Add filter buttons or a select dropdown above the student table.

### Data

No new entity is needed.

### Behavior

The student table should show only students matching the selected filter.

## Out of Scope

- Search by name
- Multiple filters
- Export filtered result
