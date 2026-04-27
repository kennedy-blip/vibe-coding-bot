# CodeGenius - Quick Reference Card

## 🚀 Get Started in 60 Seconds

### Option A: With Real API (Recommended)

1. **Get API Key** → https://console.groq.com → Create API Key
2. **Open** → index.html in browser
3. **Paste** → API key in modal (starts with `gsk_`)
4. **Chat** → Pick a mode and start typing!

### Option B: Try Demo Mode

1. **Open** → index.html in browser
2. **Click** → "Try Demo Mode" button
3. **Chat** → Immediately (simulated responses)

---

## 4 Modes at a Glance

| Mode | Use For | Example |
|------|---------|---------|
| **💬 Chat** | Questions & learning | "Explain closures in JavaScript" |
| **✨ Code** | Generate & optimize code | "Write a factorial function" |
| **🚀 Ideas** | Project suggestions | "Beginner Python projects" |
| **🐛 Debug** | Fix errors | "Cannot read property of undefined" |

---

## Features Quick View

```
ChatBot
├── 4 AI Modes (Chat, Code, Ideas, Debug)
├── Chat History (saved in browser)
├── Responsive Design (mobile, tablet, desktop)
├── Code Highlighting (with language detection)
├── Real-time Typing Indicators
├── API Key Management (local storage)
├── Demo Mode (for testing)
└── Keyboard Shortcuts (Enter to send)
```

---

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Enter` | Send message |
| `Shift + Enter` | New line in input |
| `Tab` | Navigate focus |

---

## Rate Limits (Don't Worry!)

| Metric | Limit | How Much |
|--------|-------|----------|
| Requests/min | 30 | ~2 every 4 seconds |
| Requests/day | 14,400 | ~30/minute all day |
| Tokens/min | 6,000 | Average message usage |

**Translation:** Enough for hundreds of chats per day! ✅

---

## Groq API Key Setup

```bash
1. Visit: https://console.groq.com
2. Sign up (email/Google/GitHub)
3. Click: "API Keys" → "Create API Key"
4. Copy: Key starting with "gsk_"
5. Paste: Into CodeGenius modal
6. Save: Click "Save API Key"
7. Done: Start using CodeGenius!
```

---

## Example Conversations

### Chat Mode
```
You: How do I learn web development?
Bot: Start with HTML, CSS, JavaScript fundamentals...
You: What projects should I build?
Bot: Consider: Portfolio site, To-do app, Weather app...
```

### Code Mode
```
You: Write a function to reverse a string
Bot: ```javascript
function reverseString(str) {
  return str.split('').reverse().join('');
}
```
```

### Ideas Mode
```
You: Python project ideas for a beginner
Bot: Smart To-Do App...
     Web Scraper...
     Simple Game...
```

### Debug Mode
```
You: "TypeError: Cannot read property 'map' of undefined"
Bot: This means you're calling .map() on something that's undefined
Step 1: Check if array exists
Step 2: Add null check...
```

---

## Troubleshooting (Quick Fixes)

| Problem | Fix |
|---------|-----|
| **"API Key not configured"** | Paste valid API key (starts with gsk_) |
| **"API request failed"** | Check internet, wait 30 seconds, try again |
| **"Rate limit exceeded"** | Wait 1 minute, shorter questions, fewer requests |
| **Chat history gone** | Don't clear browser cache; use Demo Mode if lost |
| **Slow responses** | Groq is very fast; check your internet |

---

## File Structure

```
CodeGenius/
├── index.html              # Main app (open this!)
├── README.md               # Full documentation
├── GETTING_STARTED.md      # Setup guide
├── API_SETUP.md           # Groq API details
├── FEATURES.md            # Complete features list
└── QUICK_REFERENCE.md     # This file
```

---

## Browser Support

✅ Chrome 90+
✅ Firefox 88+
✅ Safari 14+
✅ Edge 90+
✅ Opera 76+

**TL;DR:** Modern browser = works great!

---

## Tips & Tricks

### Best Prompts 💡
- Be specific: "Write a React hook for..." not "code"
- Give context: "I'm building..." before asking
- Ask follow-ups: "Explain that more", "Optimize for..."
- Use modes wisely: Chat for theory, Code for implementation

### Performance Tips ⚡
- Shorter questions = faster responses
- Groq is very fast (no waiting needed)
- Internet speed matters more than API
- Clear input between questions

### Learning Tips 📚
- Ask "why" not just "what"
- Request code examples
- Ask for best practices
- Get multiple solutions

---

## Common Questions

**Q: Is it really free?**
A: Yes! Groq's free tier is unlimited in time. 30 requests/min, 14.4K/day. Plenty!

**Q: Will my API key be safe?**
A: Yes! Stored locally in your browser, never sent elsewhere.

**Q: Can I use the same key on multiple devices?**
A: Yes! But rate limits are shared across all devices using it.

**Q: What if I share my API key by accident?**
A: Go to console.groq.com, delete it, create a new one. Takes 1 minute.

**Q: Can I export my conversations?**
A: Browser localStorage has them. Future update: native export button.

**Q: Will CodeGenius work offline?**
A: Not without internet (needs API). Demo mode works without connection.

---

## API Details (If You Care)

**Endpoint:** `https://api.groq.com/openai/v1/chat/completions`

**Model:** `llama-3.1-70b-versatile`

**Format:** OpenAI-compatible REST API

**Authentication:** Bearer token (your API key)

**Request:** JSON with messages, system prompt, temperature, max_tokens

**Response:** Standard OpenAI format with choices[0].message.content

---

## Model Specs

| Model | Speed | Quality | Use Case |
|-------|-------|---------|----------|
| Llama 3.1 70B | Medium | Best | Coding (current) |
| Llama 3.1 8B | Fast | Good | Quick answers |
| Mixtral 8x7B | Very Fast | Very Good | Code generation |
| Gemma 2 9B | Super Fast | Decent | Simple tasks |

---

## Settings Storage

Everything is stored locally:
- API key → browser localStorage
- Chat history → browser localStorage
- No server uploads (it's all local!)

**Reset everything:**
1. Open DevTools (F12)
2. Application → LocalStorage
3. Click delete on `groqApiKey` and `allChats`
4. Refresh page

---

## Getting Help

**Can't get API key?** → Use Demo Mode first
**API key not working?** → Check API_SETUP.md
**General questions?** → Check README.md
**Feature questions?** → Check FEATURES.md
**Groq API docs?** → Visit console.groq.com/docs

---

## Advanced Usage

Want to use a different AI model?

1. Edit `index.html`
2. Find: `model: 'llama-3.1-70b-versatile'`
3. Change to: `'llama-3.1-8b-instant'` or `'mixtral-8x7b-32768'`
4. Save and reload

Available models at: https://console.groq.com/docs/models

---

## Keyboard Navigation

```
Tab → Focus next element
Shift+Tab → Focus previous element
Enter → Send message / Click button
Escape → Close modal (ready)
Space → Toggle button / Checkbox (ready)
```

---

## Input Tips

```
Type normally → Single line message
Enter → Send message
Shift+Enter → Add new line (not send)
Max 2000 tokens → Groq API limit per request
Long? → Will be processed correctly
Code? → Paste away! Auto-detected
```

---

## Modes Explained

### 💬 Chat
- General assistant
- Teaching focus
- Explanation emphasis
- Best for: Understanding

### ✨ Code
- Code generator
- Best practices
- Production-ready
- Best for: Building

### 🚀 Ideas
- Creative thinking
- Project suggestions
- Full descriptions
- Best for: Inspiration

### 🐛 Debug
- Error solving
- Step-by-step help
- Root cause analysis
- Best for: Problem-solving

---

## Demo Mode (No Key Needed!)

Try CodeGenius immediately:
1. Open index.html
2. Click "Try Demo Mode"
3. See how it works
4. Get API key later when ready

Limitations:
- Pre-written responses
- No real AI
- But shows full UI!

---

## Next Steps

✅ **Now:**
1. Get API key or try demo
2. Open index.html
3. Pick a mode
4. Start chatting

📚 **Later:**
1. Read GETTING_STARTED.md
2. Read API_SETUP.md
3. Check FEATURES.md
4. Bookmark for daily use!

---

**You're all set! Happy coding! 🚀**

Need more? Check the full documentation files included.
