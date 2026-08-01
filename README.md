What This Project Does

Accepts feedback data in any common format — CSV, Excel (.xlsx/.xls), TXT, or JSON. If no file is provided, it automatically generates a small sample dataset so the tool still runs end to end.
Auto-detects the feedback text column — rather than requiring an exact column name, it checks for common labels (comment, review, text, feedback, etc.) and falls back to picking whichever column has the longest average text length.
Performs sentiment analysis using NLTK's VADER — a rule-based sentiment tool well suited to short, informal text like reviews, comments, and social media posts.
Classifies each entry as Positive, Neutral, or Negative based on its compound sentiment score.
Breaks results down by source/platform — shows whether sentiment differs between surveys, comments, or specific social media platforms.
Identifies common themes — extracts the most frequent words in positive vs. negative feedback and visualizes them as word clouds.
Generates a complete Excel report — Summary, Charts, Word Clouds, and a full Feedback Log with sentiment scores, color-coded by category — ready to hand to a supervisor without needing to open the code.
Packages and downloads results automatically when run in Google Colab.

Tools Used
Python
NLTK (VADER) — sentiment scoring
Pandas — data handling and aggregation
Matplotlib — charts
WordCloud — visualizing common themes
openpyxl — building the Excel report
