# LAB 38 — مختبر هندسة الميكاترونيكس والأنظمة المدمجة | Mechatronics & Embedded Systems Engineering Lab

مختبر جامعي تفاعلي ضمن **MURTAZA ENGINEERING & TECHNOLOGY LABS** — حسابات حقيقية في المتصفح، ثنائي اللغة عربي RTL/إنجليزي، مع مساعد صابونة AI ولوحة تحكم بـ14 مؤشراً حياً.

An interactive university lab in **MURTAZA ENGINEERING & TECHNOLOGY LABS** — real in-browser calculations, bilingual Arabic RTL/English, with Sabouna AI assistant and a 14-indicator live dashboard.

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA

- 🔗 المعاينة Live preview: https://murtaza-omr.github.io/lab-mechatronics-embedded/
- 📦 المستودع Repository: https://github.com/Murtaza-omr/lab-mechatronics-embedded
- 🏛️ المنصة الموحدة Unified labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
- 🌐 منصة المطور مرتضى Mortada Platform: https://murtaza-omr.github.io/

## الوحدات | Modules

1. **ADC/DAC وأخذ عيّنات** — LSB=Vref/2^N، كود مثالي floor مقصوص بتحذير تشبع، جهد مُكمّى وخطأ تكمية، خرج DAC، SNR تكمية مثالية 6.02N+1.76 dB موسومة مثالية، ENOB من SINAD مدخل، Nyquist (مع تحذير غموض طور/سعة عند fin=fs/2 بالضبط)، تردد alias بطيّ حقيقي، كسب فرط أخذ عيّنات 10·log10(OSR) موسوم.
2. **حساسات** — ثرمستور Beta بالاتجاهين (R من T وT من R)، RTD Pt100 بمعادلة Callendar–Van Dusen (بالحد التكعيبي لـT<0)، ربع جسر ويتستون بالصيغة الدقيقة (ΔR/R)/(4+2ΔR/R) مع عرض التقريب الخطي وفرقه، خلية حمل بحساسية mV/V وخرج mV عند الحمل.
3. **PWM ومحرك DC** — duty وجهد متوسط، تموّج تيار ΔI=V·D(1−D)/(L·f) موسوم نموذج مثالي (حالة مستقرة E≈D·V)، زمن ميت لانتقالين/نصف جسر كنسبة 2·td·f، خسائر تبديل تقريبية موسومة P≈½·V·I·(tr+tf)·f (مُصفّرة عند D=0/100% بلا انتقالات)، سرعة محرك تقريبية Kv·Vavg بلا حمل موسومة. مجالات عملية موثقة: f ‏1Hz–10MHz وL من 0.001mH، و2·td أو tr+tf بمقدار الدورة خطأ مجال.
4. **إنكودر وحركة** — PPR×4 quadrature، RPM من عدّات/بوابة زمنية، دقة زاوية، خطوات محرك خطوي × microstep، تقدم لولبي mm/rev ← دقة خطية وسرعة خطية.
5. **اتصالات** — UART (baud، بتات إطار قابلة: بيانات/تكافؤ/توقف 1/1.5/2 ← زمن إطار وإنتاجية إطارات/ث ومكافئ بايت = إطارات×بتات البيانات/8، يساوي بايت/ث فقط عند 8 بتات، وكفاءة)، I2C تقريبي موسوم (9 بت/بايت مع ACK + START/STOP)، SPI بزمن مثالي موسوم (بلا CS setup/hold أو فواصل)، CAN كلاسيكي بإطار قياسي 11-bit ببتات تقريبية موسومة 47+8n شاملة IFS قبل stuffing (الممتد 29-bit أكبر) وزمن إطار وحمل ناقل % تقريبي، مع تنبيه مميز عند طلب فوق 100% من السعة.
6. **مرشحات تقدير** — كالمان 1D تكراري حقيقي (Q,R,x0,P0، قياس ثابت أو منحدر، N خطوة ← K وP وتقدير ورسم تقارب)، مرشح مكمّل alpha لزاوية جيرو/مسرّع.
7. **طاقة مدمجة** — منظم خطي كفاءة وحرارة، buck بكفاءة مدخلة وتيار دخل، متوسط تيار نوم/نشاط بدورة عمل ← عمر بطارية بسعة mAh وعامل خفض موسوم، مكثف holdup: C=I·Δt/ΔV.
8. **CSV سجل حساس صارم** — ترويسة دقيقة `time_s,value` فقط، ≥5 صفوف بزمن متزايد بصرامة، رفض اقتباس/أعمدة زائدة/فراغات/نصوص/NaN، إحصاءات mean/std عيّني/min/max، انحدار انجراف drift/s وR² (غير معرّفة عند قيم ثابتة، لا تُعرض 0) وRMSE، ضوضاء = انحراف البقايا (n−2). العيّنة الافتراضية اصطناعية موسومة، مع رفع ملف ومسح وجدول ورسم.

تصدير CSV/JSON من لوحة التحكم: مدخلات ونتائج ونقاط CSV مع وحدة لكل قيمة، مصدر بيانات موسوم (مدخلات مستخدم قد تشمل قيم بداية تعليمية غير معدّلة/عيّنة اصطناعية)، حدود نماذج، علم صحة لكل قسم ومدخل يعكس قواعد المجال/العدد الصحيح فعلاً، أرقام سالبة تبقى رقمية والفواصل/الاقتباس آمنة مع تحييد حقن الصيغ للنصوص (بما فيه تجاوز المسافات/التاب والأحرف صفرية العرض U+200B). رفع CSV فاشل (>1MB/قراءة) لا يمسح البيانات السابقة المعروضة/المصدّرة. القيم الظاهرة عند فتح الصفحة قيم بداية تعليمية.

**Modules (English):** 1) ADC/DAC & sampling (LSB, clipped ideal code with saturation warning, labelled ideal SNR, ENOB from entered SINAD, Nyquist, true folded alias, labelled oversampling gain). 2) Sensors (Beta thermistor both ways, Pt100 Callendar–Van Dusen with cubic term below 0 °C, exact quarter bridge with linear-approx difference, load cell mV/V). 3) PWM & DC motor (labelled ideal ripple, dead-time share, labelled approx. switching loss, no-load Kv speed). 4) Encoder & motion (×4 quadrature, RPM from counts/gate, stepper × microstep, screw lead resolution/speed). 5) Comms (configurable UART frame with frames/s and byte-equivalent/s, labelled approx. I2C, labelled ideal SPI time, labelled approx. standard 11-bit classic CAN 47+8n incl. IFS before stuffing + approximate bus load). 6) Real recursive 1-D Kalman + complementary filter. 7) Embedded power (linear/buck, sleep/active battery life with labelled derating, holdup capacitor). 8) Strict sensor-log CSV statistics/drift/noise.

## طريقة الاستخدام | How to use

1. افتح رابط المعاينة — لوحة التحكم والعيّنة الاصطناعية الموسومة تعمل فوراً. / Open the preview — dashboard and labelled synthetic sample work immediately.
2. غيّر أي مدخل في الأقسام الثمانية؛ المؤشرات الأربعة عشر والرسوم الأربعة (تكمية ADC، تقارب كالمان، موجة PWM، CSV+انحدار) تتحدث فوراً، والمدخل غير الصالح يظهر خطأً ثنائي اللغة وقيمة «—» دون انهيار ودون بقاء قيم قديمة. / Change any input in the eight sections; the 14 indicators and four charts (ADC quantisation, Kalman convergence, PWM waveform, CSV+regression) update instantly, invalid input shows a bilingual error and “—” with no crash and no stale values.
3. الصق CSV بالصيغة المعلنة أو ارفع ملفاً (يبقى على جهازك) لتحليل سجل حساسك، أو امسحه أو أعد العيّنة الموسومة. / Paste CSV in the declared format or upload a file (stays on your device) to analyse your sensor log, clear it, or reload the labelled sample.
4. صدّر النتائج CSV/JSON من اللوحة، بدّل اللغة من الأعلى، واسأل صابونة AI (الكرة الحمراء) عن أي قسم — أسئلة المختبر تُجاب محلياً من بياناتك الحية والأسئلة العامة تُرسل لخدمتها. / Export CSV/JSON, switch language, and ask Sabouna AI (red ball) about any section — lab questions are answered locally from your live data, general questions go to her service.

## حدود النموذج | Model limits

نماذج تعليمية مثالية/تقريبية موسومة صراحة وحدودها موثقة داخل كل قسم — **تعليمي فقط: ليس تصميم منتج/PCB، ولا سلامة كهربائية، ولا مطابقة EMC أو أي كود.** محوّل مثالي بلا INL/DNL؛ Beta تقريب حول T0؛ تموّج PWM (E≈D·V حالة مستقرة) وخسائر تبديل وسرعة Kv موسومة؛ زمن SPI مثالي موسوم؛ بتات I2C/CAN القياسي 11-bit تقريبية قبل stuffing/التحكيم؛ كفاءة buck وعامل خفض البطارية مدخلان منك.

Labelled ideal/approximate educational models with limits documented in each section — **educational only: not product/PCB design, not electrical safety, not EMC or code compliance.** Ideal converter without INL/DNL; Beta approximation around T0; PWM ripple (steady-state E≈D·V), switching loss and Kv speed labelled; SPI time labelled ideal; I2C/standard 11-bit CAN bit counts approximate before stuffing/arbitration; buck efficiency and battery derating are your inputs.

المراجع في `docs/REFERENCES.md` (Bolton، Horowitz & Hill، Kester/Analog Devices، Kalman 1960، Callendar–Van Dusen/IEC 60751 مفاهيم فقط).

## التواصل | Contact

Instagram: [@hd34](https://instagram.com/hd34) · Phone/WhatsApp: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المطور مرتضى / Developer Mortada** — رخصة MIT، انظر `LICENSE`.
