# Design: Add Attendance Filter

## UI Placement

Add a filter control directly above the Student List table, below the Dashboard section.

## Filter Options

- Tất cả (default)
- Chưa điểm danh
- Có mặt
- Vắng
- Đi muộn

## Visual Style

- Follow the existing DESIGN.md style: blue and white theme, rounded elements.
- Use a simple button group or a select dropdown, whichever is easiest for beginner students to implement.
- Selected filter option should be visually highlighted.

## Affected Components

- StudentTable (receives filtered data instead of full list)
- New: AttendanceFilter (or filter controls added near StudentTable)

## Not Affected

- DashboardCards (always calculates from the full student list, not the filtered list)
- AddStudentForm
