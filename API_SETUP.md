# Groq API Setup Guide for CodeGenius

## Why Groq?

When you couldn't access AI Studio (which required the Google Gemini API), we chose **Groq** because it's:

✅ **Completely Free** - No credit card required, ever
✅ **Ultra-Fast** - 800+ tokens per second (fastest AI API available)
✅ **Generous Free Tier** - 14,400 requests per day (more than enough!)
✅ **Easy to Use** - Simple signup process
✅ **Reliable** - Enterprise-grade infrastructure
✅ **No Blocking** - Most regions can access it

## Complete Setup Instructions

### Step 1: Create Groq Account (1 minute)

1. Go to: **https://console.groq.com**
2. Click **"Sign Up"** (top right)
3. Choose one of:
   - **Email**: Enter email + password
   - **Google**: Sign in with Google account
   - **GitHub**: Sign in with GitHub account
4. Verify your email if needed
5. Done! You're now logged in

### Step 2: Create API Key (30 seconds)

1. From the console, click **"API Keys"** in the left sidebar
2. Click **"Create API Key"** button
3. Give it a name (suggested: "CodeGenius")
4. Click **"Create"**
5. **IMPORTANT**: Copy the key immediately!
   - Keys start with `gsk_` followed by random characters
   - You won't see this key again once you close the dialog
   - If you lose it, you can create another one

### Step 3: Add to CodeGenius (30 seconds)

1. Open `index.html` in your browser
2. A modal will appear asking for your API key
3. Paste the `gsk_...` key you copied
4. Click **"Save API Key"**
5. The key is saved locally in your browser - not sent anywhere else
6. Start chatting!

## Understanding Groq Limits

### Rate Limits (Per Minute)
- **30 requests per minute** - That's 2 requests every 4 seconds
- Plenty for normal conversation!

### Daily Quota
- **14,400 requests per day** - That's ~30 requests per minute all day long
- **6,000 tokens per minute** - Resets hourly

### Per Message
- **Max 2,000 tokens** per request (CodeGenius default)
- **Response can be up to 2,000 tokens** back
- That's about 1,500 words per message

## Example Rate Limit Math

**Typical usage:**
- Average message: 50 tokens
- Average response: 400 tokens
- Total per exchange: 450 tokens
- **You can have ~32 conversations per day** within limits

That's plenty for normal use! (Most people chat 1-5 times per day)

## Available Groq Models

CodeGenius uses **Llama 3.1 70B** by default - a powerful open-source model that excels at:
- Code generation and explanation
- Creative writing and brainstorming  
- Problem-solving and debugging
- Technical documentation

### Other Available Models (if you want to switch)

The Groq API also offers:
- **Llama 3.1 8B** - Faster for simple tasks
- **Mixtral 8x7B** - Great for coding
- **Gemma 2 9B** - Lightweight
- **Qwen2.5 Coder** - Specialized for code

To use a different model, you'd need to modify the `model` field in the JavaScript.

## API Endpoint Details

**Endpoint:** `https://api.groq.com/openai/v1/chat/completions`

**Request Format:**
```json
{
  "model": "llama-3.1-70b-versatile",
  "messages": [
    {
      "role": "system",
      "content": "You are a helpful coding assistant..."
    },
    {
      "role": "user",
      "content": "User's question here"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 2000,
  "top_p": 0.95
}
```

**Response Format:**
```json
{
  "choices": [
    {
      "message": {
        "content": "AI response here",
        "role": "assistant"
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

## Security Notes

### Your API Key

**What CodeGenius does:**
- ✅ Stores key in browser localStorage (encrypted? No, but local only)
- ✅ Sends key only to Groq servers
- ✅ Never logs or stores your conversations
- ✅ Never sends data to any other server

**What CodeGenius does NOT do:**
- ❌ Send your key to our servers (we don't have any!)
- ❌ Track your conversations
- ❌ Share your data with third parties
- ❌ Sell or analyze your usage

### Groq's Practices
- Groq stores conversations for API improvement (standard practice)
- They don't share data with third parties
- They comply with data protection regulations
- Check https://console.groq.com/docs/security for details

### Best Practices
1. **Keep your key private** - Don't share it in public forums
2. **Regenerate if shared** - You can create new keys anytime
3. **Don't hardcode in production** - Only use for development
4. **Monitor usage** - Check console.groq.com/settings/usage

## Troubleshooting

### "Invalid API Key"
- **Cause:** Key is wrong or corrupted
- **Solution:** 
  1. Go to console.groq.com
  2. Delete the old key
  3. Create a new one
  4. Paste the new key into CodeGenius
  5. Clear browser localStorage if still broken

### "Rate limit exceeded"
- **Cause:** Exceeded 30 requests/minute or 6000 tokens/minute
- **Solution:** 
  1. Wait 1 minute for limit to reset
  2. Ask shorter questions
  3. Use smaller models (Llama 3.1 8B)
  4. Wait for daily quota to reset (14K requests/day)

### "API request failed" (no specific error)
- **Cause:** Network issue, server issue, or CORS problem
- **Solution:**
  1. Check internet connection
  2. Verify key is correct
  3. Refresh the page
  4. Try again in a few seconds
  5. Check Groq status at console.groq.com

### "No response generated"
- **Cause:** API returned empty response (very rare)
- **Solution:**
  1. Rephrase your question
  2. Try a different mode
  3. Check if key is still valid
  4. Refresh and try again

## Alternative: Using Demo Mode

If you can't get a Groq API key:
1. Open index.html
2. Click "Try Demo Mode" in the modal
3. Use simulated responses
4. Great for testing the interface!

**Limitations of Demo Mode:**
- Responses are pre-written examples
- Can't generate custom answers
- But shows full UI functionality

## Monitoring Your Usage

To check how many requests you've used:
1. Go to https://console.groq.com/settings/usage
2. See real-time statistics
3. Check daily/monthly quotas
4. View which models you're using most

## FAQ

### Can I use Groq API with other apps?
**Yes!** Groq is OpenAI-compatible. You can use it with:
- LangChain
- LlamaIndex
- OpenAI SDK
- Any REST client
- Any app that supports OpenAI-compatible APIs

### What if I exceed my daily limit?
- You can't make requests until the next day
- Daily quota resets at midnight UTC
- If you need more, you can upgrade to a paid plan

### Will my API key ever expire?
- Keys don't expire automatically
- You can delete and recreate them anytime
- Good practice: rotate keys monthly

### Can I use the same key on multiple devices?
- Yes! Your key works on any device
- Limits are shared across all devices using that key
- If one device exceeds the limit, it affects all devices

### How do I delete my API key?
1. Go to console.groq.com/settings/keys
2. Click the delete button next to the key
3. Confirm deletion
4. CodeGenius will need a new key

### Can Groq see my conversations?
- Groq sees the text for API processing
- They don't use it to identify you
- Conversations are subject to their privacy policy
- Check https://console.groq.com/docs/privacy

## Advanced: Customizing the AI

If you want to modify CodeGenius to use a different Groq model:

1. Edit index.html
2. Find the line: `model: 'llama-3.1-70b-versatile'`
3. Change to any model from: https://console.groq.com/docs/models
4. Save and reload

Available models include:
```javascript
'llama-3.1-70b-versatile'      // Default (best for coding)
'llama-3.1-8b-instant'         // Faster, lighter
'mixtral-8x7b-32768'           // Great for code
'gemma-2-9b-it'                // Compact
'qwen2-coder-32b'              // Code-specialized
```

## More Information

- **Groq Docs:** https://console.groq.com/docs
- **API Reference:** https://console.groq.com/docs/api-overview
- **Models List:** https://console.groq.com/docs/models
- **Status Page:** https://status.groq.com
- **Community:** Groq GitHub and Discord

## Still Need Help?

1. Check GETTING_STARTED.md for quick start guide
2. Check README.md for general questions
3. Visit https://console.groq.com/docs for API docs
4. Create new API key if yours isn't working

---

**Happy coding! You've got this! 🚀**
