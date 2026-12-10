# Tastee Cafe Project Plan

**Course:** IS117  
**Repository:** [am2290445/group-project](https://github.com/am2290445/group-project)  
**Status:** Two website versions are planned for a class café concept. Record actual deployment, peer feedback, and changes only after they happen.

Tastee Cafe is a proposed business concept, not an operating café. Menu items, hours, prices, the pretend rewards preview, and all orders are examples for the project.

## Plan

### Customer, goal, and finish

**Customer:** A student or busy young adult who wants a friendly coffee stop and an easy menu. The concept should appeal to an average student and is not an official NJIT café or promotion for NJIT.

**Goal:** Browse drinks, choose a familiar or flavored coffee, review a sample total, and complete a simple online order demo.

**Finish:** The site shows a demo confirmation number. The latest sample order remains visible after reloading in the same browser. The site does not send the order to a café, collect payment, or request personal information.

### Research and design choice

The [research record](RESEARCH.md) compares Dunkin’, Starbucks, and Gregorys Coffee. We borrow broad lessons—Dunkin’s bright scanning, Starbucks’ clear menu/story navigation, and Gregorys Coffee’s editorial drink presentation—while using original Tastee Cafe wording, logo, layouts, and generated imagery.

| Version | First screen | Tools | Question |
| --- | --- | --- | --- |
| **Build A — bright café stop** | Coral, orange, yellow, and blue; House Coffee leads; a clearly pretend Tastee Treats points preview. | HTML for content; shared CSS for responsive styling; JavaScript for the bag, sample order, and local demo points. | Does a vivid, quick-to-scan opening help a student choose? |
| **Build B — calm coffeehouse** | Sage, forest green, cream, and warm brown; flavor choices lead in a spacious editorial layout. | Same HTML content model and JavaScript behavior as A; shared CSS with a different theme and layout. | Does a calmer, story-led opening help a student explore drinks? |

Both versions use the same menu, sample prices, hours, photo, bag controls, and demo-order flow. The first screen, visual direction, and Build A’s extra pretend rewards preview are the intended comparison. Neither copies a reference brand.

### Concept details

- **Logo:** Coffee mug with steam shaped like a capital T.
- **Hours:** Proposed 6:00 AM–4:00 PM, Wednesday through Monday; closed Tuesdays.
- **Example drinks:** House Coffee, Americano, Vanilla Latte, Caramel Latte, Mocha Latte, and Iced Cold Brew.
- **Sample prices:** Draft values for a school project; not real café prices.
- **Persuasion:** Use appetizing imagery, clear drink descriptions, and an easy next step. Avoid unsupported claims about quality, popularity, ingredients, health, or actual availability.

### User stories

1. **Order a familiar coffee:** Open a build → find House Coffee → add it to the bag → review the total. **Expected:** House Coffee and the sample price appear in the bag.
2. **Try a flavor:** Open the menu → choose Vanilla, Caramel, or Mocha Latte → add it. **Expected:** The chosen drink appears and the total changes.
3. **Adjust an order:** Add two drinks → use plus, minus, or remove → review the bag. **Expected:** Quantity, bag count, and total update.
4. **Complete a demo order:** Review the bag → press “Place demo order.” **Expected:** The bag clears and a labeled sample confirmation number appears; the page says no order was sent and no payment taken.
5. **Return after reload:** Reload the same build in the same browser. **Expected:** The latest demo confirmation remains visible and can be cleared from that device.

### Demo order and privacy

JavaScript stores only sample menu IDs and quantities under tastee_demo_bag_v1, plus the latest generated confirmation ID, timestamp, item IDs, quantities, draft total, and “demo only” status under tastee_demo_order_v1 in browser localStorage. No data goes to a server. No name, email, phone, address, location, or payment data is requested. A clear control removes the saved confirmation from the device. Tastee Treats points in Build A are pretend and calculated only for the demo; no account or reward is created.

### Fair task ownership and review

Fill names in with the team before submission; do not assign work retroactively. Each task owner and reviewer must be different people.

| Work area | Owner | Different reviewer | Evidence to keep |
| --- | --- | --- | --- |
| Visual design and photo placement | [Name / GitHub username] | [Name / GitHub username] | Sketch or design notes and the reviewed page |
| Build A HTML/CSS | [Name / GitHub username] | [Name / GitHub username] | Commit or file link and reviewer note |
| Build B HTML/CSS | [Name / GitHub username] | [Name / GitHub username] | Commit or file link and reviewer note |
| Bag and demo-order JavaScript | [Name / GitHub username] | [Name / GitHub username] | Commit and reload check |
| Keyboard, phone, and peer test | [Name / GitHub username] | [Name / GitHub username] | Actual results and follow-up change |

**Team record:** Add each member’s name, GitHub username, and real contribution. Keep unfinished work marked in progress. Do not invent peer feedback or test results. Have a real classmate explain the customer task back, then try the same task in each build without coaching.

### AI review, checks, and measurement

Use AI one decision at a time: review research claims and source links; compare the two first screens; review user stories and accessibility; then consider code suggestions. The team must read, verify, and revise suggestions before use. Cite the research, not AI, for business facts.

- **Keyboard:** Tab/Shift+Tab through navigation, menu buttons, and bag controls; use Enter/Space; check visible focus and confirmation announcements.
- **Phone:** Open both pages on a phone or narrow viewport; look for clipped text, sideways scrolling, and controls that are hard to tap.
- **Privacy:** Check that no personal/payment fields exist and that only demo values are stored in this browser. Clear the order after a shared-device presentation.
- **Measure:** Count how many peers can finish the same demo-order task without help and note completion time and where they pause. Use a tally sheet and stopwatch; report the actual number tested.

### Build A/B and Improve presentation

1. **Build A/B:** Publish both versions on GitHub Pages. Verify the links and order flow. Have an outside student attempt the same task in both builds without coaching. Record what happened and choose a launch direction based on evidence, not preference alone.
2. **Improve:** Give a real classmate one customer task, note where they get stuck, make at least one meaningful change, and have the reviewer repeat the task. Link the peer’s issue/feedback, the fix, and retry. State remaining limits.

### Demo Day presentation

Use the portfolio project articles to present; slides are optional. Start with a slide or screenshot that introduces the customer problem and audience, then show the chosen live build from start to finish: name the customer and goal, choose a coffee, add it to the bag, place the demo order, and show the confirmation. Explain why the team chose this version over the other using the comparison and actual peer evidence. Close with the result, what the team learned, and what it would try next. Leave time for questions.

Each member should show one thing they built, one teammate’s change they reviewed, and what happened. Include the problem, working solution, one check, and what changed. Keep full career reflection private in Canvas. Do not present invented feedback or call a demo order a real purchase.

## Project links

- [Repository](https://github.com/am2290445/group-project)
- [Research and source links](RESEARCH.md)
- [Build A — expected Pages link](https://am2290445.github.io/group-project/build-a/)
- [Build B — expected Pages link](https://am2290445.github.io/group-project/build-b/)
- [One-page project hub](https://am2290445.github.io/group-project/)

Verify GitHub Pages deployment and both builds before sharing live links. The planned Pages links are not evidence that publishing or testing has succeeded.
