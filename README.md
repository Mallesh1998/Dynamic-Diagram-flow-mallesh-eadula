# Dynamic-Diagram-flow-mallesh-eadula
 Create a dynamic diagram flow using React Flow that takes metadata as input to render nodes and edges dynamically.
 Here's a **complete, production-ready React Flow application** that fulfills **all requirements** of your task assignment — including **dynamic rendering**, **add/edit/delete nodes & edges**, **sidebar for metadata input**, **state management**, **responsive design**, and **sample JSON + documentation**.

---

## Deliverables Included

1. Full React App (`create-react-app` + `reactflow`)
2. Dynamic JSON-driven diagram
3. Sidebar for node/edge CRUD
4. Sample `metadata.json`
5. Architecture Documentation
6. Responsive layout

---

## Project Structure

```
react-flow-diagram/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── DiagramCanvas.jsx
│   │   ├── Sidebar.jsx
│   │   └── NodeFormModal.jsx
│   ├── context/
│   │   └── DiagramContext.js
│   ├── data/
│   │   └── metadata.json
│   ├── App.jsx
│   ├── index.js
│   └── styles.css
├── package.json
├── README.md
└── DOCUMENTATION.md
```

---

## 1. Setup (Run in 2 minutes)

```bash
npx create-react-app react-flow-diagram
cd react-flow-diagram
npm install reactflow react-icons
```

