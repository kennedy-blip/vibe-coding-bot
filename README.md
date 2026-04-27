# CodeGenius - AI Coding Chatbot

A powerful, feature-rich coding assistant powered by **Groq AI** for ultra-fast responses.

## Features

✨ **4 Specialized Modes:**
- **💬 Chat Mode** - General coding questions and discussions
- **✨ Code Expert** - Code generation, optimization, and best practices
- **🚀 Project Ideas** - Creative project suggestions with tech stacks
- **🐛 Debug Help** - Error diagnosis and debugging assistance

⚡ **Performance:**
- Ultra-fast responses (800+ tokens/second)
- 14,400+ free requests per day
- Lightning-fast API from Groq

🎨 **Beautiful UI:**
- Modern dark theme with gradients
- Real-time chat with typing indicators
- Code syntax highlighting
- Persistent chat history (saved locally)
- Responsive design (mobile & desktop)

## Getting Started

### Option 1: Using Real Groq API (Recommended)

1. **Get Your Free API Key:**
   - Go to [console.groq.com](https://console.groq.com)
   - Sign up (no credit card needed - use email, Google, or GitHub)
   - Click "API Keys" in the sidebar
   - Click "Create API Key"
   - Copy the generated key (starts with `gsk_`)

2. **Open index.html in your browser**

3. **Paste your API key** when prompted

4. **Start chatting!** The app will save your key locally for future sessions.

### Option 2: Try Demo Mode

1. **Open index.html in your browser**
2. **Click "Try Demo Mode"** in the API key modal
3. **Start chatting!** (Responses are simulated, but show you how it works)

## API Key Management

- Your API key is stored **only in your browser's localStorage**
- It's **never sent to any server except Groq**
- You can reset it anytime by opening the settings
- Click the API notice button to change your key

## Groq API Free Tier

**Limits:**
- **30 requests per minute** (plenty for normal use)
- **14,400 requests per day** 
- **6,000 tokens per minute**
- **No time limit** - use it as long as you want

**Models Available:**
- Llama 3.1 70B - Great for complex reasoning and coding
- Llama 3.1 8B - Faster for simpler tasks
- Mixtral 8x7B - Excellent for code generation

## Tech Stack

- **Frontend:** Pure HTML, CSS, JavaScript
- **Styling:** Tailwind CSS (via CDN)
- **API:** Groq (OpenAI-compatible)
- **Storage:** Browser localStorage

## Keyboard Shortcuts

- **Enter** - Send message
- **Shift + Enter** - New line in input

## Features Explained

### Chat History
- All conversations are saved locally in your browser
- Easily switch between different chat sessions
- Create new chats anytime
- No data is sent to any external server

### Smart Formatting
- Automatically detects and highlights code blocks
- Supports multiple programming languages
- Proper markdown formatting (bold, italic, etc.)

### Mode-Specific Prompts
Each mode has optimized system prompts for better results:
- Chat mode focuses on explanation and discussion
- Code mode emphasizes clean, production-ready code
- Ideas mode generates creative and feasible projects
- Debug mode provides step-by-step solutions

## Troubleshooting

### "API Key not configured"
- Make sure you've entered a valid Groq API key
- API keys start with `gsk_`
- Try the Demo Mode if you don't have a key yet

### "API request failed"
- Check your internet connection
- Verify your API key is correct
- Check you haven't exceeded rate limits (30/min, 14.4K/day)
- Try again after a few seconds

### Chat history disappeared
- Browser localStorage was cleared
- Try opening browser DevTools (F12) and checking Application → Storage → localStorage
- You can manually backup your conversations

## Privacy

- **All data stays on your device** - nothing is sent to our servers
- **Only communication is with Groq API** - the AI provider
- Your API key is stored locally in your browser
- No tracking, no analytics, no personal data collection

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+
- Any modern browser with localStorage support

## Need Help?

1. Try Demo Mode first to understand how it works
2. Make sure your API key is correct
3. Check Groq's status at console.groq.com
4. Try refreshing the page

## Free Alternative: Demo Mode

If you can't get a Groq API key, the built-in Demo Mode provides:
- Realistic simulated responses
- Full UI functionality
- Perfect for testing and learning
- No API key required!

## Tips for Best Results

1. **Be specific** - More detailed questions get better answers
2. **Use the right mode** - Code Expert mode for code generation
3. **Follow up questions** - Ask for clarifications or improvements
4. **Copy code carefully** - Test code before using in production
5. **Check documentation** - AI can make mistakes; verify important info

## Enjoy!

Start chatting now and experience lightning-fast AI-powered coding assistance! 🚀

---

**CodeGenius** - Your AI coding companion powered by Groq
