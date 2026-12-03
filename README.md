# Beijing Air Quality Analytics

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811)
![DAX](https://img.shields.io/badge/DAX-measures-blue)
![Power Query](https://img.shields.io/badge/ETL-Power_Query-green)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

**Interactive Power BI dashboard of Beijing air quality over one year** — how temperature and humidity relate
to NO2, CO and sulphur levels, built on a dataset from a Udemy course.

---

## Questions it answers

| # | Question |
|---|----------|
| 1 | How do NO2 and CO levels change hour by hour? |
| 2 | On which exact dates and times were temperature and humidity highest? |
| 3 | What is the average composition of the air, including rare compounds, by hour? |

---

## Data preparation (Power Query)

1. **Cleaning** — null values and empty records removed so they do not skew the averages.
2. **Data types** — dates, times and pollutant values validated and corrected.
3. **Column selection** — columns with no use for the analysis removed to keep the model light.

---

## DAX measures

Custom measures filter the dataset to its maximum values to find the date and time of each extreme
(highest temperature, highest humidity).

---

## Files

```
Beijin Air Quality.pbix   # Power BI Desktop report: model, measures and dashboard
```

Open it with Power BI Desktop (free, Windows).

---

## License

The dashboard and its measures are under the [MIT License](LICENSE). The dataset comes from a Udemy course
and is not covered by that license.

---

## 👤 Author

**Manuel Humberto Gutierrez Moreno** — Industrial Engineer · Business Control & Data Analytics
[LinkedIn](https://linkedin.com/in/gutierrezmh/) · [GitHub](https://github.com/mhgm1141)
