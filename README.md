<a href="https://kunalxyz.vercel.app/"><img src="./assets/portfolio-chart.svg" width="100%" alt="Kunal Prajapati · Explore my data analytics and machine learning portfolio"/></a>

I’m an MCA graduate from Lovely Professional University. I build tools for exploring data, from movie recommendations to air quality dashboards.

**[Open the interactive playground ↗](https://colab.research.google.com/github/Kunaltab/Kunaltab/blob/main/playground.ipynb)** · [Portfolio](https://kunalxyz.vercel.app/) · [Project index](#project-index)

In Google Colab, choose **Runtime → Run all**. Pick a film, change the matching rules, or edit a SQL query and see the results.

## Try it here

### Which film would StreamScope recommend?

You picked **Alpha**, an action film about a space adventure. Open a choice to check your prediction.

<details>
<summary><strong>ALPHA</strong> · Action · Space adventure</summary>

The spelling changed, but the title is the same. StreamScope ignores capitalization and removes the selected title before returning results. Try another choice.

</details>

<details>
<summary><strong>Beta</strong> · Action · Space journey</summary>

**Correct.** The words *action* and *space* connect the two films. StreamScope weights genre and summary words with TF-IDF and ranks the matches by cosine similarity. Beta is the only distinct match in this four-row example.

[See the exact test case](https://github.com/Kunaltab/StreamScope-Analytics/blob/main/tests/test_recommender.py#L7-L16) · [Read the ranking code](https://github.com/Kunaltab/StreamScope-Analytics/blob/main/recommender.py)

</details>

<details>
<summary><strong>Gamma</strong> · Romance · Wedding</summary>

Gamma shares no genre or summary words with Alpha. Its similarity score is zero, so the recommender skips it. Look for a title with a shared theme.

</details>

### Which city has the higher average PM2.5?

City A recorded **90 and 10**. City B recorded **65 and 55**. Use these sample readings to predict the result.

<details>
<summary>Show a hint</summary>

Group the readings by city before you rank them. The highest individual reading belongs to A.

</details>

<details>
<summary>Reveal the result and SQL</summary>

**City B wins with 60.** City A averages 50. Here’s how to calculate both averages while excluding PM10 readings.

```sql
SELECT city, AVG(pollutant_avg) AS avg_pm25
FROM air_quality
WHERE pollutant_id = 'PM2.5'
GROUP BY city
ORDER BY avg_pm25 DESC;
```

[Explore AirSight’s full SQL analysis](https://github.com/Kunaltab/AirSight-Analytics/blob/main/Air_quality.sql)

</details>

## Project index

| Project | Explore |
| --- | --- |
| [StreamScope Analytics](https://github.com/Kunaltab/StreamScope-Analytics) | Filter a Netflix catalog by genre and year, compare IMDb scores, and find related titles. |
| [AirSight Analytics](https://github.com/Kunaltab/AirSight-Analytics) | Compare seasonal PM2.5 and PM10 patterns across Indian cities with Python and MySQL. |
| [ProctorVision AI](https://github.com/Kunaltab/ProctorVision-AI) | See how OpenCV, dlib, and YOLO annotate webcam frames for human review during a timed quiz. |
| [GlucoLens ML](https://github.com/Kunaltab/GlucoLens-ML) | Explore an educational Random Forest classifier and its evaluation on held-out data. |
| [SQL Queries Library](https://github.com/Kunaltab/SQL-Queries-Library) | Practice joins, aggregations, CTEs, and window functions. |
