# Cb201: Build DEV (Middle School), Session 19 Teacher Guide

**This README is the teacher-facing guide.**

**Course:** Cb201 Build DEV (MS)

**Topic:** CSS `position` property, Flexbox review

**Format:** Teacher-led code-along before independent lab work

---

## 1. Learning goals (from the slide deck)

By the end of the session, students can:

1. Apply `static`, `relative`, `absolute`, `fixed`, and `sticky` to real use cases.
2. Build a responsive nav bar and card gallery with Flexbox.
3. Combine Flexbox and `position` in a full page layout.

## 2. Materials

| Item | Purpose |
|---|---|
| `Session 19 - Slide Deck` | Agenda, definitions, lab prompt |
| Starter files (Section 4) | What teachers type during the code-along |
| Code editor + browser (as used in the course) | VScode, Github codespaces, Codepen, etc. |
| Live Server (or any tool that runs code and previews it in the browser) | Saving a file refreshes the page automatically, so students see each CSS change right away |

## 3. Before class: get the code

1. Open the Cb201-position-property-lesson: https://github.com/mshowell-dev/Cb201-position-property-lesson
2. Clone the repo into your code editor.
3. Open `index.html` in a browser. 
4. Test the position property demonstration by uncommenting/commenting different sections in `style.css` to demonstrate changes in the position property OR by editing the `position` declaration in one of the `.position-demo` rule blocks in `style.css`.
5. Save changes and refresh in browser to see the difference: `static`, `relative`, `absolute`, `fixed`, or `sticky`. Scroll the page to see how `fixed` and `sticky` behave.
6. Test that you can project this or share your screen.
7. **For student to code-along:** Create the starter files from the `starter-files` folder in each student's project, or share them so students can copy them. Open `index.html` in a browser and confirm you see a grey "Initial Position" box and green "Element" box.
8. Have the definition slides ready to show.

**Teacher note:** The playground is for *you* to demonstrate. Students do not copy it. They build the same behavior themselves in the starter files.


## 4. Code-along steps, in order

For each value, **ask corresponding question from Section 5, then type, then check in browser**.

| # | Step | You do (projected playground) | Students do (their own files) |
|---|---|---|---|
| 1 | Hook | Change positon to `fixed` and scroll the page. Ask Q1. | Watch. |
| 2 | Static | Change position to `static`. Add `top: 50px`. Nothing moves. | Students open starter files and look at the page. Add `static ` and `top: 50px` to `.position-demo` for Experiment #1 in the code-along. Nothing happens. |
| 3 | Relative | Change position to `relative`. Add `top: 100px;` and `left: 50px;`. Point out the gap left behind. | Students will add `position: relative; top: 150px; left: 40px;` to `.posiiton-demo` for Experiment #2.|
| 4 | Absolute, positioned parent | Set `.position-demo` to `position: absolute; top: 40px; left: 40px;` while `.demo-area` has `position: relative`. The green box is placed from the demo area's top-left corner. | Students will try the same declaration in Experiement #3 on `.position-demo`. |
| 5 | Absolute, no positioned ancestor | Remove `position: relative;` from `.demo-area`. The green box jumps to the page's top-left because there is no positioned ancestor, so its offsets use the initial containing block instead. Restore `position: relative;` and compare. | Students will make the same change to `.demo-area`, then restore it. Tell students, do **not** change `.initial-position`; it is only the grey reference marker. |
| 6 | Fixed | Change position to `position: fixed; top: 185px; left: 32px;`.  Scroll the whole page. | Change `.position-demo` to `position: fixed;`. Scroll. |
| 7 | Fixed, and centered | Change position to `position: fixed; top: 50%; left: 50%; translate: -50% -50%;`.  Scroll the whole page. | Students will try this in the "Bonus" of the code-along. |
| 8 | Sticky | Change positon to `sticky; top: 0`. Scroll. | Students will try this in Experiment #5 of the code-along. |


## 5. Questions to ask students

Ask each question *before* you reveal the answer. Expected answers are in parentheses.

**Hook**
- Q1. "Have you seen a button that stays in the corner of a website while you scroll? How do you think it works?" (Open-ended. Accept any guess.)

**static**
- Q2. "I add `top: 50px` to a static element. What happens?" (Nothing. `top` only works once `position` is set to something other than static.)

**relative**
- Q3. "I move this box 30px to the right. Do the blocks around it move too?" (No. Its original spot stays reserved, so there is a gap.)
- Q4. "Relative to what is it moving?" (Its own normal position, not the parent.)

**absolute**
- Q5. "With `.demo-area` set to `position: relative`, where does an absolute `.position-demo` with `top: 40px; left: 40px` land?" (40px from the demo area's top-left. The nearest positioned ancestor establishes its containing block.)
- Q6. "What changes if we remove `position: relative` from `.demo-area`?" (The green box jumps to the page's top-left: no ancestor is positioned, so the initial containing block is used. It is still `absolute`, not `fixed`, so it scrolls with the page.)

**fixed**
- Q7. "What is it fixed to?" (The browser window, not a parent.)
- Q8. "Where would you use this on a real website?" (Chat buttons, back-to-top buttons, cookie banners.)

**sticky**
- Q9. "How is sticky different from fixed?" (Sticky moves with the page until it reaches a set point. Fixed is pinned from the start.)
- Q10. "What happens when the parent or `initial-position` scrolls out of view?" (The sticky element goes with it.)


## 7. Common mistakes and misconceptions

| What students think or do | What actually happens | How to respond |
|---|---|---|
| "`relative` means relative to the parent." | It is relative to the element's *own* normal position. | Replay the relative tab. Show the gap left behind. |
| "`absolute` is always relative to the page." | It uses the nearest ancestor that establishes its containing block (usually one with `position` other than `static`). If there is none, it uses the initial containing block. | Ask "which ancestor establishes the containing block?" |
| The absolute element lands at the page's top-left. | No ancestor establishes its containing block, so the initial containing block is used instead of `.demo-area`. | Check `.demo-area` for `position: relative;` and restore it if the box should be placed from the demo area's corner. |
| Adding `top`, `left` to the parent to "fix" it. | The parent only needs `position: relative`, with no offsets. | Remove the offsets. |
| `top` and `left` do nothing. | The element is still `static`. | Check that `position` is set. |
| "`fixed` and `sticky` are the same." | Fixed is always pinned. Sticky scrolls normally until it hits a threshold. | Compare the two tabs back to back. |
| `sticky` does nothing. | Missing a threshold like `top: 0`, or an ancestor has `overflow: hidden`, or the parent is not taller than the element. | Check all three. |
| Fixed header covers the content underneath. | Fixed elements leave the flow, so content slides up behind them. | Add `padding-top` or a margin to the content below. |
| An absolute element seems to disappear. | It no longer takes up space, so it can overlap other elements or land outside the visible area. | Add a background colour and check `top` and `left`. |
| Nav `<li>` links stack vertically. | Only the `<nav>` is flex. The `<ul>` also needs `display: flex`. | Remind them flex only affects *direct children*. |
| `justify-content` or `align-items` does nothing. | The parent is missing `display: flex`. | Check the parent first. |
| Mixing up `justify-content` and `align-items`. | Which one does what depends on `flex-direction`. | Use the hallway metaphor. Flip row and column in the playground. |

## 8. Review Questions

**Review Questions**
- Q12. "Pick the right value: a small badge in the corner of a video thumbnail." (Thumbnail is `relative`, badge is `absolute`.)
- Q13. "Pick the right value: a nav bar that stays at the top while the page scrolls." (`sticky` or `fixed`.)
- Q14. "In your own words, explain one `position` value using a metaphor."

**Flexbox**
- Q15. "What is the container's job and what is the items' job?" (The container sets the rules. The items follow them.)
- Q16. "What happens to `justify-content` and `align-items` if I switch to `column`?" (They swap roles.)
- Q17. Build "center an item" and a nav bar using `row` / `column`, and `justify-content` / `align-items`.

