# ATS Academy — Accounting Training & Assessment Portal

यो ATS Accounting Training का विद्यार्थीहरूका लागि बनाइएको responsive website prototype हो। यसलाई GitHub Pages मा राख्न मिल्ने गरी **एकै `index.html` फाइलमा** तयार गरिएको छ। कुनै programming package install गर्नुपर्दैन।

## 1. आफ्नो computer मा खोल्ने तरिका

1. `ATS-Academy-GitHub-Pages.zip` download गर्नुहोस्।
2. ZIP मा right-click गरेर **Extract All** गर्नुहोस्।
3. Extract भएको folder खोल्नुहोस्।
4. `index.html` मा double-click गर्नुहोस्। Chrome वा Edge मा website खुल्छ।

## 2. GitHub मा राखेर Live गर्ने तरिका

1. https://github.com खोल्नुहोस् र आफ्नो account मा sign in गर्नुहोस्।
2. माथि **New repository** मा क्लिक गर्नुहोस्।
3. Repository name मा `ats-accounting-training` लेख्नुहोस्।
4. Repository लाई **Public** छान्नुहोस् र **Create repository** क्लिक गर्नुहोस्।
5. नयाँ repository मा **Add file → Upload files** खोल्नुहोस्।
6. ZIP extract गरेको folder भित्रका `index.html`, `README.md` र `START-HERE.txt` फाइल upload गर्नुहोस्। **ZIP फाइल आफैँ upload नगर्नुहोस्।**
7. तल **Commit changes** क्लिक गर्नुहोस्।
8. Repository को **Settings → Pages** खोल्नुहोस्।
9. **Build and deployment** मा Source का लागि **Deploy from a branch** छान्नुहोस्।
10. Branch मा `main` र folder मा `/(root)` छानेर **Save** गर्नुहोस्।
11. GitHub Pages ले publish गरेपछि website यस्तो URL मा खुल्छ:

   `https://YOUR-GITHUB-USERNAME.github.io/ats-accounting-training/`

`YOUR-GITHUB-USERNAME` को ठाउँमा आफ्नो GitHub username राख्नुहोस्।

## 3. अहिले website मा के-के चल्छ?

- Premium responsive student dashboard
- विद्यार्थीको display name परिवर्तन गर्ने सुविधा
- पाँचवटा प्रारम्भिक प्रश्नबाट Basic वा Advanced level recommendation
- Basic का 30 र Advanced का 30 MCQ
- हरेक test मा प्रश्नहरूको क्रम random हुने
- 30 प्रश्नको navigation, answer selection र elapsed timer
- Automatic scoring र topic-wise result
- प्रत्येक प्रश्नको सही उत्तर र explanation हेर्ने सुविधा
- Test history र वास्तविक result बाट बनेको progress chart
- Tally, Excel, Accounting, VAT, Taxation र Auditing को topic tracking
- JSON backup download/restore र CSV export
- Desktop, tablet र mobile मा चल्ने responsive design

## 4. महत्त्वपूर्ण सीमा — यो अहिले Demo/Prototype हो

यो version मा विद्यार्थीको नाम र test history **हाल प्रयोग भइरहेको browser र device को local storage** मा मात्र सुरक्षित हुन्छ। अर्को विद्यार्थी, अर्को computer वा अर्को mobile मा data स्वतः share हुँदैन। अहिले secure login, cloud database, वास्तविक Admin account वा automatic cloud backup छैन।

वास्तविक विद्यार्थीको विवरण राख्नुअघि Supabase जस्तो backend जोडेर यी सुविधा बनाउनुपर्छ:

- प्रत्येक विद्यार्थीको छुट्टै सुरक्षित login
- Instructor/Admin को छुट्टै role र permission
- Cloud database मा student profile, test attempt र answer records
- Row Level Security (एक विद्यार्थीले अर्कोको private record नहेर्ने)
- Server-side scoring र exam controls
- Audit log, scheduled backup र data recovery

**यो demo मा वास्तविक गोप्य विद्यार्थी विवरण नराख्नुहोस्।** Public GitHub repository मा password, secret API key वा private student data upload नगर्नुहोस्।

## 5. Question bank बारे

यसमा 30 Basic र 30 Advanced sample questions छन्। प्रश्नहरू Tally, Excel, accounting, VAT, taxation र auditing का सामान्य अवधारणामा आधारित छन्। औपचारिक परीक्षा लिनुअघि ATS का accounting instructor ले प्रश्न, answer key र explanation जाँच गर्नुपर्छ। नेपालका tax/VAT नियम र दर परिवर्तन हुन सक्छन्; त्यसैले यो prototype लाई कानुनी वा करसम्बन्धी अन्तिम सल्लाहको रूपमा प्रयोग नगर्नुहोस्।
