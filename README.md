# Undo–Redo System (Stack-Based)

## 📌 Project Description
This project is a simple **Undo–Redo System** built using **React**.  
It simulates how undo and redo work in text editors or applications by using the **stack data structure**.

The project demonstrates how actions can be added, undone, and redone following **Last-In-First-Out (LIFO)** logic.

---

## 🧠 Concept Used
- **Stack Data Structure**
  - Undo Stack
  - Redo Stack
- React Hooks (`useState`)
- Conditional rendering
- Basic UI state management

---

## ⚙️ How It Works (Logic Explanation)

### 1. Adding an Action
- When a user types an action and clicks **Add Action**:
  - The action is pushed into the **Undo Stack**
  - The **Redo Stack is cleared** (because new actions invalidate previous redo history)

### 2. Undo Action
- Clicking **Undo**:
  - Removes (pops) the last action from the Undo Stack
  - Pushes it into the Redo Stack

### 3. Redo Action
- Clicking **Redo**:
  - Removes (pops) the last undone action from the Redo Stack
  - Pushes it back into the Undo Stack

This follows real-world undo/redo behavior used in editors.

---

## ✨ Features
- Add actions dynamically
- Undo last action
- Redo last undone action
- Buttons are disabled when no action is available
- Simple and clean UI

---

## 🛠️ Technologies Used
- React (Vite)
- JavaScript
- CSS (Tailwind / basic styling)
- Git & GitHub

---

## 🚀 How to Run the Project Locally
```bash
npm install
npm run dev
