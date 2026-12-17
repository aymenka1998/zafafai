# Zafaf Studio AI (v2.0.0) — دراسة حالة مشروع (Portfolio Case Study)

> **تطبيق سطح مكتب مستقل لنظام Windows (64-bit) يعمل محلياً 100% بدون إنترنت لمونتاج وفرز فيديوهات الأعراس الطويلة بمساعدة نماذج ONNX المحلية وتسريع كرت الشاشة (GPU NVENC).**

---

## 1. المشكلة (The Challenge)
يواجه مصورو ومنتجو أفلام الأعراس تحدياً يومياً عند التعامل مع تسجيلات حفلات تمتد من **1 إلى 3 ساعات** (بحجم `10GB – 80GB`):
* استهلاك ساعات طويلة في فرز اللقطات المهزوزة أو الضبابية أو المظلمة يدوياً قبل بدء المونتاج الإبداعي.
* **حساسية الخصوصية المطلقة** في الأعراس العربية؛ إذ يرفض معظم العملاء رفع فيديوهات حفلاتهم إلى أدوات الذكاء الاصطناعي السحابية (Cloud AI).
* الحاجة إلى جسر سريع ينتج مسودة مونتاج متماسكة قابلة للتعديل اليدوي أو التصدير المباشر إلى **Adobe Premiere Pro** و**DaVinci Resolve**.

---

## 2. الحل الهندسي (The Solution)
قمت بتصميم وبناء **Zafaf Studio Desktop v2.0.0** كتطبيق Windows مستقل بالكامل (`NSIS Installer` + `Portable ZIP`) لا يتطلب تثبيت Node.js أو Python أو FFmpeg لدى المستخدم، ويجمع بين:

### أ. محرك تحليل متعدد الوسائط محلي 100% (Offline Multi-Modal AI)
* **تحليل بصري وحركي محلي (FFmpeg + CV):** قياس الحدة (`Laplacian Variance`)، التعريض والإضاءة، التباين، ثبات الحركة، واكتشاف نقاط تغير المشاهد مع استهلاك ثابت ومنخفض للذاكرة.
* **نماذج ONNX العصبية المحلية (بدون Python عبر `onnxruntime-node`):**
  * **`CLIP Vision (q8 ONNX)`:** اقتراح تصنيف فصول الزفاف (التحضيرات، الزفة، المراسم، البورتريه، الرقص، الكعكة)، وتقدير الجمالية البصرية، واستبعاد اللقطات غير الصالحة.
  * **`YOLOS (q8 ONNX)`:** كشف الأشخاص والعروسين والكعكة وتحديد مركز الكادر (`subjectCenterX/Y`) لتوجيه القص العمودي الذكي **9:16 Reels**.
  * **حماية سلامة النماذج:** التحقق الإلزامي ببصمات `SHA-256` (`models_manifest.json`) مع تراجع آلي يحمي النموذج السابق عند استيراد أي حزمة غير سليمة.
* **ذكاء صوتي ومزامنة الإيقاع (`Beat Sync`):** تحليل صوتي متعدد النطاقات لالتقاط لحظات الكلام والمراسم (`VAD`)، ومحرك قياس إيقاع الموسيقى (`BPM` + Dynamic Programming Beat Tracking) لمزامنة قصات التايملاين مع ضربات الموسيقى.

### ب. استوديو مونتاج شبه آلي ومحرك إخراج احترافي (4K GPU Mastering + NLE)
* **تحكم بشري كامل:** معاينة التايملاين المقترح، تعديل نقاط القص (`Trim In/Out`)، تقسيم اللقطات (`Split`)، تراجع/إعادة (`Undo/Redo`)، التحكم بالسرعة (`0.5x – 2x`)، كتم الصوت، تثبيت الاهتزاز (`VidStab 2-Pass`)، وإعادة ربط الملفات المفقودة (`Relink`).
* **تصدير MP4 احترافي:** دعم حتى **4K UHD (3840×2160)** و**Reels 9:16 (AI Auto-Reframe)** بمعدلات `24–60fps` بترميز `H.264 / H.265` مع تسريع تلقائي لكرت الشاشة (**NVIDIA NVENC / Intel QSV / AMD AMF**)، دعم **3D LUT (`.cube`)**، عناوين افتتاحية عربية/إنجليزية وشعار استوديو عبر `sharp`، انتقالات هرمية سلسة (`xfade`)، وخفض تلقائي ذكي للموسيقى أثناء الكلام (`Sidechain Auto-Ducking`).
* **تكامل مع برامج المونتاج الاحترافية:** تصدير مباشر للتايملاين بدون إعادة ضغط إلى **Adobe Premiere Pro (`.xml`)** و**DaVinci Resolve / Final Cut Pro (`.fcpxml`)** و**CMX 3600 (`.edl`)**.

### ج. جاهزية تجارية وأمنية لسطح المكتب (Commercial Desktop Engineering)
* **عزل وأمان صارم:** `contextIsolation: true`، `nodeIntegration: false`، `sandbox: true`، خادم محلي مقيد بـ `127.0.0.1` فقط مع مصادقة `Session Token` عشوائية وقائمة مسارات مسموحة (`Path Allowlist`) وتعتيم تلقائي للبيانات الشخصية في سجلات الدعم.
* **ترخيص مستقل بدون إنترنت (`Offline Ed25519`):** تحقق غير متماثل مرتبط ببصمة الجهاز (`SHA-256 Machine ID`) مع فترة تجريبية محلية وضمان وصول دائم لمشاريع العميل المحفوظة.
* **فصل البيانات والتعافي من الأعطال:** حفظ ذري للمشاريع داخل `%APPDATA%`، استعادة المهام المتوقفة، وإلغاء آمن لشجرة عمليات FFmpeg.

---

## 3. المعمارية التقنية (System Architecture)

```mermaid
flowchart LR
  UI["React 19 + Vite + Tailwind\n(Sandboxed Electron Renderer)"] <-->|"Localhost 127.0.0.1\n+ Session Token"| API["Express 5 Local Backend\n(Node.js)"]
  API --> CV["FFmpeg / FFprobe\nVisual CV + Spectral Audio VAD"]
  API --> ONNX["Local ONNX Runtime\nCLIP Vision + YOLOS (SHA-256 Verified)"]
  API --> BEAT["Beat & BPM Detector\n(Onset + DP Beat Grid)"]
  API --> EXP["Mastering Engine\n4K / 9:16 + NVENC GPU + LUT3D + Auto-Ducking"]
  API --> NLE["NLE Exporter\nPremiere XML / FCPXML / EDL"]
  API --> LIC["Offline Ed25519 License\n+ Atomic Project Store (%APPDATA%)"]
```

---

## 4. التقنيات المستخدمة (Tech Stack)
* **Desktop & Frontend:** Electron, React 19, Vite, Tailwind CSS, Lucide Icons
* **Local Backend & Media:** Node.js, Express 5, FFmpeg / FFprobe (`h264_nvenc`, `hevc_nvenc`, `lut3d`, `vidstab`, `sidechaincompress`, `xfade`), Sharp
* **Local AI / Signal Processing:** `@huggingface/transformers`, `onnxruntime-node` (`CLIP ViT-B/32 q8`, `YOLOS-Tiny q8`), Spectral Flux Beat Tracking
* **Packaging & QA:** `electron-builder` (NSIS + Portable ZIP), Authenticode Signing Pipeline, Automated Unit / AI / Integration / Windows Install Verification

---

## 5. نتائج الأداء والاختبارات الموثّقة (Verified Engineering Metrics)
* **إجمالي الاختبارات الآلية الناجحة:** **41 / 41 اختباراً (0 فشل)** تشمل:
  * **15 اختبار وحدة:** الترخيص غير المتماثل `Ed25519`، التحقق من بصمة ONNX `SHA-256` والتراجع الآلي، تعتيم سجلات الدعم، وتوحيد الإصدار.
  * **13 اختبار تكامل وأمان:** عزل `127.0.0.1`، رفض `401/403`، المسارات العربية الطويلة، الملفات التالفة، الإلغاء الآمن، نقص مساحة القرص `507`، وإعادة ربط الملفات المفقودة.
  * **7 اختبارات ذكاء اصطناعي وإخراج:** تشغيل `CLIP + YOLOS` محلياً بدون إنترنت، اكتشاف إيقاع `119.4 BPM` بدقة `99%`، تصدير `XML/FCPXML/EDL`، وإخراج `4K UHD` و`9:16 Reels` بتسريع `NVIDIA NVENC`.
  * **6 اختبارات تحقق لحزمة Windows:** تدقيق نظافة الحزمة، مطابقة `SHA-256`، تشغيل النسخة المحمولة من مسار عربي (`~1.85s` زمن إقلاع)، تثبيت NSIS صامت، ترقية محاكاة، وإلغاء تثبيت نظيف مع حفظ بيانات المشاريع.

---

## 6. الشفافية الهندسية (Honest Scope)
تم تصميم المشروع بوضوح مهني كامل: جميع التصنيفات والدرجات **تقديرية مساعدة** لتسريع المونتاج شبه الآلي ولا تغني عن المراجعة البشرية قبل تسليم العميل، ولا يدّعي التطبيق التعرف على هوية الأشخاص أو تحويل الكلام إلى نص، كما أن مسار تدريب النماذج مفصول خارجياً بالكامل حفاظاً على خصوصية العملاء.
