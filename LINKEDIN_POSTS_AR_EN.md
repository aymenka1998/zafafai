# منشورات جاهزة للنشر على LinkedIn ووسائل التواصل (عربي + إنجليزي)

---

## 1. منشور LinkedIn (النسخة العربية — تقني واحترافي)

خلال الفترة الماضية عملت على تصميم وبناء مشروع سطح مكتب متكامل: **Zafaf Studio AI (v2.0.0)** — استوديو مونتاج أعراس شبه آلي يعمل **محلياً 100% بدون إنترنت** على Windows.

**لماذا بنيت هذا المشروع؟**
مصورو الأعراس يتعاملون مع 1 إلى 3 ساعات من الفيديو الخام في كل حفل، ومع ذلك لا يمكن رفع فيديوهات الأعراس الخاصة إلى أدوات الذكاء الاصطناعي السحابية بسبب حساسية الخصوصية.

**أبرز ما تم بناؤه هندسياً داخل التطبيق:**
- **ذكاء اصطناعي محلي عبر ONNX (بدون Python):** دمج نموذجي `CLIP Vision` و`YOLOS` محلياً لاقتراح تصنيف فصول الزفاف، كشف الأشخاص والعروسين والكعكة، واستبعاد اللقطات غير الصالحة — مع فحص سلامة `SHA-256` قبل تفعيل أي نموذج.
- **مزامنة إيقاع الموسيقى (AI Beat Sync):** محرك تحليل إيقاع `BPM` يضبط قصات التايملاين تلقائياً على ضربات الموسيقى.
- **إخراج 4K و9:16 بتسريع GPU (NVIDIA NVENC):** دعم تصدير `4K UHD` و`Reels 9:16` بالتأطير الذكي، ملفات ألوان `3D LUT (.cube)`، تثبيت الاهتزاز `VidStab`، عناوين عربية سينمائية، و`Sidechain Auto-Ducking` لخفض الموسيقى تلقائياً أثناء الكلام.
- **تكامل مع برامج المونتاج الكبرى:** تصدير مباشر للتايملاين بصيغ **Premiere Pro XML** و**DaVinci FCPXML** و**CMX 3600 EDL**.
- **هندسة سطح مكتب تجارية:** عزل كامل في Electron (`sandbox` + `contextIsolation` + `127.0.0.1` + Token Auth)، ترخيص مستقل بدون إنترنت بتشفير **Ed25519**، تغليف `NSIS Installer` و`Portable ZIP`، و**41 اختباراً آلياً ناجحاً** تغطي الأمان والتثبيت والترقية والتصدير.

التركيز في التصميم كان على الصدق الهندسي: مونتاج **شبه آلي** يمنح المصور تحكماً يدوياً كاملاً في القص والسرعة والترتيب مع توفير ساعات طويلة من الفرز الأولي دون مغادرة أي ملف لجهاز المستخدم.

**التقنيات:** Electron · React · Node.js · Express · FFmpeg (NVENC) · ONNX Runtime · CLIP & YOLOS · Sharp · Ed25519

#SoftwareEngineering #Electron #AI #ONNX #FFmpeg #VideoEditing #DesktopApp #NodeJS #React #ComputerVision

---

## 2. LinkedIn Post (English Version — Engineering Showcase)

Excited to share a deep-dive into **Zafaf Studio AI (v2.0.0)** — a standalone, **100% offline Windows desktop studio** I engineered for semi-automatic wedding video culling, beat-synced assembly, and GPU-accelerated mastering.

**The Problem:**
Wedding videographers routinely sift through 1–3 hours (`10GB–80GB`) of raw footage per event, yet cloud AI tools are a non-starter due to strict client privacy requirements.

**What I Built:**
- **Offline Local ONNX Vision (Zero Python):** Integrated quantized `CLIP Vision` and `YOLOS` directly inside Node.js (`onnxruntime-node`) for assistive wedding chapter suggestions, subject/cake detection, and smart **9:16 vertical auto-reframing** — protected by mandatory `SHA-256` integrity manifests and atomic rollback.
- **Audio VAD & Beat Sync Engine:** Multi-band speech activity detection plus a custom spectral-flux BPM & dynamic-programming beat tracker to snap cuts directly to musical bars.
- **Pro 4K GPU Mastering:** Automatic hardware encoder detection (**NVIDIA NVENC**, Intel QSV, AMD AMF), `4K UHD` & `9:16 Reels` output, `.cube` 3D LUT grading, 2-pass `VidStab` stabilization, Arabic/English SVG-to-PNG title overlays, seamless hierarchical `xfade` transitions, and true `sidechaincompress` audio auto-ducking.
- **NLE Interop:** One-click zero-reencode export to **Adobe Premiere Pro (`XML`)**, **DaVinci Resolve / FCPX (`FCPXML`)**, and **CMX 3600 (`EDL`)**.
- **Commercial Desktop Engineering:** Sandboxed Electron architecture (`127.0.0.1` + cryptographic session tokens + PII log redaction), offline `Ed25519` hardware-bound licensing, standalone NSIS + Portable ZIP packaging, and **41/41 passing automated tests** (unit, AI/4K, security/integration, and real Windows install/upgrade/uninstall verification).

Built with a human-in-the-loop philosophy: accelerating rough cuts locally while preserving complete editorial control and 100% footage privacy.

**Stack:** Electron · React 19 · Node.js · Express 5 · FFmpeg (NVENC) · ONNX Runtime · Transformers.js · Sharp · Ed25519

#SoftwareEngineering #ElectronJS #LocalAI #ONNX #FFmpeg #ComputerVision #DesktopDevelopment #FullStack #VideoTech

---

## 3. وصف مختصر للبورتفوليو / Behance / بطاقة مشروع (Project Card Summary)

**العربية:**
> **Zafaf Studio AI v2.0.0** — تطبيق سطح مكتب محلي لنظام Windows يعمل 100% بدون إنترنت لفرز ومونتاج فيديوهات الأعراس الطويلة باستخدام نماذج ONNX (`CLIP` و`YOLOS`)، مزامنة الإيقاع (`Beat Sync`)، إخراج `4K / 9:16` بتسريع `NVIDIA NVENC`، وتصدير مباشر إلى Premiere Pro وDaVinci Resolve.

**English:**
> **Zafaf Studio AI v2.0.0** — A 100% offline Windows desktop studio for AI-assisted wedding video culling, BPM beat-syncing, GPU-accelerated 4K/9:16 mastering (`NVENC`, 3D LUTs, Auto-Ducking), and Premiere/DaVinci XML/EDL export, backed by 41 automated tests and Ed25519 offline licensing.
