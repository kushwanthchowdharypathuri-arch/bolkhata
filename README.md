# BolKhata 🎤📒

**A voice-first udhaar (credit) and stock logger for Indian kirana stores.**

Live app: https://kushwanthchowdharypathuri-arch.github.io/bolkhata/

## The problem
Kirana shopkeepers are busy weighing, packing and handing change during rush hours. They have no time to write in a paper register or type in an app. So they forget udhaar entries, and fast-moving items run out.

## The solution
The shopkeeper just speaks, in Hindi, Telugu, Tamil or English:

"Ramesh ke khate mein 240 rupees add karo, 2 kilo atta aur 1 milk"

BolKhata then:
1. Listens to the voice
2. Finds the customer name, the amount and the items
3. Saves it in the khata (ledger) and the items-sold list
4. Replies with a short voice confirmation

## How to try it
1. Open the live link in **Chrome** on your phone
2. Pick a language
3. Tap the mic, speak, tap again to stop
4. Check the card, then tap **Save to Khata**

## Tech
- Single HTML file, no backend
- Browser Web Speech API (speech to text, and text to speech)
- Data saved on the phone (localStorage)
- No secret keys, no sign-up

## Launch plan
1. Test with 10 kirana stores in one neighbourhood
2. Add more local languages and a stock-low alert
3. Add UPI payment reminders for pending udhaar

Built for Build for Bharat, Scaler x Flow.
