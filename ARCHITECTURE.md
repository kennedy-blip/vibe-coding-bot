# CodeGenius - Architecture & Technical Details

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER BROWSER                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                   index.html                              │  │
│  │  (1019 lines of pure HTML/CSS/JavaScript)                │  │
│  │                                                            │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │           UI Layer (HTML + CSS)                     │  │  │
│  │  │  ├── Sidebar (chat history)                        │  │  │
│  │  │  ├── Header (status & badges)                      │  │  │
│  │  │  ├── Chat Container (messages)                     │  │  │
│  │  │  └── Input Area (modes + input)                    │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                            │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │        Business Logic (JavaScript)                  │  │  │
│  │  │  ├── Message Handling                              │  │  │
│  │  │  ├── Chat Management                               │  │  │
│  │  │  ├── API Communication                             │  │  │
│  │  │  ├── Content Formatting                            │  │  │
│  │  │  └── Local Storage                                 │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                            │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │        Data Storage (localStorage)                  │  │  │
│  │  │  ├── API Key (encrypted in practice)               │  │  │
│  │  │  ├── Chat History (JSON)                           │  │  │
│  │  │  └── User Settings                                 │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  │                                                            │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                   │
│                          INTERNET                                │
│                           │                                      │
└─────────────────────────────┼──────────────────────────────────┘
                              │
                              │ HTTPS
                              │
                    ┌─────────▼────────────┐
                    │   Groq API Server    │
                    │  ┌────────────────┐  │
                    │  │ Chat API       │  │
                    │  │ /completions   │  │
                    │  └────────────────┘  │
                    │  ┌────────────────┐  │
                    │  │ Models         │  │
                    │  │ - Llama 3.1    │  │
                    │  │ - Mixtral      │  │
                    │  │ - Gemma        │  │
                    │  └────────────────┘  │
                    └────────────────────────┘
```

## Data Flow Diagram

```
USER INPUT
    │
    ▼
┌─────────────────────────────────────┐
│  Validate Input                     │
│  - Check not empty                  │
│  - Verify API key exists            │
└──────────────┬──────────────────────┘
               │
               ▼
        ┌─────────────────┐
        │ Show Loading    │
        │ (Typing dots)   │
        └────────┬────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Add Message to History      │
    │ - Store in chatHistory []   │
    │ - Save to localStorage      │
    └────────────┬───────────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Display User Message        │
    │ - Add to chat container     │
    │ - Scroll to bottom          │
    └────────────┬───────────────┘
                 │
                 ▼
    ┌────────────────────────────────┐
    │ Call API (if not demo mode)    │
    │ POST /api/chat/completions    │
    │ Headers: Authorization header  │
    │ Body: {model, messages, ...}   │
    └────────────┬──────────────────┘
                 │
        ┌────────┴────────┐
        │                 │
        ▼                 ▼
    ┌────────────┐   ┌──────────────┐
    │ Demo Mode  │   │ Real API     │
    │ Return     │   │ Call Groq    │
    │ Simulated  │   │ Return JSON  │
    │ Response   │   └──────────────┘
    └────────────┘         │
        │                  │
        └────────┬─────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Parse Response              │
    │ - Extract message content   │
    │ - Handle errors if any      │
    └────────────┬───────────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Format Content              │
    │ - Parse code blocks         │
    │ - Parse markdown            │
    │ - Add syntax highlighting   │
    └────────────┬───────────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Add to History              │
    │ - Store in chatHistory []   │
    │ - Save to localStorage      │
    └────────────┬───────────────┘
                 │
                 ▼
    ┌────────────────────────────┐
    │ Display Response            │
    │ - Remove loading indicator  │
    │ - Add message to DOM        │
    │ - Scroll to message         │
    └────────────┬───────────────┘
                 │
                 ▼
            READY FOR NEXT MESSAGE
```

## Component Architecture

### 1. UI Components

**Header**
```
┌─────────────────────────────────────────┐
│ Logo | Title | Badges (Speed, Free, etc) │
└─────────────────────────────────────────┘
```

**Sidebar**
```
┌──────────────────┐
│ Logo + Title     │
│ New Chat Button  │
│                  │
│ Chat History     │
│ - Chat 1         │
│ - Chat 2         │
│ - Chat 3         │
└──────────────────┘
```

**Main Chat Area**
```
┌──────────────────────────────────┐
│ Empty State / Chat Messages      │
│                                  │
│ ┌──────────────────────────────┐ │
│ │ User: Your question here     │ │
│ └──────────────────────────────┘ │
│                                  │
│ ┌──────────────────────────────┐ │
│ │ Bot: Response here with code │ │
│ │ code blocks and formatting   │ │
│ └──────────────────────────────┘ │
│                                  │
└──────────────────────────────────┘
```

**Input Area**
```
┌────────────────────────────────────────┐
│ Mode Buttons                           │
│ [💬 Chat] [✨ Code] [🚀 Ideas] [🐛Debug] │
│                                        │
│ [Input field] [Send →]                │
└────────────────────────────────────────┘
```

### 2. State Management

```
Global State
├── currentMode (string: 'chat' | 'code' | 'ideas' | 'debug')
├── chatHistory (array of messages)
├── apiKey (string: user's API key or 'DEMO_MODE')
├── currentChatId (string: timestamp ID)
├── allChats (object: all chat sessions)
├── isLoading (boolean: waiting for API response)
└── [dom references] (cached DOM elements)
```

### 3. Message Format

```javascript
{
  role: 'user' | 'bot',
  content: 'The message text',
  timestamp: Date object (optional),
  formattedContent: 'HTML-formatted version'
}
```

### 4. Chat Session Format

```javascript
{
  id: 'timestamp',
  title: 'Auto-generated from first message',
  messages: [
    {role: 'user', content: '...'},
    {role: 'bot', content: '...'},
    ...
  ],
  timestamp: Date object,
  mode: 'chat' | 'code' | 'ideas' | 'debug'
}
```

## API Integration Details

### Groq API Request

```
Method: POST
URL: https://api.groq.com/openai/v1/chat/completions
Headers:
  Content-Type: application/json
  Authorization: Bearer {API_KEY}

Body:
{
  "model": "llama-3.1-70b-versatile",
  "messages": [
    {
      "role": "system",
      "content": "[System prompt based on mode]"
    },
    {
      "role": "user",
      "content": "[User question]"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 2000,
  "top_p": 0.95,
  "top_k": 0 (for Groq compatibility)
}
```

### Groq API Response

```javascript
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "created": 1234567890,
  "model": "llama-3.1-70b-versatile",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "[Generated response]"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 50,
    "completion_tokens": 400,
    "total_tokens": 450
  }
}
```

## localStorage Structure

```
localStorage
├── groqApiKey
│   └── "gsk_..." (user's API key) OR "DEMO_MODE"
│
└── allChats
    └── JSON.stringify({
        "1234567890": {
          "id": "1234567890",
          "title": "First message preview...",
          "messages": [
            {role: "user", content: "..."},
            {role: "bot", content: "..."}
          ],
          "timestamp": "2024-01-01T12:00:00Z"
        },
        "1234567891": { ... }
      })
```

## Mode System

Each mode has:
1. **System Prompt** - Guides AI behavior
2. **Placeholder Text** - Hints what to ask
3. **Icon** - Visual identifier
4. **Response Style** - Optimized output format

```javascript
const modeConfig = {
  chat: {
    icon: '💬',
    prompt: 'You are a helpful coding assistant...',
    placeholder: 'Ask me anything about coding...'
  },
  code: {
    icon: '✨',
    prompt: 'You are an expert code generator...',
    placeholder: 'Ask me to write code...'
  },
  ideas: {
    icon: '🚀',
    prompt: 'You are a creative project ideator...',
    placeholder: 'Ask me for project ideas...'
  },
  debug: {
    icon: '🐛',
    prompt: 'You are a debugging expert...',
    placeholder: 'Paste your error message...'
  }
}
```

## Content Formatting Pipeline

```
Raw Response
    │
    ▼
┌──────────────────────────┐
│ Parse Code Blocks        │
│ ```language              │
│ code                     │
│ ```                      │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ Parse Markdown           │
│ **bold** → <strong>      │
│ *italic* → <em>          │
│ __underline__            │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ Add Line Breaks          │
│ \n → <br>                │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ Escape HTML              │
│ < → &lt;                 │
│ > → &gt;                 │
└──────────┬───────────────┘
           │
           ▼
    Formatted HTML
```

## Event Flow

```
User Types
    │
    ▼
Input Change Event
    │
    ▼
User Presses Enter
    │
    ▼
keyPress Event Handler
    │
    ├─ Check: Shift held? → No, continue
    │
    ▼
Send Message Function
    │
    ├─ Validate input not empty
    ├─ Validate API key exists
    │
    ▼
Add User Message to UI
    │
    ▼
Add to Chat History
    │
    ▼
Save to localStorage
    │
    ▼
Show Loading Indicator
    │
    ▼
Call API / Demo Mode
    │
    ├─ Real API → Fetch from Groq
    │
    ├─ Demo Mode → Return simulated response
    │
    ▼
Parse Response
    │
    ▼
Format Content
    │
    ▼
Add to Chat History
    │
    ▼
Save to localStorage
    │
    ▼
Display Bot Message
    │
    ▼
Hide Loading Indicator
    │
    ▼
Ready for Next Message
```

## File Structure

```
index.html (1019 lines)
├── DOCTYPE & Meta Tags (30 lines)
├── CSS Styling (400+ lines)
│   ├── Base styles
│   ├── Layout (sidebar, header, chat)
│   ├── Components (buttons, inputs, cards)
│   ├── Animations (transitions, keyframes)
│   └── Responsive (media queries)
├── HTML Structure (50+ lines)
│   ├── Container
│   ├── Sidebar
│   ├── Main content
│   ├── Header
│   ├── Chat container
│   ├── Input area
│   └── Modals
└── JavaScript (500+ lines)
    ├── Global state
    ├── Initialization
    ├── UI functions (800+ tokens)
    ├── API communication
    ├── Message handling
    ├── Storage management
    ├── Event handlers
    └── Formatting functions
```

## Performance Optimization

```
Browser Rendering Pipeline:
Parse HTML → Build DOM
    │
    ▼
Parse CSS → Build CSSOM
    │
    ▼
Combine → Render Tree
    │
    ▼
Layout (Reflow)
    │
    ▼
Paint (Repaint)
    │
    ▼
Composite (GPU acceleration)

Optimizations Applied:
├── CSS transforms for animations (GPU)
├── Efficient DOM updates (batch)
├── Lazy rendering (as needed)
├── Event delegation (bubbling)
├── RequestAnimationFrame for smooth animations
└── Minimal reflows (batch DOM changes)
```

## Browser APIs Used

```
DOM APIs:
├── document.getElementById()
├── document.querySelector()
├── element.innerHTML
├── element.classList
└── addEventListener()

Web APIs:
├── localStorage (data persistence)
├── fetch() (HTTP requests)
├── JSON (serialization)
├── Date (timestamps)
└── console (debugging)

ES6+ Features:
├── Arrow functions
├── Template literals
├── Destructuring
├── Async/await
├── Promise handling
├── Spread operator
├── Classes (ready)
└── Modules (ready)
```

## Security Considerations

```
Data Flow Security:
┌─────────────────────────────────────┐
│ User Input                          │
│ (from index.html input field)       │
└──────────────┬──────────────────────┘
               │ Validation
               ▼
        ┌─────────────┐
        │ Sanitize    │
        │ Escape HTML │
        └──────┬──────┘
               │
               ▼
    ┌──────────────────────┐
    │ Send to Groq API     │
    │ (HTTPS only)         │
    └──────────┬───────────┘
               │
               ▼
    ┌──────────────────────┐
    │ Receive Response     │
    │ (from Groq only)     │
    └──────────┬───────────┘
               │ Validate
               ▼
        ┌─────────────┐
        │ Format      │
        │ Display     │
        └─────────────┘

API Key Security:
├── Stored in localStorage (browser only)
├── Not sent to any server except Groq
├── Not logged or cached anywhere
├── Can be regenerated anytime
├── Never hardcoded
└── Transmitted via HTTPS only
```

## Scalability Ready

The architecture is designed to easily support:

```
Future Enhancements:
├── Backend Server Integration
│   └── Move API key to backend
│
├── User Authentication
│   └── User accounts & cloud sync
│
├── Advanced Features
│   ├── File uploads
│   ├── Voice input/output
│   ├── Image generation
│   └── Conversation search
│
├── Analytics
│   ├── Usage tracking
│   ├── Performance metrics
│   └── User analytics
│
├── Team Features
│   ├── Collaboration
│   ├── Shared chats
│   └── Team workspaces
│
└── Integration
    ├── IDE plugins
    ├── Browser extensions
    └── API access
```

## Browser Compatibility Matrix

```
Feature              | Chrome | Firefox | Safari | Edge  | Opera
---------------------|--------|---------|--------|-------|-------
HTML5 Doctype        | ✓      | ✓       | ✓      | ✓     | ✓
CSS Grid             | ✓      | ✓       | ✓      | ✓     | ✓
Flexbox              | ✓      | ✓       | ✓      | ✓     | ✓
Fetch API            | ✓      | ✓       | ✓      | ✓     | ✓
localStorage         | ✓      | ✓       | ✓      | ✓     | ✓
Async/Await          | ✓      | ✓       | ✓      | ✓     | ✓
Template Literals    | ✓      | ✓       | ✓      | ✓     | ✓
Arrow Functions      | ✓      | ✓       | ✓      | ✓     | ✓
Classes              | ✓      | ✓       | ✓      | ✓     | ✓
Spread Operator      | ✓      | ✓       | ✓      | ✓     | ✓
---------------------|--------|---------|--------|-------|-------
OVERALL             | 90+    | 88+     | 14+    | 90+   | 76+
```

---

**CodeGenius is built on solid, scalable architecture with security and performance in mind!** 🚀
