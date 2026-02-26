# VectorShift Frontend Technical Assessment — Walkthrough

---

## What Is This Assessment?

VectorShift is a company that builds **AI pipeline automation tools** — think of it like connecting different AI blocks (input, LLM, output) together visually, similar to how you'd connect blocks in Scratch or draw flowcharts. This assessment tests your ability to build such a **visual pipeline builder** using React (frontend) and FastAPI (backend).

The app uses **ReactFlow**, a library that lets users drag-and-drop "nodes" (boxes) onto a canvas and connect them with "edges" (lines/arrows).

---

## Project Structure

```
VectorShift_Company/
├── frontend/                    # React application
│   └── src/
│       ├── App.js               # Main app — renders Toolbar + Canvas + Submit
│       ├── index.js             # React entry point
│       ├── index.css            # All styling (dark theme, animations, layout)
│       ├── ui.js                # ReactFlow canvas with drag-and-drop
│       ├── submit.js            # Submit button + backend integration
│       ├── toolbar.js           # Top bar with draggable node chips
│       ├── draggableNode.js     # Individual draggable chip component
│       ├── store.js             # Zustand state management (nodes, edges)
│       └── nodes/
│           ├── BaseNode.js      # [NEW] Reusable node wrapper (Part 1)
│           ├── inputNode.js     # Input node
│           ├── outputNode.js    # Output node
│           ├── llmNode.js       # LLM node
│           ├── textNode.js      # Text node with variables (Part 3)
│           ├── filterNode.js    # [NEW] Filter node (Part 1)
│           ├── mergeNode.js     # [NEW] Merge node (Part 1)
│           ├── apiNode.js       # [NEW] API node (Part 1)
│           ├── noteNode.js      # [NEW] Note node (Part 1)
│           └── timerNode.js     # [NEW] Timer node (Part 1)
├── backend/
│   ├── main.py                  # FastAPI server with DAG detection (Part 4)
│   └── requirements.txt
```

---

## Part 1: Node Abstraction

### What Was Asked
The original code had 4 nodes (Input, Output, LLM, Text) with **lots of repeated code**. The task was to create a **reusable base component** so that building a new node takes minimal code, then demonstrate it by creating **5 new nodes**.

### What Was Built

#### BaseNode.js — The Reusable Wrapper
Instead of every node writing its own container, header, and handle logic, we created `BaseNode.js`. Think of it as a **template** — every node just fills in the blanks:

```jsx
// Creating a new node is now THIS simple:
<BaseNode
    id={id}
    title="Filter"           // Node name shown in header
    icon="🔍"                // Emoji icon
    accentColor="#ef4444"     // Unique color per node type
    handles={handles}        // Input/output connection points
    className="node--filter"  // For custom CSS
>
    {/* Only the unique content goes here */}
    <select value={condition} onChange={...}>
        <option>Equals</option>
        <option>Contains</option>
    </select>
</BaseNode>
```

**What BaseNode handles automatically:**
- Dark card container with rounded corners
- Colored accent strip at the top (unique per node type)
- Header with icon + title
- Body area for custom content
- Connection handles (input/output ports)

#### 5 New Nodes Created

| Node | Purpose | Accent Color | Handles |
|------|---------|-------------|---------|
| **FilterNode** | Filters data by condition (equals, contains, regex, etc.) | Red `#ef4444` | 1 input → 2 outputs (true/false) |
| **MergeNode** | Combines two data streams (concat, zip, union) | Blue `#0ea5e9` | 2 inputs → 1 output |
| **APINode** | Makes HTTP requests (GET, POST, PUT, DELETE) | Orange `#f97316` | 1 input → 1 output |
| **NoteNode** | Sticky note for comments (no connections) | Purple `#a855f7` | No handles |
| **TimerNode** | Adds delay before passing data forward | Teal `#14b8a6` | 1 input → 1 output |

### How to Explain in Interview
> "I noticed all nodes shared the same structure — a card with a header, body, and connection handles. So I extracted that into a `BaseNode` component. Now creating a new node is just passing props like `title`, `icon`, and `handles`, and putting unique content as children. This follows the **composition pattern** in React. To prove it works, I built 5 different nodes — each one is under 50 lines of code instead of 100+."

---

## Part 2: Styling

### What Was Asked
The starter code had **no styling** — just plain white boxes. The task was to create a polished, professional design.

### What Was Built (index.css — ~400 lines)

**Design Choices:**
- **Dark theme** with background `#0f1117` — modern and easy on the eyes
- **Glassmorphism** on nodes — semi-transparent backgrounds with subtle borders
- **Per-node accent colors** — each node type has its own color strip at the top
- **Smooth animations** — hover effects, transitions, pulse on submit button
- **Responsive toolbar** — horizontal scrollable node chips at the top
- **Styled submit button** — gradient background with loading spinner
- **Result modal** — frosted glass popup showing pipeline analysis results

**Key CSS Techniques Used:**
```css
/* CSS Variables for theming */
:root {
    --bg-primary: #0f1117;
    --accent-primary: #6366f1;
}

/* Node glassmorphism effect */
.base-node {
    background: rgba(17, 24, 39, 0.85);
    backdrop-filter: blur(12px);
    border-radius: 12px;
    border: 1px solid rgba(255, 255, 255, 0.06);
}

/* Colored accent strip per node */
.base-node__accent {
    background: var(--node-accent);  /* Set dynamically per node */
}
```

### How to Explain in Interview
> "I went with a dark theme inspired by modern developer tools. Each node has a unique accent color so users can quickly identify node types at a glance. I used CSS variables for theming so colors can be changed in one place. The glassmorphism effect on nodes gives depth without visual clutter."

---

## Part 3: Text Node Logic

### What Was Asked
Two features for the Text node:
1. **Auto-resize** — the node grows as users type more text  
2. **Variable detection** — typing `{{ variableName }}` creates a new input handle on the left

### What Was Built (textNode.js)

#### Feature 1: Auto-Resize
```jsx
// When text changes, measure the textarea and resize the node
useEffect(() => {
    const el = textareaRef.current;
    el.style.height = 'auto';
    el.style.height = el.scrollHeight + 'px';  // Height grows with content

    // Width grows if any line is long
    const lines = currText.split('\n');
    const maxLen = Math.max(...lines.map(l => l.length));
    const newWidth = Math.max(240, Math.min(480, maxLen * 8 + 40));
    setDimensions({ width: newWidth });
}, [currText]);
```

**How it works:** Every time the user types, we measure the textarea's `scrollHeight` (how tall the content actually is) and set the height to match. For width, we check the longest line and expand the node accordingly (between 240px minimum and 480px maximum).

#### Feature 2: Variable Detection
```jsx
// Regex finds all {{ variableName }} patterns
const VAR_REGEX = /\{\{\s*([a-zA-Z_$][a-zA-Z0-9_$]*)\s*\}\}/g;

// useMemo extracts unique variable names efficiently
const variables = useMemo(() => {
    const matches = [];
    let match;
    while ((match = re.exec(currText)) !== null) {
        if (!matches.includes(match[1])) matches.push(match[1]);
    }
    return matches;
}, [currText]);
```

**How it works:**
- User types: `Hello {{ name }}, your age is {{ age }}`
- Regex finds: `name`, `age`
- Two new Handle dots appear on the left side of the node
- Each handle is labeled with the variable name
- Handles are evenly spaced vertically

**Example:**
```
Typing: "Dear {{ recipient }}, {{ message }}"
Result: Two handles appear on the left labeled "recipient" and "message"
        One output handle stays on the right
```

### How to Explain in Interview
> "For auto-resize, I used a `useEffect` that measures the textarea's scroll height on every keystroke and adjusts the node dimensions. For variables, I used a regex that matches valid JavaScript identifiers inside double curly brackets. I wrapped it in `useMemo` so it only recalculates when the text actually changes, not on every render. Each detected variable dynamically creates a new ReactFlow Handle on the left side."

---

## Part 4: Backend Integration

### What Was Asked
- Frontend sends nodes + edges to the backend when "Submit" is clicked
- Backend calculates: number of nodes, number of edges, and whether it's a DAG
- Frontend displays the result in a user-friendly alert

### What Was Built

#### Frontend (submit.js)
```jsx
const handleSubmit = async () => {
    const response = await fetch('http://localhost:8000/pipelines/parse', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ nodes, edges }),  // Send pipeline data
    });
    const data = await response.json();
    setResult(data);  // Show the modal with results
};
```

The result modal shows:
- **Number of nodes** (e.g., "5 Nodes")
- **Number of edges** (e.g., "4 Edges")  
- **DAG status** (e.g., "✓ Valid DAG" or "✗ Not a DAG")

#### Backend (main.py)
```python
@app.post("/pipelines/parse")
def parse_pipeline(pipeline: PipelineRequest):
    num_nodes = len(pipeline.nodes)
    num_edges = len(pipeline.edges)
    dag = is_dag(pipeline.nodes, pipeline.edges)
    return PipelineResponse(num_nodes=num_nodes, num_edges=num_edges, is_dag=dag)
```

**DAG Detection using Kahn's Algorithm:**
A DAG (Directed Acyclic Graph) means the pipeline has **no circular loops**. For example:
- `Input → LLM → Output` = **Valid DAG** ✓
- `A → B → C → A` = **Not a DAG** ✗ (circular!)

The algorithm works by:
1. Count how many arrows point INTO each node (in-degree)
2. Start with nodes that have zero incoming arrows
3. Remove them and reduce counts for their neighbors
4. If all nodes get removed, it's a DAG. If some are stuck, there's a cycle.

### How to Explain in Interview
> "I used a simple `fetch` POST request to send the pipeline's nodes and edges as JSON to the FastAPI backend. The backend uses Kahn's topological sort algorithm to detect cycles — if we can process all nodes by repeatedly removing those with no incoming edges, it's a valid DAG. The response is displayed in a styled modal overlay rather than a plain `alert()` for better UX."

---

## Extra Things Done (Beyond Requirements)

| Extra | Why |
|-------|-----|
| **Zustand state management** | Centralized store for nodes/edges instead of prop drilling |
| **Loading spinner** on submit button | Shows the user something is happening |
| **Error handling** in submit | Catches network errors and shows meaningful messages |
| **MiniMap** on the canvas | Small overview map in the bottom-right corner |
| **Snap-to-grid** | Nodes align neatly when dragged |
| **Smooth animated edges** | Connections between nodes have flowing animation |
| **CSS variables** | Easy theming — change one variable, the whole app updates |
| **Pydantic models** in backend | Input validation — rejects malformed requests |
| **CORS middleware** | Allows frontend (port 3000) to talk to backend (port 8000) |

---

## How to Run the Project

```bash
# Terminal 1 — Start the frontend
cd frontend
npm install
npm start
# Opens at http://localhost:3000

# Terminal 2 — Start the backend
cd backend
pip install fastapi uvicorn
python -m uvicorn main:app --reload
# Runs at http://localhost:8000
```

---

## How to Present / Demo in Interview

### Step 1: Show the UI
> "Here's the pipeline builder. You can see the toolbar at top with all available node types."

### Step 2: Drag some nodes
> "I'll drag an Input, an LLM, and an Output onto the canvas."

### Step 3: Connect them
> "I connect Input → LLM → Output by dragging from the output handle to the input handle."

### Step 4: Show Text Node variables
> "Watch this — I'll drag a Text node and type `Hello {{ name }}`. See how a new handle labeled 'name' appears on the left? If I add `{{ age }}`, another handle appears."

### Step 5: Submit the pipeline
> "Now I click Submit. It sends the pipeline to the backend, which tells us we have 4 nodes, 3 edges, and it IS a valid DAG."

### Step 6: Explain the code
> "The key architectural decision was the BaseNode abstraction. Each of these 9 node types is built from the same base component — I just pass in the title, icon, color, and handles. The unique content goes as children. This means creating a 10th node would take about 30 lines of code."

---

## Key Technical Terms to Know

| Term | Simple Explanation |
|------|-------------------|
| **ReactFlow** | Library for building node-based visual editors |
| **Node** | A box on the canvas (like Input, LLM, Output) |
| **Edge** | A line connecting two nodes |
| **Handle** | The small dots on nodes where edges connect |
| **DAG** | Directed Acyclic Graph — a flow with no loops/cycles |
| **Zustand** | Lightweight state management library (alternative to Redux) |
| **FastAPI** | Python web framework for building APIs quickly |
| **Pydantic** | Data validation library used with FastAPI |
| **Kahn's Algorithm** | Method to check if a graph has cycles |
| **Composition Pattern** | React pattern where a wrapper component accepts children |

---

*Assessment completed successfully. All 4 parts implemented and working.*
