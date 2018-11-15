To make a timetable, first identify the *number of days* and the *number of slots per day*.
- The number of days will typically be 5: one from Monday to Friday.
- A *slot* is the smallest unit of time in the program. For example
    - If all of your subjects are in multiples of 1 hour, (1 hour long, 2 hours long, 3 hours long), then your slot should represent 1 hour. The number of slots per day is the number of class hours (*excluding break time*) per day. So if you have 8 class hours per day, and a slot is 1 hour, you should have 8 slots per day.
    - If all of your subjects are in multiples of 30 minutes (1 hour long, 1 hour 30 minutes long, etc.), your slot should represent 30 minutes. If you have 8 class hours per day, then this is 16 slots per day.
    - If all of your subjects are in multiples of 20 minutes, 8 class hours is 24 slots per day, etc. You want to pick slots so that number of slots per day is as small as possible. So don't pick 30-minute slots if 1-hour slots will work.

A `Schedule` consists of several *teachers*, *groups*, *sections*, and *subjects*.
- A *teacher* is exactly that, and consists of an ID and a name.
- A *group* is a group of sections and subjects. All the sections have the same subjects and the same teachers for all their subjects.
    - A *section* is exactly that, and consists of an ID and a name. The timetable has columns of sections and rows as (time) slots.
    - A *subject* represents a specific subject. It consists of an ID, slots, a teacher, and a name. The *slots* are how many it has per week. For example, if your slot is 30 minutes and Science has 1 hour 30 minutes, 1 hour 30 minutes, and 1 hour per week, then it should be `{3, 3, 2}`: 3 slots, 3 slots, and 2 slots.

Once you’ve added all of that, you then need to identify *constraints*. These are the rules saying what is and what is not allowed in the schedule.
- `NonSimultaneous` forbids a teacher from teaching two classes at the same time.
- `DistinctPerDay` requires a section’s subjects to be distinct each day.
- `ReqFirstSubject` requires a section to have a first subject.
- `SubjectGaps` requires a section to not have gaps in between subjects.
- `SubjectTime` forbids a subject from being assigned a certain timeslot. (For example, no PE on Mondays, or Math should not be a first subject.)
- `TeacherTime` forbids a teacher from being assigned a certain timeslot. (For example, Mr. Dela Cruz cannot teach from 3 PM on Tuesdays because he has a commitment at a certain University.)

All constraints consist of a *priority*. A priority less than or equal to 0 indicates that it is a *hard* constraint: it *must* be satisfied. All other constraints are *soft* constraints, which may or may not be satisfied. The higher the priority, the more important that constraint is. Each priority has a certain format needed to specify it which should be in the header file.

TODO: maybe in the future talk about internal representation and write a tutorial. 