# 🚀 Project To-Do List

## 📁 Setup
- [ ] Clean up codebase and setup for KP (AG)
- [ ] Make repo private and decide on deployment etc (AG)

## 🛠️ Front End
- [ ] Ensure the website is mobile friendly especially for client and staff
- [ ] Adjust Auth to a simple login and make a page off the users page on Admin to create a new user with role inc. reset password etc
- [ ] Can we make the menu work better on mobile?
- [ ] Ensure users are kept logged in for x days via a cookie
- [ ] Ensure schedules are shown correctly for Staff and it is easy to checkin for a visit (if the schedule is today)
- [ ] Admin can adjust a schedule (and flip back easily) when things need changing, for example, a different staff member will peform the clean
- [ ] Add traffic lights so Client and Staff can raise problems/status against a schedule

## 🧪 SQL / Data Structure
- [ ] Adjust SQL so Client <> Site is a many-to-many relationship
- [ ] Ensure all enum and datatypes in existing sql make sense and are protected
- [ ] Ensure checklists use checklist items (new table) and not an embedded data structure?
- [ ] Ensure checklists are generic and we have a new structure that maps a Staff member <> Site <> Checklist called Schedule with the days of week and corresponding visit time
- [ ] When adding a visit ensure the snapshot of the staff / site / checklist aka Schedule is stored correctly

## 🚢 Launch
- [ ] Deploy to Vercel for testing


