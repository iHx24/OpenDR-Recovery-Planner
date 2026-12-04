# OpenDR-Recovery-Planner | مخطط التعافي من الكوارث

**v0.1.0 — Initial release** · MIT

Compare service recovery objectives with observed exercise results. A lightweight, bilingual, independent tool for security and IT teams.

## Features

- Service or system, Target RTO (minutes), Target RPO (minutes), Observed recovery time (minutes, optional), Observed data loss window (minutes, optional).
- Interactive records, calculated summaries, fictional examples, removal and reset.
- Arabic (RTL) and English interfaces; switching language preserves data.
- JSON report export and browser print.
- No dependencies, accounts, analytics, or external services required.

## Getting started

Open `index.html` in a modern browser, or enable GitHub Pages from `main` / `(root)`. Select the language, add a record, and export before closing the page. Examples are fictional and replace existing records after confirmation.

## Method and limitations

All values are minutes. Both targets must be met for a pass; an observed breach is a fail even if the other value is missing. RTO is recovery time; RPO is the acceptable data loss window. Results are planning aids, not proof of recoverability.

All records are in memory only. Do not enter customer data, secrets, logs or personal information. This is a planning aid, not a compliance audit, certification or professional assessment.

## العربية

قارن أهداف تعافي الخدمات بنتائج تمارين الاستعادة الفعلية. الأداة مجانية وتعمل من المتصفح باللغتين العربية والإنجليزية، مع تصدير JSON وطباعة التقارير.

جميع القيم بالدقائق. يجب تحقق الهدفين للنجاح؛ تجاوز أي هدف يعني الإخفاق حتى إن كانت القيمة الأخرى غير متوفرة. RTO زمن التعافي وRPO نافذة فقد البيانات المقبولة. النتائج للتخطيط وليست إثباتًا لقابلية التعافي.

البيانات مؤقتة وتُفقد عند إغلاق الصفحة أو تحديثها. لا تدخل معلومات سرية.

## Contributing

Report a reproducible issue or propose an improvement via GitHub. Test both languages, input validation, example records, calculations and JSON export. No confidential information in issues or pull requests.

## Background reference

- [NIST SP 800-34 Rev. 1](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final) — general background; this tool is not an official implementation or endorsement.

## Project status

Initial release. Adoption and impact have not been measured. AI-assisted initial implementation; further human review, real-world testing and maintenance are encouraged.

## License

MIT — see LICENSE.
