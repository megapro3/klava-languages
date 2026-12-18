# Klava language packs

Language packs for the Klava iOS keyboard (downloaded from inside the app).

Word lists are derived from [FrequencyWords](https://github.com/hermitdave/FrequencyWords) by Hermit Dave (OpenSubtitles), licensed CC BY-SA 4.0; the packs are shared under the same licence.

The Cantonese (yue) dictionary is derived from [rime-cantonese](https://github.com/rime/rime-cantonese) by CanCLID, licensed CC BY 4.0.

Dictionaries for the languages listed in `scripts/more_langs.py` of the app that come from Wikipedia and web corpora (cv, tt, ba, ka, sw and others) are derived from the [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download) (CC BY 4.0): D. Goldhahn, T. Eckart, U. Quasthoff, Building Large Monolingual Dictionaries at the Leipzig Corpora Collection, LREC 2012. The lists were filtered by alphabet and normalised.

The Japanese (ja) dictionary is derived from the [Mozc](https://github.com/google/mozc) open-source dictionary (`src/data/dictionary_oss`): BSD 3-Clause (Google Inc.), built on the NAIST and ICOT dictionaries (Nara Institute of Science and Technology, 2000–2003) and on the Okinawa dictionary (public domain). The full licence text is in `ja/LICENSE-Mozc.txt`. Entries were selected and re-ranked (`scripts/build_ja.py` in the app repository).

The Chinese (zh, zht) dictionaries use words and frequencies from [jieba](https://github.com/fxsjy/jieba) (MIT, Sun Junyi; licence in `zh/LICENSE-jieba.txt`), readings from [pypinyin](https://github.com/mozillazg/python-pinyin) (MIT) with its pinyin-data and phrase-pinyin-data, and, for traditional characters (zht), conversion with [OpenCC](https://github.com/BYVoid/OpenCC) (Apache 2.0).
