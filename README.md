# Why I Built Yet Another To-Do App

*Spoiler: It's not just another to-do app.*

When I started learning React two weeks ago, I knew I'd eventually build a todo app. Every developer does. But here's the thing—I didn't want to just follow a tutorial. I wanted to understand **why** React works the way it does.

So I built this from scratch. Made mistakes. Fixed bugs. Broke things. Fixed them again. And somewhere along the way, I stopped thinking about todos and started thinking about **state management, side effects, and component lifecycle**.

That's what this project really is. A learning artifact.

![React](https://img.shields.io/badge/React-18.3.1-blue) ![Status](https://img.shields.io/badge/built-from_scratch-success)

## [→ Try it live](https://s-boldwin.github.io/react-todo-app/)

---

## What it actually does

- Add tasks (obviously)
- Mark them complete with satisfying checkboxes
- Filter between All/Active/Completed views
- Persist everything in localStorage (refresh-proof!)
- Press Enter to add tasks (because clicking is overrated)
- Actually looks decent (took way longer than the logic)

---

## The interesting parts

### 1. State that doesn't disappear
```javascript
useEffect(() => {
  localStorage.setItem('todos', JSON.stringify(todos));
}, [todos]);
```

Every time todos change, they're saved. Close the tab, clear your mind, come back tomorrow—your tasks are still there. Simple concept, powerful result.

### 2. Filtering without mutating state
```javascript
const getFilteredTodos = () => {
  if (filter === 'active') return todos.filter(todo => !todo.completed);
  if (filter === 'completed') return todos.filter(todo => todo.completed);
  return todos;
};
```

The original array never changes. We just show different views of the same data. This clicked for me when I realized React isn't about changing things—it's about describing what things should look like.

### 3. The toggle that taught me immutability
```javascript
setTodos(todos.map(todo => 
  todo.id === id 
    ? { ...todo, completed: !todo.completed }
    : todo
));
```

Spent 20 minutes debugging why my checkboxes weren't working. Turns out I was spreading `todos` (the array) instead of `todo` (the object). One letter. Total difference.

That's when immutability really made sense to me.

---

## What I actually learned

**Before this project:**
- Read about useState → "cool, variables that trigger re-renders"
- Read about useEffect → "okay, side effects, got it"
- Read about React → "framework for building UIs"

**After this project:**
- useState: How to think in state, not DOM manipulation
- useEffect: When things should happen, not just what should happen
- React: A mental model for building interfaces

The syntax was easy. The thinking was hard.

---

## The bugs that made me better

**Bug #1:** Typed `{...todos}` instead of `{...todo}` in my toggle function.  
**Lesson:** Pay attention to singular vs plural. Also, spread operators are powerful but unforgiving.

**Bug #2:** Filter buttons weren't highlighting.  
**Lesson:** Template literals with conditional classes: `` `base-class ${condition ? 'active' : ''}` ``

**Bug #3:** Couldn't figure out why localStorage wasn't working.  
**Lesson:** useEffect runs after render, not during. Timing matters.

---

## Tech stack

- React 18 (Hooks, no classes)
- localStorage API
- CSS3 (custom properties, animations)
- GitHub Pages

No libraries. No frameworks on top of frameworks. Just React and vanilla web APIs.

---

## Run it yourself
```bash
git clone https://github.com/S-Boldwin/react-todo-app.git
cd react-todo-app
npm install
npm start
```

Opens at `localhost:3000`. Add some tasks. Break things. Fix them. That's how you learn.

---

## Why you might care

If you're learning React, this is a **real** project by someone who just learned it. Not a tutorial. Not a senior developer's "beginner example." 

 The README (you're reading it) explains what I actually learned, not what I was supposed to learn.

Maybe that's useful to someone.

---

Built by [Swithin Boldwin](https://github.com/S-Boldwin) · Third-year CS student · Learning full-stack development · [LinkedIn](https://linkedin.com/in/swithin-boldwin-53217a291)

---

**If this helped you understand something, star it. If you found a bug, open an issue. If you have advice, I'm listening.**
```

