# TP3 – Palmer Penguins: body mass by species and sex

**Student:** Souici Syrine

**University:** Mohamed Khider University – Biskra

**Module:** Foundations of Data Science

## Project question
Is the average body mass (g) different between the 3 penguin species?
Secondary questions: are males heavier than females? Are longer flippers linked to heavier penguins?

## Files in this repository
| File | Content |
|---|---|
| `TP3_Souici_Syrine.ipynb` | Google Colab notebook (steps 1 to 9, runs with Runtime → Run all) |
| `TP3_Souici_Syrine_report.pdf` | Mini report (PDF) |
| `data_dictionary.csv` | Data dictionary |
| `LICENSE` | License (CC0 1.0) |

## Main results
- Gentoos are the heaviest species: 5,076 g on average, against 3,701 g (Adelie) and 3,733 g (Chinstrap).
- Males are heavier than females in every species (on average 4,546 g vs 3,862 g).
- Flipper length and body mass are strongly correlated (r = 0.87).

## Dataset, source and license
- **Dataset:** Palmer Penguins, 344 penguins, 7 columns
- **Data file:** https://raw.githubusercontent.com/mwaskom/seaborn-data/master/penguins.csv
- **Collected by:** Dr. Kristen Gorman and the Palmer Station LTER, Antarctica (2007–2009)
- **Package:** Horst A.M., Hill A.P., Gorman K.B. (2020). palmerpenguins. https://allisonhorst.github.io/palmerpenguins/
- **Article:** Gorman K.B., Williams T.D., Fraser W.R. (2014). PLoS ONE 9(3): e90081.
- **Data license:** CC0 ("No Rights Reserved") – https://cran.r-project.org/package=palmerpenguins

## How to run
Open `TP3_Souici_Syrine.ipynb` in Google Colab and click **Runtime → Run all**. The data is loaded from the URL above, so no file upload is needed.
