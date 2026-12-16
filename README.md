# فضاء العلوم — استايلات الفيديو 🎬

برنامج عمل فيديوهات قناة **فضاء العلوم** وقناة **وعي** بالكود، مجانًا وبدون حدود.

## الاستايلات
- **Clean Vector** — خلفية كريمي، شخصية بإيشارب برتقالي، كروت ملوّنة (`scenes/clean-waei`)
- **Kurzgesagt** — فضاء كحلي ونجوم وكوكب برتقالي (`scenes/kurz-waei`)
- **ورق مقصوص S11** — بصمة القناة الورقية (`scenes/ionic-vox-full.json`)

## الألوان
كحلي `#19398C` · برتقالي `#FF7A1B` · كريمي `#F5EEDC` · خط Baloo Bhaijaan 2

## التشغيل
المشاهد بتترندر بمحرك [explainer-video](https://github.com/doorlessai/explainer-video) (MIT):
```bash
git clone https://github.com/doorlessai/explainer-video.git
cd explainer-video && npm install
# انسخ مجلد المشهد داخل custom/ ثم:
bash skills/explainer-video/scripts/quick-render.sh custom/clean-waei/index.html out.mp4 9:16
```
ثم ركّب التعليق الصوتي بـ ffmpeg فوق مؤثرات الصوت.

فهم + تطبيق + متابعة 🔬
