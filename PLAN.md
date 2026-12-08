**Course:** IS117  
**Repository:** [am2290445/group-project](https://github.com/am2290445/group-project)  
**Status:** Two local website versions are prepared. GitHub Pages deployment, live-link checks, outside-peer feedback, and the improvement retry are still pending.

This record separates the concept from verified café facts. The two versions are class prototypes; neither sends orders or accepts payment.

## Plan

### Research basis and customer

The [research record](RESEARCH.md) reviews official Dunkin’, Starbucks, and Hamilatte pages. It notes that Dunkin’ and Starbucks use broad menu categories, and that Dunkin’ also highlights selected items. Hamilatte’s official page currently shows “Coming Soon” and an updates signup. These are observations about those pages, not proof about Tastee Cafe customers.

**Proposed customer:** A student or commuter who wants to quickly choose a coffee before continuing their day. This is a hypothesis to check with a real classmate.

**Goal:** Find a basic coffee or flavored drink, see the proposed hours, add a drink to a bag, and understand what happens next.

**Finish:** The visitor sees the item and draft total in the demo bag. Checkout is disabled and clearly labeled. The item stays in that same browser if the visitor reloads. No purchase is made and no order is sent.

### Two approaches and their tools

| Version | First impression and design | Tools | What we want to learn |
| --- | --- | --- | --- |
| **Build A — bright coffee stop** | Bright coral, orange, yellow, and blue accents; coffee photo; a pretend rewards preview. Broad inspiration from the colorful, quick-service feel of Dunkin’ menus. No Dunkin’ logo, branding, or copied text. | HTML for menu and bag sections; shared CSS for layout and colors; JavaScript for adding/removing items, bag total, local saving, and sample reward points. | Does a bright look and visible sample rewards idea make the concept feel easy and inviting? |
| **Build B — earthy coffeehouse** | Forest green, warm cream, wood tones, and a latte photo. Broad inspiration from Starbucks’ natural, coffeehouse presentation. No Starbucks logo, branding, or copied text. | The same HTML structure, shared CSS, and JavaScript bag as Build A. | Does a calmer, craft-style look help visitors browse the same coffee choices? |

Keep the comparison manageable: same six coffee examples, same draft prices, same demo bag, same hours, and the same disabled checkout. Build A’s “Tastee Treats” points are a clearly marked pretend demonstration, not an actual rewards program. The main version differences are the visual style and the optional rewards preview.

### Brand, menu, and hours

- **Logo:** Mug with steam shaped like a capital T.
- **Build A colors:** Brighter and more playful, using coral/orange, yellow, and blue accents.
- **Build B colors:** Earthier, using forest green, warm cream, and wood-brown accents.
- **Proposed hours:** 6:00 AM–4:00 PM. Days of operation are not specified.
- **Draft coffee examples:** House Coffee ($2.75), Americano ($3.25), Vanilla Latte ($4.50), Caramel Latte ($4.50), Mocha Latte ($4.75), and Iced Cold Brew ($4.25). These are sample concept prices, not verified business prices.
- **Generated photos:** Original coffee images created for this project. They do not show either competitor’s branding.
- **Honest presentation:** Label the café, hours, menu, prices, rewards preview, bag, and totals as a proposed concept or demo. Avoid real availability, ingredients, popularity, or quality claims. The bag is not an order form.

### User stories

1. **Choose basic coffee.** Open a version → find House Coffee → press “Add to bag.” **Expected result:** The bag count increases and House Coffee appears with its draft price.
2. **Choose a flavor.** Open the menu → find Vanilla, Caramel, or Mocha Latte → add one. **Expected result:** The selected drink appears in the demo bag and the total updates.
3. **Review the bag.** Add two drinks → review quantities and draft total → remove one or clear the bag. **Expected result:** The bag and total update correctly.
4. **Check that purchase is unavailable.** Open the bag → inspect the checkout control. **Expected result:** The control is disabled and the page says the demo cannot purchase or send an order.
5. **Use a phone and keyboard.** Use Tab/Shift+Tab and Enter/Space, then view the page at phone width. **Expected result:** Controls work without a mouse, focus is visible, and the menu and bag fit the screen.

### Demo bag and privacy

JavaScript stores only a menu item ID and quantity in browser `localStorage` under `tastee_demo_bag_v1`. On reload, the page reads those values and displays the bag again. The draft total is calculated from the sample menu prices. The Build A demo-points number is calculated from the current bag count; it is not saved as earned points. Build A’s pretend rule is 10 demo points per drink, with 100 as an example reward threshold. The preview does not create a real account or issue points.

Do not collect names, email addresses, phone numbers, location, or payment details. A disabled checkout must remain disabled. If browser storage is unavailable, show that the bag may not stay after reload. A clear-bag control lets a visitor remove their local demo items.

### Fair work split and peer feedback

Fill in actual owners and reviewers. Each work item needs a different reviewer. Assignments are open until the team confirms names and responsibilities.

| Work | Owner (name / GitHub username) | Different reviewer (name / GitHub username) | Evidence to add after completion |
| --- | --- | --- | --- |
| Design and research: confirm the customer task, review sources, choose the two visual directions. | [Assign] | [Assign] | Notes or sketch and reviewer feedback. |
| Build A: bright page, coffee menu, bag, and labeled pretend rewards preview. | [Assign] | [Assign] | Files or commit plus the reviewer’s check. |
| Build B: earthy page and matching menu and bag flow. | [Assign] | [Assign] | Files or commit plus the reviewer’s check. |
| Test and improve: keyboard, phone, bag reload, outside-peer comparison, revision, and retry. | [Assign] | [Assign] | Actual results, issue link, change link, and reviewer retry. |

Ask a real classmate outside the team to explain the customer task back: “Who is the site for, what are they trying to do, and what should they see at the end?” Do not fill in the record until that conversation occurs. Roleplay may help generate questions but does not count as peer feedback.

- **Peer name or initials (with permission):** [Add after asking]
- **Date and explain-back:** [Record their real words or a faithful summary]
- **What changed because of it:** [Record the actual revision, or explain why none was needed]

### AI review, checks, and measurement

Review AI suggestions one decision at a time. Start with the customer and task, then the two visual directions, then the user stories and checks. Read and revise each suggestion before asking for code. Check factual suggestions against the research sources. Record what was accepted, changed, or rejected and why.

- **Keyboard check:** Tab and Shift+Tab through links and buttons; use Enter or Space; confirm visible focus and clear messages.
- **Phone check:** Open both versions on a phone or at a phone-sized screen; check for clipped text, sideways scrolling, and difficult tap targets.
- **Privacy check:** Confirm the checkout stays disabled and the only saved data is sample item IDs and quantities. Clear the bag after a shared-device demo.
- **Measure:** Count how many participants can add a drink, find the bag total, and explain that checkout is unavailable without help. A simple tally sheet and stopwatch are enough. Report the number tested and actual observations.

### Project links and submission

- **Plan link for shared project record:** [Plan](https://github.com/am2290445/group-project/blob/main/PLAN.md#plan)
- **Repository:** [am2290445/group-project](https://github.com/am2290445/group-project)
- **Build A expected Pages link:** https://am2290445.github.io/group-project/build-a/ *(verify after deployment)*
- **Build B expected Pages link:** https://am2290445.github.io/group-project/build-b/ *(verify after deployment)*
- **Publishing setup:** `.github/workflows/deploy.yml` is prepared to publish the static site after a push to `main`. In repository Settings → Pages, choose **GitHub Actions** as the source, then verify the workflow run and both live URLs.
- **Team names, usernames, and actual contributions:** [Add after the team confirms and completes work]
- **Peer feedback that shaped the plan:** [Add after the real peer explain-back]
