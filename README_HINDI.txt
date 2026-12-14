HEY BUDDY AI - STARTER ANDROID PROJECT

यह source project है, APK नहीं।

इसमें:
- Hindi speech recognition और "Hey Buddy" phrase check
- WhatsApp / YouTube / Settings खोलना
- Device Admin अनुमति मिलने पर फोन लॉक करना
- कॉल के लिए Dialer खोलना (आप खुद Call दबाएँ)

महत्वपूर्ण सीमाएँ:
1. Android 12 में लगातार background listening हर फोन पर भरोसेमंद नहीं होती। Battery optimization और Android speech service इसे रोक सकते हैं।
2. यह ऐप सुरक्षित voice biometric authentication नहीं करता।
3. यह PIN/fingerprint bypass या अपने-आप फोन unlock नहीं कर सकता।
4. Incoming call answer/reject को सामान्य ऐप से भरोसेमंद तरीके से नियंत्रित नहीं किया जा सकता; इसके लिए default dialer role और अतिरिक्त Telecom implementation चाहिए।
5. पहली बार उपयोग में ऐप खोलकर Microphone अनुमति दें, फिर Screen Lock permission चाहें तो चालू करें, फिर Start दबाएँ।
6. Android की Device Admin अनुमति केवल स्क्रीन लॉक करने के लिए है। अनइंस्टॉल से पहले इसे Settings > Security > Device admin apps में बंद करना पड़ सकता है।

Build:
- Android Studio/AndroidIDE में project folder खोलें।
- JDK 17 और Android Gradle Plugin 8.2.2 compatible Gradle रखें।
- Gradle sync करें, फिर Build > Build APK(s) चुनें।
- यह project compile/build test नहीं किया गया है; पहले build errors आएँ तो उनका text साझा करें।
