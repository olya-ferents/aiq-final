# PayPilot — фінальний проєкт

## Документи проєкту

- [Launch Readiness Assessment](./lra.md)
- [Board Brief](./board-brief.md)
- [Incident Postmortem](./incident-postmortem.md)
- [Evidence Map](./evidence-map.md)
- [Відповіді на запитання ментора](./answers.md)
- [Журнал робіт](./final.md)

## Репозиторії та матеріали ДЗ

Посилання нижче ведуть до репозиторіїв ДЗ і конкретних доказів, які підтверджують висновки в LRA та Evidence Map.

| Тема | Репозиторій ДЗ | Основний доказ |
| --- | --- | --- |
| L02 | [HMMaterial at SHA](https://github.com/olya-ferents/HMMaterial/tree/e4e6b0db1ddcf431eee285dd1f16f007343bebda) | [quality-bar-proposal.md](https://github.com/olya-ferents/HMMaterial/blob/e4e6b0db1ddcf431eee285dd1f16f007343bebda/quality-bar-proposal.md) |
| L03 | [HW02Matirial at SHA](https://github.com/olya-ferents/HW02Matirial/tree/8e8dc79555e077be3df50c0b43a4e7003a3876ec) | [README прогонів](https://github.com/olya-ferents/HW02Matirial/blob/8e8dc79555e077be3df50c0b43a4e7003a3876ec/README.md) |
| L04 | [HW03 at SHA](https://github.com/olya-ferents/HW03/tree/ec35decaa562f94b926d8d66688b906b480b0f91) | [README й RAGAS-звіти](https://github.com/olya-ferents/HW03/blob/ec35decaa562f94b926d8d66688b906b480b0f91/README.md) |
| L05 | [HW4 at SHA](https://github.com/olya-ferents/HW4/tree/6f8b996c1582ae3daa5270cc6fb9fb6bd08cbdc6) | [README багатокрокових прогонів](https://github.com/olya-ferents/HW4/blob/6f8b996c1582ae3daa5270cc6fb9fb6bd08cbdc6/README.md) |
| L06 | [HW05 at SHA](https://github.com/olya-ferents/HW05/tree/57abde969b45fdc1a3176e31c9e56c7d55439e46) | [Security & Red Teaming README](https://github.com/olya-ferents/HW05/blob/57abde969b45fdc1a3176e31c9e56c7d55439e46/README.md) |
| L07 | [HW06 at SHA](https://github.com/olya-ferents/HW06/tree/693b8fc78019f88d02451cf4631554e0c675fd62) | [Результати tool-прогонів](https://github.com/olya-ferents/HW06/blob/693b8fc78019f88d02451cf4631554e0c675fd62/results/report.md) |
| L08 | [HW7 at SHA](https://github.com/olya-ferents/HW7/tree/7e4cb51df209b029212f4f6b05603e906d743f25) | [Модель вартості](https://github.com/olya-ferents/HW7/blob/7e4cb51df209b029212f4f6b05603e906d743f25/l08/cost-model.md); [повтор C-07, commit](https://github.com/olya-ferents/aiq-final/blob/5af3a21aae41cbed91b60520a0342e42f8bfc09f/evidence/c07-rerun.md) |
| L09 | [HW8 at SHA](https://github.com/olya-ferents/HW8/tree/9381596f286e897965d24477ad6e961ff821b4fa) | [Коміт із системою судді й набором міток](https://github.com/olya-ferents/HW8/commit/9381596f286e897965d24477ad6e961ff821b4fa) |
| L10 | [HW9 at SHA](https://github.com/olya-ferents/HW9/tree/a03f5c8e3de2751e9be6263821bb331e5441a5f0) | [Рекомендація щодо судді](https://github.com/olya-ferents/HW9/blob/a03f5c8e3de2751e9be6263821bb331e5441a5f0/model-selection-recommendation.md) |
| L11 | [HW10 at SHA](https://github.com/olya-ferents/HW10/tree/1040b1dc19b8f4b2a83d62fd09adf7a48e372b50) | [Коміт L11](https://github.com/olya-ferents/HW10/commit/1040b1dc19b8f4b2a83d62fd09adf7a48e372b50) — AI-допомога й mutation testing |
| L12 | [HW12 at SHA](https://github.com/olya-ferents/HW12/tree/eec65da52883a5ddaeb85ff0d75db257caa556ff) | [Коміт L12](https://github.com/olya-ferents/HW12/commit/eec65da52883a5ddaeb85ff0d75db257caa556ff) — спільна перевірка рушія |
| L13 | [paypilot-l13-eval at SHA](https://github.com/olya-ferents/paypilot-l13-eval/tree/4ce29368b71a5547c2cf0bac0caa4199cece6b75) | [Gate evidence](https://github.com/olya-ferents/paypilot-l13-eval/blob/4ce29368b71a5547c2cf0bac0caa4199cece6b75/docs/gate-evidence.md); [Gate policy](https://github.com/olya-ferents/paypilot-l13-eval/blob/4ce29368b71a5547c2cf0bac0caa4199cece6b75/docs/gate-policy.md) |
| L14 | [paypilot-l14-eval at SHA](https://github.com/olya-ferents/paypilot-l14-eval/tree/38fb3e8d0371478b7c2dba0181ff6fe567ebc72a) | [Heal report](https://github.com/olya-ferents/paypilot-l14-eval/blob/38fb3e8d0371478b7c2dba0181ff6fe567ebc72a/evals/healer/heal_report.md) |

## Декларація використання ШІ

Copilot SDK у VS Code допомагав звірити вимоги, виконати повтор B3 і state-перевірку C-07, підготувати документи та перевірити посилання. До роботи прийнято виміряні результати прогонів; відхилено бюджетний C07-BUDGET як доказ стану спору, бо він не перевіряє таблицю спорів, а також застаріле твердження, що блокування PR не перевірене: PR #6 із D19 справді заблоковано. Усі цифри й рішення звірені з власними лабораторними артефактами; імовірності production не вигадувалися.
