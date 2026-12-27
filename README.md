# Hero Watch 7.0

**Investigate signs of cryptocurrency mining on Windows**  
فحص مؤشرات تعدين العملات الرقمية على ويندوز

[Download for Windows x64 · تحميل البرنامج](https://github.com/sabryadham494-ship-it/Hero-Watch/releases/latest/download/HeroWatch.exe)   ·   [Release notes · الإصدار](https://github.com/sabryadham494-ship-it/Hero-Watch/releases/tag/v7.0.0)   ·   [English](#english)   ·   [العربية](#العربية)

![Hero Watch interface with illustrative data](Hero-Watch.png)

*Interface preview with sample data · معاينة الواجهة ببيانات تجريبية*

## English

If the CPU is busy while the PC is idle, start with **Scan processes**. Select a result and open **Evidence**. Where does the file live? What command launched it? Do you recognize the publisher? If the process returns after a reboot, check **Startup**.

For a suspicious download or Office document, use **Choose files**. **Full system scan** checks all ready drives. Hero Watch runs YARA-X rules locally and inspects Office macros. Legitimate files can trigger a match, and protected processes or inaccessible files can leave gaps.

Save your results before choosing **Run as administrator**. The new window starts fresh. Repeat the scan there if you need wider access. Only use **Quarantine** after checking the file. **Entry backups** lets you restore removed startup entries, services and scheduled tasks.

HeroWatch.exe includes .NET 10 and third-party notices for Windows x64.

## العربية

لو سايب الجهاز من غير شغل والمعالج لسه مشغول، ابدأ بـ **Scan processes**. اختار النتيجة وافتح **Evidence**. بص على مكان الملف، والأمر اللي شغّله، واسم الناشر. لو البرنامج بيرجع كل ما تفتح الجهاز، راجع **Startup**.

لو شاكك في مستند أوفيس أو ملف نزّلته، اختاره من **Choose files**. مش لازم تفحص الجهاز كله عشان ملف واحد. ولو محتاج تراجع كل الدرايفات الجاهزة، استخدم **Full system scan**.

البرنامج بيفحص الماكرو وبيشغّل قواعد YARA-X على جهازك. ممكن ملف سليم يطابق قاعدة، وممكن ويندوز يمنع قراءة ملفات أو عمليات محمية. راجع التفاصيل قبل ما تعزل الملف بـ **Quarantine**.

احفظ النتايج قبل ما تضغط **Run as administrator** لأن البرنامج هيفتح نافذة جديدة وهتحتاج تعيد الفحص. لو شلت خدمة أو مهمة مجدولة أو بند من بدء التشغيل وعايز ترجّعه، افتح **Entry backups**.

شغّل HeroWatch.exe على ويندوز ٦٤ بت. ‎.NET 10 موجود جوّه الملف.

## Verify the download · التحقق من الملف

This build is unsigned. The checksum checks that the file matches this release. It does not verify publisher identity. Windows may prompt before opening the file. The app can unpack runtime components to your temporary folder.
 
النسخة دي غير موقّعة رقميًا. بصمة الملف بتساعدك تتأكد إن النسخة اللي نزّلتها مطابقة للإصدار، لكنها ما بتثبتش هوية الناشر. البرنامج ممكن يفك مكونات تشغيل في مجلد الملفات المؤقتة.

~~~powershell
Get-FileHash .\HeroWatch.exe -Algorithm SHA256
~~~

~~~text
d027e18d8a09487d620cea648d4ad8c44804ad30a49ac256e99645094a466566
~~~
