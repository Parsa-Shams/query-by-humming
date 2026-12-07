# فهرست مقاله‌های داوری‌شده و پرارجاع برای پیشینه پژوهش (Literature Review)

این سند شامل ۵ مقاله داوری‌شده و معتبر (از کنفرانس‌های `ACM SIGMOD`، `IEEE ICASSP` و `ISMIR`) در کنار مقاله اصلی پروژه است تا پشتوانه علمی بخش **پیشینه پژوهش** در گزارش نهایی پایان‌نامه و ارائه به استاد کاملاً محکم باشد.

---

## ۱. مبانی کلاسیک جستجوی موسیقی با زمزمه و هم‌ترازی زمانی (DTW)

### ۱) Warping Indexes with Envelope Transforms for Query by Humming
* **نویسندگان:** Yunyue Zhu, Dennis Shasha
* **محل و سال انتشار:** ACM SIGMOD International Conference on Management of Data (**SIGMOD 2003**)، صفحات ۱۸۱ تا ۱۹۲
* **DOI:** [https://doi.org/10.1145/872757.872780](https://doi.org/10.1145/872757.872780)
* **تعداد ارجاع (Citation):** **۲۹۷ ارجاع** (Semantic Scholar)
* **کاربرد در پایان‌نامه:** یکی از پایه‌ای‌ترین و پرارجاع‌ترین مقاله‌ها در حوزه QbH کلاسیک است. این مقاله نشان می‌دهد چرا هم‌ترازسازی زمانی پویا (**DTW**) برای تطبیق زمزمه با تغییرات سرعت ضروری است و چرا در مقیاس بزرگ با مشکل کندی جستجو روبه‌رو می‌شود (که انگیزه اصلی حرکت به سمت جستجوی برداری و `FAISS` در پروژه ماست).

---

## ۲. استخراج فرکانس پایه (F0 / Pitch Contour) در خط پایه و پیش‌پردازش

### ۲) pYIN: A Fundamental Frequency Estimator Using Probabilistic Threshold Distributions
* **نویسندگان:** Matthias Mauch, Simon Dixon
* **محل و سال انتشار:** IEEE International Conference on Acoustics, Speech and Signal Processing (**ICASSP 2014**)، صفحات ۶۵۹ تا ۶۶۳
* **DOI:** [https://doi.org/10.1109/ICASSP.2014.6853678](https://doi.org/10.1109/ICASSP.2014.6853678)
* **تعداد ارجاع (Citation):** **۵۲۵ ارجاع** (Semantic Scholar)
* **کاربرد در پایان‌نامه:** مرجع استاندارد و کلاسیک برای استخراج فرکانس پایه ($F_0$) از صدای تک‌صدای انسان (مثل زمزمه) که مستقیماً در **فاز اول (خط پایه `F0 + DTW`)** پروژه ما استفاده می‌شود.

### ۳) CREPE: A Convolutional Representation for Pitch Estimation
* **نویسندگان:** Jong Wook Kim, Justin Salamon, Peter Qi Li, Juan Pablo Bello
* **محل و سال انتشار:** IEEE International Conference on Acoustics, Speech and Signal Processing (**ICASSP 2018**)، صفحات ۱۶۱ تا ۱۶۵
* **DOI:** [https://doi.org/10.1109/ICASSP.2018.8461329](https://doi.org/10.1109/ICASSP.2018.8461329)
* **تعداد ارجاع (Citation):** **بیش از ۵۰۰ ارجاع** (Semantic Scholar / Google Scholar)
* **کاربرد در پایان‌نامه:** مرجع استاندارد یادگیری عمیق برای استخراج دقیق کانتور گام ($F_0$) با شبکه کانولوشنی که در خط لوله مدرن QbH و مقاله اصلی پروژه (`CHAD`) برای بازنمایی ملودی استفاده شده است.

---

## ۳. یادگیری متریک عمیق (Deep Metric Learning) و طیف‌نگار CQT

### ۴) ByteCover: Cover Song Identification via Multi-Loss Training
* **نویسندگان:** Xingjian Du, Zhesong Yu, Bilei Zhu, Xiaoou Chen, Zejun Ma
* **محل و سال انتشار:** IEEE International Conference on Acoustics, Speech and Signal Processing (**ICASSP 2021**)، صفحات ۵۵۱ تا ۵۵۵
* **DOI:** [https://doi.org/10.1109/ICASSP39728.2021.9414128](https://doi.org/10.1109/ICASSP39728.2021.9414128)
* **تعداد ارجاع (Citation):** **حدود ۴۵ تا ۵۰ ارجاع** (Google Scholar)
* **کاربرد در پایان‌نامه:** معماری مرجع در شناسایی نسخه بازخوانی (**CSI**) با استفاده از **CQT**، شبکه **ResNet** و آموزش چندهدفه (**Triplet / Metric Loss + Classification Loss**). از آنجا که در پروژه ما هم مسئله QbH به عنوان حالت خاصی از تطبیق ملودی و یادگیری متریک روی CQT مدل‌سازی می‌شود، این مقاله پل علمی مستقیم بین CSI و QbH است.

---

## ۴. مقاله‌های داوری‌شده مستقیم در حوزه Query-by-Humming عمیق

### ۵) A Semi-Supervised Deep Learning Approach to Dataset Collection for Query-by-Humming Task *(مقاله محوری پروژه)*
* **نویسندگان:** Amantur Amatov, Dmitry Lamanov, Maksim Titov, Ivan Vovk, Ilya Makarov, Mikhail A. Kudinov
* **محل و سال انتشار:** 24th International Society for Music Information Retrieval Conference (**ISMIR 2023**)، صفحات ۶۴۹ تا ۶۵۶
* **نمایه رسمی:** [DBLP / ISMIR 2023](https://dblp.org/rec/conf/ismir/AmatovLTVMK23) | [arXiv:2312.01092](https://arxiv.org/abs/2312.01092)
* **تعداد ارجاع (Citation):** **۶ ارجاع** (Google Scholar) / **۳ ارجاع** (Semantic Scholar)
* **کاربرد در پایان‌نامه:** مقاله اصلی و مبنای پیاده‌سازی دیتاست **CHAD** و مدل نیمه‌نظارت‌شده یادگیری متریک.

### ۶) ByteHum: Fast and Accurate Query-by-Humming in the Wild
* **نویسندگان:** Xingjian Du, Pei Zou, Mingyu Liu, Xia Liang, Minghang Chu, Bilei Zhu
* **محل و سال انتشار:** IEEE International Conference on Acoustics, Speech and Signal Processing (**ICASSP 2024**)، صفحات ۱۱۱۱ تا ۱۱۱۵
* **DOI:** [https://doi.org/10.1109/ICASSP48485.2024.10448117](https://doi.org/10.1109/ICASSP48485.2024.10448117)
* **تعداد ارجاع (Citation):** **۳ ارجاع** (Semantic Scholar)
* **کاربرد در پایان‌نامه:** نشان می‌دهد پژوهش‌های جدید (۲۰۲۴) نیز جایگزینی DTW با امبدینگ‌های عصبی مقاوم به تغییر گام را برای کاهش تاخیر جستجو در محیط واقعی دنبال می‌کنند.

---

## ۵. کدهای آماده BibTeX برای بخش مراجع پایان‌نامه

```bibtex
@inproceedings{zhu2003warping,
  author    = {Zhu, Yunyue and Shasha, Dennis},
  title     = {Warping Indexes with Envelope Transforms for Query by Humming},
  booktitle = {Proceedings of the 2003 ACM SIGMOD International Conference on Management of Data},
  year      = {2003},
  pages     = {181--192},
  doi       = {10.1145/872757.872780}
}

@inproceedings{mauch2014pyin,
  author    = {Mauch, Matthias and Dixon, Simon},
  title     = {pYIN: A Fundamental Frequency Estimator Using Probabilistic Threshold Distributions},
  booktitle = {2014 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year      = {2014},
  pages     = {659--663},
  doi       = {10.1109/ICASSP.2014.6853678}
}

@inproceedings{kim2018crepe,
  author    = {Kim, Jong Wook and Salamon, Justin and Li, Peter Qi and Bello, Juan Pablo},
  title     = {CREPE: A Convolutional Representation for Pitch Estimation},
  booktitle = {2018 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year      = {2018},
  pages     = {161--165},
  doi       = {10.1109/ICASSP.2018.8461329}
}

@inproceedings{du2021bytecover,
  author    = {Du, Xingjian and Yu, Zhesong and Zhu, Bilei and Chen, Xiaoou and Ma, Zejun},
  title     = {ByteCover: Cover Song Identification via Multi-Loss Training},
  booktitle = {2021 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year      = {2021},
  pages     = {551--555},
  doi       = {10.1109/ICASSP39728.2021.9414128}
}

@inproceedings{amatov2023chad,
  author    = {Amatov, Amantur and Lamanov, Dmitry and Titov, Maksim and Vovk, Ivan and Makarov, Ilya and Kudinov, Mikhail A.},
  title     = {A Semi-Supervised Deep Learning Approach to Dataset Collection for Query-by-Humming Task},
  booktitle = {Proceedings of the 24th International Society for Music Information Retrieval Conference (ISMIR)},
  year      = {2023},
  pages     = {649--656}
}

@inproceedings{du2024bytehum,
  author    = {Du, Xingjian and Zou, Pei and Liu, Mingyu and Liang, Xia and Chu, Minghang and Zhu, Bilei},
  title     = {ByteHum: Fast and Accurate Query-by-Humming in the Wild},
  booktitle = {2024 IEEE International Conference on Acoustics, Speech and Signal Processing (ICASSP)},
  year      = {2024},
  pages     = {1111--1115},
  doi       = {10.1109/ICASSP48485.2024.10448117}
}
```