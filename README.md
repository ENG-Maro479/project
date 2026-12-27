تمام، سأبدأ تنفيذ الـ prompt بالكامل على مراحل، من غير تقديم كود جاهز كامل ومن غير أسئلة زائدة.

**Stage 1 — فهم الكود**

```cpp
struct Matrix {
    int rows;
    int cols;
    float real[100][100];
    float imag[100][100];
};
```

- `rows` عدد الصفوف، و`cols` عدد الأعمدة.
- `real[i][j]`: الجزء الحقيقي للعنصر.
- `imag[i][j]`: الجزء التخيلي لنفس العنصر.
- العنصر المركب `a + bi` يُخزن: `real=a`, `imag=b`.
- دالة `readMatrix()` تقرأ النص داخل الأقواس، تفصل الصفوف عند `;`، والعناصر عند المسافات، وتستدعي `readNumber()`.

مثال:

```cpp
[1 -2.5;4 5.2]
```

يصبح:

```text
rows = 2
cols = 2
real[0][0] = 1
real[0][1] = -2.5
real[1][0] = 4
real[1][1] = 5.2
```

كل عناصر `imag` تكون `0` للأرقام الحقيقية.

- `Matrix &mat` مرجع، لذلك تعديل `mat.rows` أو العناصر يغيّر المصفوفة الأصلية.
- `const Matrix &A` مرجع readonly؛ نقرأ `A` من غير تعديلها.
- `bool` ترجع `true` عند نجاح العملية و`false` عند الفشل.

لا نكرر تعريف `Matrix` في أكثر من ملف؛ نستخدم ملف Header مشترك بعد توافق Member 1:

```cpp
#include "matrix.h"
```

الملف الأفضل بصريًا يكون هو كود العضو الأول، وتعريف `Matrix` والتوقيعات المشتركة في `matrix.h`.

**Stage 2 — تنظيم الملفات**

المشروع المنظم بيكون:

```text
matrix.h
mat_str.cpp
multiply.cpp
test_multiply.cpp
```

- `matrix.h`: تعريف `Matrix` وتوقيعات الدوال فقط.
- `mat_str.cpp`: دوال قراءة الأرقام والمصفوفة اللي كتبها Member 1.
- `multiply.cpp`: تنفيذ `multiplyMatrix()` و`powerMatrix()`.
- `test_multiply.cpp`: برنامج الاختبار المستقل واحتواء `main()` الخاص به.

لا نضع `main()` في `multiply.cpp` أو `mat_str.cpp`.

يجب أن يكون في `matrix.h` Header Guard:

```cpp
#ifndef MATRIX_H
#define MATRIX_H

struct Matrix {
    int rows;
    int cols;
    float real[100][100];
    float imag[100][100];
};

#endif
```

هذا يمنع تكرار تعريف الـ `struct` لو الـ Header دخل أكتر من ملف.

**Stage 3 — multiplication**

التوقيع المقترح:

```cpp
bool multiplyMatrix(const Matrix &A, const Matrix &B, Matrix &result);
```

الشرط:

```cpp
A.cols == B.rows
```

حينها:

```text
result.rows = A.rows
result.cols = B.cols
```

الصيغة المركبة:

```text
(a + bi)(c + di) =
(ac - bd) + (ad + bc)i
```

السكلتون التعليمي فقط:

```cpp
bool multiplyMatrix(const Matrix &A, const Matrix &B, Matrix &result) {
    if (A.cols != B.rows) {
        return false;
    }

    result.rows = A.rows;
    result.cols = B.cols;

    // init result[i][j] = 0
    // loop i, then j, then k
    // accumulate real and imag
}
```

قواعد التنفيذ:

- `i`: صف عنصر الـ result.
- `j`: عمود عنصر الـ result.
- `k`: العناصر المستخدمة لحساب العنصر `result[i][j]`.
- الأول تهيئة كل عنصر لـ 0.
- الحقيقي: `result.real[i][j] += A.real[i][k] * B.real[k][j] - A.imag[i][k] * B.imag[k][j]`.
- التخيلي: `result.imag[i][j] += A.real[i][k] * B.imag[k][j] + A.imag[i][k] * B.real[k][j]`.

لا نكتب في `A` أو `B` إطلاقًا.

**Stage 4 — power**

التوقيع المقترح:

```cpp
bool powerMatrix(const Matrix &base, int exponent, Matrix &result);
```

قبل التشغيل:

- المصفوفة يجب أن تكون مربعة: `base.rows == base.cols`.
- الأس عدد صحيح موجب.
- نمنع الأس `0` و`-2` والكسور والنصوص والمفتقد.

للأس الصحيح، نvalidate النص قبل تحويله لـ `int`. سبب ذلك أن تحويل `2.5` إلى `int` قد يعطي `2` بدون إنذار.

تكرار الضرب:

```text
power 1: result = base
power 2: result = base × base
power 3: result = (base × base) × base
```

نستخدم مصفوفة مؤقتة ولا نكتب في `base`.

**Stage 5 — errors**

كل العمليات الرياضية ترجع `bool`:

- `false`: الأبعاد غير متوافقة أو الأس غير صالح أو المصفوفة غير صالحة.
- `true`: العملية نجحت.

Member 5 وحده يطبع `ERROR` مرة واحدة. بقية الأعضاء لا يطبعون رسائل تشغيل عند فشل العملية.

**Stage 6 — test_multiply.cpp**

الملف المستقل يحتوي:

- `main()` واحد.
- استخدام `readMatrix()` لاختبارات الإدخال.
- استدعاء دوالك.
- expected وactual matrices.
- مقارنة القيم بحساب توسيع بسيط:

```cpp
if (absolute(actual - expected) > 0.0001)
```

نقارن `real` و`imag` منفصلين.

18 test categories المطلوبة، مع الأمثلة الرسمية:

```text
[1 -2.5;4 5.2] ^ 2
[-9 -15.5;24.8 17.04]
```

ضرب المصفوفة غير المتوافقة يرجع `ERROR`.

**Stage 7 — Visual Studio**

- أنشئ مشروع Console في Visual Studio Community.
- أضف `matrix.h` إلى Header Files.
- أضف `mat_str.cpp` و`multiply.cpp` و`test_multiply.cpp` إلى Source Files.
- في tests compile كل ملفات المصدر معًا.
- للربط مع برنامج final: لا تضف `test_multiply.cpp` لأن به `main()` آخر.
- أخطاء الـ `redefinition` تعني `Matrix` متكرر؛ أخطاء الـ `LNK2001` تعني دالة تم الإعلان عنها ولم تُنفذ أو ملف التنفيذ غير مضاف للمشروع.
- إذا النتيجة خاطئة، اطبع عناصر `real` و`imag` فقط كخطوة debug وافحص loops وترتيب الأجزاء المركبة.

**Stage 8 — integration**

```cpp
bool multiplyMatrix(const Matrix &A, const Matrix &B, Matrix &result);
bool powerMatrix(const Matrix &base, int exponent, Matrix &result);
```

Member 5 يستدعيهم بهذا الشكل:

```cpp
if (!multiplyMatrix(A, B, result)) {
    // print ERROR
}
```

ولو النتيجة ممكن أن تكون فشلًا، لا يطبقها Member 5 كـ Matrix صالح.

تقريبًا: Division responsibility:

```text
A / B = A × inverse(B)
```

ده من مسؤولية Member 5 فقط؛ أنت تمهد له بـ `multiplyMatrix()` الناجحة.

**Stage 9 — presentation**

الشرح في الدقيقة الواحدة إلى دقيقة ونصف:

- مسؤولياتي: الضرب والقوة والأرقام المركبة والتحقق.
- لضرب مصفوفتين لازم `A.cols == B.rows`.
- النتيجة أبعادها `A.rows × B.cols`.
- ثلاثة loops: صف، عمود، تجميع.
- الحساب المركب يستخدم `ac-bd` و`ad+bc`.
- القوة تتكرر بمصفوفة مؤقتة وتستدعي `multiplyMatrix()`.
- الأس كله مفحوص قبل التحويل.
- الاختبارات separate وPASS/FAIL.
