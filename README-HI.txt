SHORTS MAKER – MOBILE STARTER PACK

भाई, इस ZIP में दो हिस्से हैं:
1) server/ : आपका मूल Shorts Maker Python ऐप
2) android/ : Android APK का WebView ऐप
3) .github/workflows/ : GitHub के मुफ्त cloud runner से APK बनाने का workflow

ज़रूरी सच्चाई:
- APK सिर्फ मोबाइल इंटरफेस है। वीडियो डाउनलोड/AI caption/render करने के लिए इंटरनेट पर Python server चालू रहना जरूरी है।
- इस ZIP से सीधे तैयार APK नहीं निकलता; GitHub Actions cloud में APK build करेगा।
- सर्वर का free hosting हमेशा उपलब्ध/तेज़ रहेगा इसकी गारंटी नहीं। Free CPU पर Whisper धीमा हो सकता है और YouTube download कभी-कभी block कर सकता है।
- ऐप सिर्फ HTTPS server URL स्वीकार करता है। अभी server deploy करना बाकी है।

मोबाइल से APK बनाने का रास्ता:
A. GitHub पर नया public/private repository बनाएं और इस ZIP को extract करके इसकी सारी फाइलें upload करें।
B. Repository में Actions tab खोलें → "Build Android APK" → Run workflow.
C. Run पूरा होने पर Artifacts में ShortsMaker-debug-apk डाउनलोड करें। ZIP artifact खोलकर app-debug.apk निकालें और Android में install करें।
D. सर्वर deploy करें; फिर ऐप पहली बार खुले तो server का HTTPS URL डालें।

Server deploy:
- server/ में Dockerfile मौजूद है। Docker-capable hosting (जैसे Hugging Face Spaces Docker) पर server/ की सामग्री deploy करनी होगी।
- Hosting में PORT को platform के दिए port पर रखें।
- शुरुआती परीक्षण के लिए WHISPER_MODEL=tiny रखें। मशीन में RAM/CPU कम हो तो काम fail या बहुत धीमा हो सकता है।
- YouTube पर केवल अपने या अनुमति प्राप्त वीडियो इस्तेमाल करें।

सुरक्षा नोट:
- ऐप कोई contacts, SMS, location, camera या microphone permission नहीं मांगता; केवल INTERNET permission है।
- सार्वजनिक server को बिना access control के न खोलें। इस शुरुआती पैक में login/password protection शामिल नहीं है; सार्वजनिक deployment से पहले authentication और rate limiting जोड़ना जरूरी है।
- Debug APK test build है, Play Store release-signed APK नहीं।
- "100% bug-free" की गारंटी बिना वास्तविक फोन/host पर परीक्षण के संभव नहीं।

अगर आप चाहें तो अगले कदम में मैं आपको मोबाइल स्क्रीन पर एक-एक करके GitHub upload और Actions चलाने का तरीका बता सकता हूं।
