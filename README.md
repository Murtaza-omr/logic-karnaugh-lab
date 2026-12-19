# مختبر الدوائر المنطقية وخرائط كارناف | Logic Circuit & Karnaugh Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة كمبيوتر | Computer Engineering

🔗 المعاينة الحية / Live preview: https://murtaza-omr.github.io/logic-karnaugh-lab/

## العربية

مختبر حقيقي لتبسيط الدوال البولية يعمل بالكامل في المتصفح: خوارزمية Quine-McCluskey تستخرج التضمينات الأولية والأساسية، ثم تختار التغطية الدنيا الدقيقة (أقل حدود ثم أقل حرفيات) ببحث شامل — ليست تقريباً. من 2 إلى 6 متغيرات، مع حدود «لا يهم» X.

### الميزات الحقيقية
- **لوحة تحكم بارزة**: 9 مؤشرات محسوبة فعلياً من دالتك (حدود صغرى، تضمينات أولية/أساسية، حرفيات قبل/بعد، بوابات، نسبة الخفض).
- **ثلاث طرق إدخال**: نقر خلايا خريطة كارناف/جدول الحقيقة (0 ← 1 ← X)، أو أرقام Σm/Σd، أو تعبير بولي بمحلّل حقيقي (¬ · + ⊕ أقواس وتجاور).
- **صيغتان دنيتان**: SOP وPOS مع مقارنة حقيقية بالقياسية (حدود/حرفيات/بوابات/مداخل).
- **خريطة كارناف** بترتيب Gray الحقيقي حتى 5 متغيرات، مع نقاط ملوّنة لمجموعات التغطية.
- **مخطط بوابات** مرسوم من الصيغة الدنيا + كود Verilog/VHDL مولّد منها.
- **أمثلة حقيقية**: مقطع a في عارض 7 مقاطع، تصويت أغلبية 5 مداخل، حمل الجامع الكامل، كاشف أعداد أولية، إنذار حريق.
- حفظ تصاميم محلياً للمقارنة، تصدير JSON وCSV، سجل أحداث.
- **صابونة AI** 🔴: مساعد داخل المشروع يشرح ويقرأ نتيجتك الحالية، والأسئلة العامة تذهب لموقع صابونة.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل.

### طريقة الاستخدام
1. اختر عدد المتغيرات (2–6).
2. انقر خلايا الخريطة أو جدول الحقيقة، أو أدخل Σm/Σd، أو اكتب تعبيراً مثل `A·B + ¬C·D` واضغط «حوّل».
3. اقرأ الصيغة الدنيا SOP/POS وجدول التضمينات الأولية والأساسية.
4. انسخ كود Verilog/VHDL أو صدّر JSON/CSV، واحفظ التصميم للمقارنة.

## English

A real Boolean minimization lab running entirely in your browser: Quine-McCluskey extracts prime and essential implicants, then an exhaustive search picks the exact minimal cover (fewest terms, then fewest literals) — not an approximation. 2 to 6 variables, with don't cares.

### Real features
- **Prominent live dashboard**: 9 indicators computed from your function (minterms, prime/essential implicants, literals before/after, gates, reduction %).
- **Three input ways**: click Karnaugh/truth-table cells (0 → 1 → X), type Σm/Σd numbers, or write a Boolean expression with a real parser (¬ · + ⊕ parentheses, juxtaposition).
- **Both minimal forms**: SOP and POS, compared honestly against the canonical form (terms/literals/gates/inputs).
- **Karnaugh map** in true Gray order up to 5 variables, with coloured cover-group dots.
- **Gate diagram** drawn from the minimal SOP + generated Verilog/VHDL.
- **Real examples**: 7-segment segment a, 5-input majority voter, full-adder carry, prime detector, fire alarm.
- Local saved designs for comparison, JSON/CSV export, event log.
- **Sabouna AI** 🔴 assistant inside the project; general questions go to the Sabouna site.
- Fully bilingual Arabic RTL / English LTR.

### How to use
1. Pick the number of variables (2–6).
2. Click map/truth-table cells, enter Σm/Σd, or type an expression like `A·B + ¬C·D` and press Convert.
3. Read the minimal SOP/POS and the prime/essential implicant table.
4. Copy the Verilog/VHDL, export JSON/CSV, save the design to compare.

## التواصل | Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
