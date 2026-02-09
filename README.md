# Mini Component Library

This is a single-page collection of reusable UI components built with HTML and CSS.  
All components use **CSS variables** for colors and spacing, and **BEM naming** for consistency.

---

## Components & How to Use Them

### 1. Buttons

<button class="btn btn--primary">Primary</button>
<button class="btn btn--secondary">Secondary</button>
<button class="btn btn--primary" disabled>Disabled</button>

How it works:
.btn → base button
.btn--primary / btn--secondary → style variations
.Disabled buttons use the disabled attribute

### 2. Inputs + Error States

<div class="field">
  <label class="field__label">Email</label>
  <input class="input" type="email" placeholder="you@example.com" />
</div>

<div class="field field--error">
  <label class="field__label">Email</label>
  <input
    class="input input--error"
    type="email"
    placeholder="you@example.com"
  />
  <p class="field__error">Please enter a valid email address</p>
</div>

How it works:
.input → base input style
.input--error → shows error state
.field\_\_error → error message text

### 3. Cards

<div class="card">
  <h3 class="card__title">Card Title</h3>
  <p class="card__text">
    This is a simple card component used to group related content.
  </p>
  <button class="btn btn--primary">Action</button>
</div>

How it works:
.card → container
.card**title → card title
.card**text → card description
.Reuse .btn for actions

### 4. Badges

<span class="badge badge--primary">Primary</span>
<span class="badge badge--secondary">Secondary</span>
<span class="badge badge--danger">Danger</span>

How it works:
.badge → base badge style
Modifiers: .badge--primary, .badge--secondary, .badge--danger

### 5. Alerts

<div class="alert alert--success">This is a success alert.</div>
<div class="alert alert--error">This is an error alert.</div>

How it works:
.alert → base alert box
.alert--success → green background
.alert--error → red background

### 6. Navbar

<nav class="navbar">
  <div class="navbar__brand">MyApp</div>
  <div class="navbar__links">
    <a href="#" class="navbar__link">Home</a>
    <a href="#" class="navbar__link">About</a>
    <a href="#" class="navbar__link">Contact</a>
  </div>
</nav>

How it works:
.Flex layout: brand on left, links on right
.navbar\_\_link:hover changes color

### 7. Modal

<div class="modal">
  <div class="modal__content">
    <h3 class="modal__title">Modal Title</h3>
    <p class="modal__text">
      This is a static modal showing how content can appear above the page.
    </p>
    <button class="btn btn--secondary">Close</button>
  </div>
</div>

How it works:
.modal → overlay background
.modal\_\_content → centered box
.Uses existing .btn styles for the button
.No JavaScript, purely visual

```

```
