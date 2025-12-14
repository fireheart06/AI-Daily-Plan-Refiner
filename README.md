# AI-Daily-Plan-Refiner
An AI-style planner that takes a rough task list and refines it into an energy-aware daily schedule, with colorful visualizations.
Most AI planners just auto-fill calendars. This project focuses on **energy-aware reordering**: given your tasks, deadlines, and self-reported high-energy windows, it builds a daily plan that:

- Schedules deep work when you are most alert.
- Avoids stacking too many high-effort tasks back-to-back.
- Pulls important tasks earlier while keeping the day realistic.
- ## How it works

- You define tasks with:
  - `name`, `duration_h`, `type`, `deadline_h`, `importance`.
- A simple scoring function measures:
  - How much each task overlaps with your high-energy windows.
  - Whether it meets its deadline.
- The planner orders tasks by importance and deadline, then assigns start times to maximize energy alignment while respecting time bounds.
- The notebook shows:
  - Original naive schedule vs AI-refined schedule (two Gantt charts).
  - A combined **Effort vs Energy Alignment** plot across the day.
