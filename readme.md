# Social media sentiment analysis

Task 4 of my data science internship at **Prodigy InfoTech**: explore how people feel about brands and topics on Twitter.

## What I did

- Cleaned the data by removing missing and duplicate rows
- Compared positive, negative, neutral and irrelevant tweets, overall and for each topic
- Found the topics with the most tweets of each sentiment, and looked closely at Google and Microsoft
- Compared message length across sentiments
- Drew a topic and sentiment heatmap, and word clouds of the topics and tweets

The tweets come already labelled with a sentiment, so this is an exploratory analysis, not a trained model.

## Files

| File | What it is |
| --- | --- |
| `task_04prodigy.ipynb` | The full analysis, with charts |
| `dataset_04.csv` | The dataset |

The notebook was written in Google Colab. To run it elsewhere, change the file path in the `read_csv` line.

**Dataset:** [Twitter Entity Sentiment Analysis on Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, WordCloud
