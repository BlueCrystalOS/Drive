# Team Vision - Arabic-Indic Digit Recognition

مشروع للتعرّف على الأرقام العربية-الهندية (٠-٩) باستخدام نموذجين:
- **Custom CNN** (`cnn_model.py`, `best_cnn.pth`)
- **Transfer Learning** (ResNet18 / MobileNetV2) عبر `tl_model.py` و`train_transfer.py`

ويشمل واجهة Streamlit للمقارنة (`app.py`) وأدوات تجهيز البيانات (`Arabic_digits/src/prepare_dataset.py`).

## هيكل المشروع

```text
Team-vision_project-main/
├── app.py                         # واجهة Streamlit للمقارنة والتنبؤ
├── cnn_model.py                   # تعريف/تحميل نموذج CNN المخصص
├── tl_model.py                    # نموذج TL + DigitClassifier للاستدلال
├── train_transfer.py              # تدريب/تقييم نماذج Transfer Learning
├── predict.py                     # اختبار سريع لصورة رقم واحد (TL checkpoint)
├── requirements.txt               # تبعيات المشروع
├── best_cnn.pth                   # Checkpoint لنموذج CNN
├── cnn_metrics.json               # مقاييس CNN
├── history.csv                    # تاريخ تدريب CNN
├── cnn_confusion_matrix.png
├── cnn_curves.png
├── Custom_CNN.ipynb
├── transfer_learning_colab.ipynb
└── Arabic_digits/
    ├── src/prepare_dataset.py     # تجهيز/تقسيم/معاينة dataset
    ├── Full_line/                 # عينات صور كاملة للاختبار في الواجهة
    └── custom_dataset/            # صور أرقام مقسمة حسب الفئة 0..9
```

## التثبيت

```bash
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## تشغيل واجهة المقارنة (Streamlit)

من جذر المشروع:

```bash
streamlit run app.py
```

- الواجهة تقارن بين Custom CNN وResNet18/MobileNetV2 (إن توفرت checkpoints الخاصة بها).
- مسارات نماذج TL المتوقعة:
  - `runs/resnet18/best_model.pt`
  - `runs/mobilenet_v2/best_model.pt`
- يمكن تفعيل خيار Demo في الواجهة فقط لتجربة الـ UI عند غياب checkpoints (نتائج عشوائية غير صالحة للتقرير).

## تدريب Transfer Learning

تنسيق البيانات المطلوب:

```text
data/
  train/0..9
  val/0..9
  test/0..9
```

أوامر التدريب:

```bash
# فحص سريع بدون بيانات حقيقية
python train_transfer.py --smoke-test

# تدريب فعلي
python train_transfer.py --data-dir data --arch resnet18 --out-dir runs/resnet18
python train_transfer.py --data-dir data --arch mobilenet_v2 --out-dir runs/mobilenet_v2
```

المخرجات داخل مجلد `--out-dir`: `best_model.pt`, `metrics.json`, `history.json`, `training_curves.png`, `confusion_matrix.png`.

## اختبار سريع لنموذج TL

```bash
python predict.py --checkpoint runs/resnet18/best_model.pt --image path/to/digit.png
```

## تجهيز البيانات

```bash
python Arabic_digits/src/prepare_dataset.py prepare \
  --train_src path/to/madbase_train path/to/custom_dataset \
  --test_src path/to/madbase_test \
  --out data/processed
```

السكربت يولّد `train/val/test` بصيغة موحدة (28x28, رمادي، رقم أسود على خلفية بيضاء) مع `manifest.csv` و`meta.json`.

## ملاحظات

- تأكد من توحيد قطبية الصور بين التدريب والاستدلال (لا يتم عكس الألوان تلقائيًا داخل نماذج TL).
- ملفات `runs/` الخاصة بتدريب TL لا تُولّد إلا بعد تشغيل التدريب.
- `best_cnn.pth` و`cnn_metrics.json` موجودان لنتائج نموذج CNN الحالي.
