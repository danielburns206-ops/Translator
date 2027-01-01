# Universal Communicator (Free)

Tap **Start listening**. The app hears any spoken language, works out which one it is (no language menu), and shows and speaks the translation. It runs entirely on the visitor's phone. There is no account, no API key, no server and no usage charge.

- Output is in English. If the visitor uses Chrome with its built-in translator available, the output is in the phone's language instead.
- The first use downloads a speech model (about 77 MB, once). Use Wi-Fi.
- Accuracy and speed depend on the phone. Use headphones so the voice isn't picked up again.

## Files

- `index.html` is the whole app. It's the only file you need.
- `README.md` is this file.
- `LICENSE` is the MIT licence for the code.

## Go live from your phone (free)

1. Go to github.com and sign in, or sign up for free.
2. Tap **+**, then **New repository**. Name it `translator`. Choose **Public** or **Private**. Tap **Create repository**.
3. Tap **Add file**, then **Create new file**. Name it `index.html`. Paste all of the `index.html` code. Tap **Commit changes**.
4. Go to vercel.com, tap **Sign Up**, then **Continue with GitHub**. Choose the free Hobby plan.
5. Tap **Add New**, then **Project**, then **Import** next to `translator`. If it's missing, tap **Adjust GitHub App Permissions**, allow it, and come back.
6. Leave every setting as it is (Framework Preset: Other). There are no environment variables. Tap **Deploy**.
7. When it says Ready, copy your `.vercel.app` link.
8. Open the link in Safari or Chrome on Wi-Fi. Tap **Start listening**, tap **Allow** for the microphone, and wait for the one-time model download.
9. Post the link. On Instagram, use your bio link or a Story link sticker, because caption links aren't tappable.

To update later, open `index.html` on GitHub, tap the pencil icon, edit, and tap **Commit changes**. Vercel redeploys by itself.

Free alternative to Vercel: in the repository, tap **Settings**, then **Pages**. Choose branch `main` and folder `/ (root)`, and save. The link appears on that page after a minute or two.

## Troubleshooting

- **Nothing happens after Start:** Wait for the download bar on first use, and use Wi-Fi.
- **Mic blocked:** You're probably inside Instagram's or Facebook's built-in browser. Open the link in Safari or Chrome.
- **No sound:** Turn off silent mode and raise the volume.
- **Output is English, not your language:** Your browser has no offline translator. This is expected on most phones.
- **Slow or wrong words:** The model is small and runs on the phone itself. Speak in short phrases and reduce background noise.

## How this was checked

- The script parses without errors, and every element it references exists.
- I loaded it in headless Chromium with a fake microphone and a stand-in speech model. It started, captured audio, cut a phrase, ran the translate task, displayed the result, and stopped cleanly with no script errors.
- Not tested: the real model download, real translation quality, iPhone Safari, and the Instagram and Facebook in-app browsers.

## Sources and licences

- Transformers.js by Hugging Face v3.7.5, served by jsDelivr: [https://github.com/huggingface/transformers.js](https://github.com/huggingface/transformers.js) (Apache-2.0, open source)
- ONNX Runtime Web, inside Transformers.js: [https://onnxruntime.ai](https://onnxruntime.ai) (MIT, open source)
- Whisper speech model, ONNX build Xenova/whisper-base: [https://huggingface.co/Xenova/whisper-base](https://huggingface.co/Xenova/whisper-base) (Whisper is MIT. Check the model page for the conversion's terms.)
- Chrome Translator API, used only when present: [https://developer.chrome.com/docs/ai/translator-api](https://developer.chrome.com/docs/ai/translator-api) (built into Chrome)
- Web Speech synthesis and Web Audio: [https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API) (browser built-ins)
- jsDelivr CDN: [https://www.jsdelivr.com](https://www.jsdelivr.com) (free service)
- GitHub and Vercel: free-tier hosting, proprietary services
- GitHub Pages docs: [https://docs.github.com/en/pages](https://docs.github.com/en/pages)
- Vercel GitHub docs: [https://vercel.com/docs/git/vercel-for-github](https://vercel.com/docs/git/vercel-for-github)

Your own code here is MIT licensed, with no warranty.
