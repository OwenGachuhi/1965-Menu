# Todos

<!-- next-id: 10 -->

## Inbox

1. [x] Handle weekends and closed days: the Open Now badge and serving status only check the time of day, so add open days of the week plus manager-set closed dates (holidays, breaks) to menu.json hours and show "Closed today" #hours ~medium [[plans/01-closed-days/overview]]
2. [ ] Add dietary filter chips (Vegetarian, Gluten-Free, Halal) that show only items carrying that tag, across All Stations and each station tab #feature ~small
3. [x] Show a "Menu last updated" note on the page from the last_updated field in menu.json #feature ~small
4. [ ] Add a search box that filters menu items by name or description across all stations #feature ~small
5. [ ] Add dark mode that follows the device's prefers-color-scheme setting, keeping station theme colors and status colors readable #design ~medium
6. [ ] Make the site installable to the home screen and usable offline (web app manifest plus a service worker that caches the page and the last loaded menu.json, always fetching fresh menu data when online) #feature ~medium
7. [ ] Let managers schedule announcements: optional start and end dates in the dashboard's Announcements tab, so announcements show and hide on their own #feature ~medium
8. [ ] Show "Calories not available" instead of a blank for items with no calorie count, and list which items are missing calories in the manager dashboard #data ~small
9. [ ] Draft allergen badges for the 91 items with none, based on typical recipes, as a reviewable change only: a human must check against the real products before it is merged #data #needs-review ~large
