# Instagram Social Media Performance Analysis

## Project Overview

This project analyzes Instagram social media performance over a three-month period to identify patterns in audience engagement and determine which content strategies perform best.

Using Python, the analysis evaluates engagement across different content formats, posting days, and top-performing posts. The findings are translated into actionable recommendations to help improve social media content planning and engagement performance.

## Objectives

- Compare engagement performance across different content formats.
- Identify which posting days generate higher engagement.
- Examine characteristics shared by top-performing posts.
- Develop data-driven recommendations for improving Instagram content performance.

## Dataset

**Source:** [Instagram Engagement EDA – Hugging Face](https://huggingface.co/datasets/maayan890/instagram-engagement-eda)

The dataset contains Instagram post performance information, including engagement metrics and content attributes.

The analysis uses the following metrics:
- Likes
- Comments
- Shares
- Saves
- Reach

**Note:** The dataset contains anonymized brand-account records. Findings should be interpreted as descriptive benchmarks rather than a diagnosis of a specific identifiable brand.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and processing |
| Pandas | Data manipulation, grouping, and aggregation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis environment |

## Methodology

The analysis follows these steps:

1. **Data Preparation** – Load the dataset and prepare relevant columns for analysis.
2. **Engagement Rate Calculation** – Calculate engagement rate based on total interactions relative to reach.
3. **Content Format Analysis** – Compare average engagement rates across Reels, Carousels, and Images.
4. **Posting Day Analysis** – Aggregate engagement rates by weekday to identify performance differences.
5. **Top-Performing Posts Analysis** – Identify the ten posts with the highest engagement rates and examine their characteristics.
6. **Interpretation & Recommendations** – Translate analytical findings into actionable suggestions.

### Engagement Rate Formula

\[
\text{Engagement Rate} =
\frac{\text{Likes + Comments + Shares + Saves}}{\text{Reach}}
\times 100
\]

This metric measures the percentage of reached users who interacted with a post.

## Key Findings

### 1. Content Format Performance

| Content Format | Number of Posts | Average Engagement Rate |
|---|---:|---:|
| Reel | 577 | 5.72% |
| Carousel | 758 | 5.63% |
| Image | 923 | 5.52% |

**Insight:** Reels achieved the highest average engagement rate at 5.72%, followed by Carousels at 5.63% and Images at 5.52%. However, the differences between formats are relatively small.

**Recommendation:** Continue using a mix of content formats while prioritizing Reels for further experimentation. Evaluate different topics and creative approaches rather than relying on format alone.

### 2. Posting Day Performance

| Day | Average Engagement Rate |
|---|---:|
| Monday | 5.56% |
| Tuesday | 5.72% |
| Wednesday | 5.45% |
| Thursday | 5.56% |
| Friday | 5.61% |
| Saturday | 5.83% |
| Sunday | 5.55% |

**Insight:** Saturday recorded the highest average engagement rate at 5.83%, while Wednesday recorded the lowest at 5.45%.

**Recommendation:** Experiment with publishing important content on Saturdays and monitor whether the higher average performance continues. Posting schedules should be tested rather than determined by a single observation.

### 3. Top-Performing Posts

The top ten posts achieved engagement rates ranging from 22.84% to 30.10%.

Additional observations:
- Reels accounted for 4 of the top 10 posts.
- Carousels accounted for 3 posts.
- Images accounted for 3 posts.
- 5 of the top 10 posts included a call-to-action (CTA).
- High-performing posts appeared across multiple content categories.

**Insight:** High engagement was not exclusive to one content format or category. The presence of CTAs in half of the top-performing posts also suggests that encouraging audience interaction may be worth testing.

**Recommendation:** Study the creative elements and messaging of high-performing posts. Experiment with clear CTAs and different content formats to identify approaches that consistently encourage interaction.

## Repository Structure

```text
instagram-analytics/
│
├── outputs/
│   ├── content_performance.csv
│   ├── day_performance.csv
│   └── top_10_posts.csv
│
├── visualization/
│   ├── engagement_by_category.png
│   ├── engagement_by_day.png
│   └── top_10_posts.png
│
├── ig_analytics.ipynb
├── Instagram_Analytics.csv
├── README.md
└── .gitignore
```

## How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/Alghifarrr/instagram-analytics.git
   ```

2. Navigate to the project directory:

   ```bash
   cd instagram-analytics
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Open the notebook:

   ```bash
   jupyter notebook ig_analytics.ipynb
   ```

5. Run the notebook cells to reproduce the analysis.

## Limitations

- The dataset contains anonymized brand-account records, limiting brand-specific conclusions.
- The analysis is descriptive and does not establish causal relationships between posting strategies and engagement.
- The top-performing post analysis focuses on only ten posts, so its patterns should be treated as exploratory observations.
- Engagement can also be influenced by content quality, audience size, topic relevance, and external trends.

## Conclusion

This analysis highlights differences in Instagram engagement across content formats and posting days, while also examining characteristics of top-performing posts.

The findings suggest that Reels and Saturday posts have slightly higher average engagement, but no single format or posting day guarantees better performance. A balanced content strategy supported by continuous experimentation and performance monitoring is recommended.

---

**Author:** Rafi Ahmad Alghifari  
  
**GitHub:** [Alghifarrr](https://github.com/Alghifarrr)
