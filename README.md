# Titanic Data Analysis and PDF Report

This project looks at the well-known Titanic passenger dataset from Kaggle. I explored it with Python, made a set of charts, and then used code to put everything together into a single PDF report with a title banner, a cover image, and one chapter per chart.

## Background

The Titanic sank on April 15, 1912, on its first voyage, after hitting an iceberg. There were not enough lifeboats, and 1502 of the 2224 people on board died. Luck played a part, but some groups of people were clearly more likely to survive than others. This project tries to get a feel for who was on the ship.

## The dataset

`TitanicDataset.csv` has 891 passengers. The columns used here are:

- `Survived` (0 = no, 1 = yes)
- `Pclass` (ticket class: 1, 2 or 3)
- `Sex`, `Age`
- `SibSp` and `Parch` (siblings/spouses and parents/children on board)
- `Fare` and `Embarked` (price paid and port)

Of the 891 passengers, 549 did not survive and 342 did.

## What the notebook does

- Loads the data with pandas and checks the variance and correlation between the numeric columns. Ticket class has the strongest link to survival (a correlation of about -0.34, meaning lower classes fared worse).
- Creates a new `family` column by adding `SibSp` and `Parch`.
- Draws seven figures and saves each as an image.
- Uses the `fpdf2` library to assemble the report (`Projectreport.pdf`) from an intro text file, the chart images, and a short written explanation for each chart.

## The report chapters

0. Introduction to the Titanic incident
1. Variation in the age of passengers (line plot)
2. Relationship between fare and survival (bar chart)
3. Distribution by port of embarkation (pie chart)
4. Fare versus age (scatter plot)
5. Share of passengers by travel class (pie chart)
6. Age distribution (histogram with a density curve)
7. Passenger count by class (bar chart)

The main takeaways: most passengers were in third class (about 55%), most were between 20 and 40 years old, and very high fares belonged to a small group of first-class travelers.

## How to run it

```
pip install numpy pandas matplotlib seaborn fpdf2
```

Place these files in the same folder as `projectnewanjali.ipynb`:

- `TitanicDataset.csv`
- `titanic.jpg` (the cover image)
- `Intro.txt` and `fig1.txt` to `fig7.txt` (the chapter text)

The notebook was written in Google Colab, so the data path is `/content/TitanicDataset.csv`. If you run it locally, change that path to match your folder. Run all cells in order and the PDF is created at the end.

## Known issues I noticed

Being honest about the rough edges:

- **The port of embarkation pie chart (Chapter 3) does not use real data.** It is built from placeholder values labeled north, south, east and west, so the percentages shown do not reflect the actual Titanic ports. This chart should be rebuilt from the `Embarked` column.
- **Chapter 2 has the wrong text.** The heading says fare and survival, but the paragraph underneath is a copy of the Chapter 1 age description. The matching explanation is in `fig1.txt` and should be used instead.
- **The fare and survival bar chart has its axis labels swapped.** It plots survival on the x-axis and fare on the y-axis but the labels say the opposite, and bars of raw fare values are not a clear way to show this relationship.
- **Some characters in the PDF look garbled** (for example curly quotes and dashes), because the text files were read with the wrong encoding.
- `sns.distplot` is deprecated in newer versions of seaborn and `histplot` or `displot` should be used instead.

## Files

- `projectnewanjali.ipynb`: analysis and PDF generation code
- `TitanicDataset.csv`: the data
- `Projectreport.pdf`: the finished report
- `Intro.txt`, `fig1.txt` to `fig7.txt`: text for each chapter
- `titanic.jpg`: cover image
