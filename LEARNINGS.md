---
# Learnings from Vibe Coding Assignment

During this assignment, I built a mini component library using AI as a pair-programmer. Here are my key takeaways:
---

## 1. Prompting AI Effectively

- Asking AI open-ended questions produces inconsistent code
- Providing clear constraints (CSS variables, BEM naming, reusable patterns) significantly improved output
- I learned to break prompts by component and by specific design rules

---

## 2. Judgement Over Copy-Paste

- AI often suggested hardcoded colors or unnecessary wrappers
- I now check every line for consistency with my design system
- I learned to modify AI output rather than blindly accept it

---

## 3. Systematic Thinking

- Planning CSS variables first helped me enforce consistent spacing, radius, and colors
- Naming convention across components (BEM) made reusability easy
- I now approach UI building as creating a predictable, scalable system

---

## 4. Observing Patterns

- Buttons, inputs, badges, alerts, and cards all benefit from a modifier system
- Overlay and modal patterns can reuse spacing, border-radius, and buttons
- Small changes in CSS variables allow large design updates without touching HTML

---

## 5. Reflection

- AI is a helpful assistant, not a replacement for judgement
- Documenting AI decisions (PromptLog) clarified why changes were needed
- This assignment improved my ability to structure HTML and CSS predictably and efficiently
