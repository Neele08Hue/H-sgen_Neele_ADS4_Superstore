# Global Superstore – Kundensegmentierung und Profitvorhersage

Dieses Projekt ist Teil der Prüfungsleistung im Modul **ADS-04: Machine Learning**.  
Ziel ist die Identifikation natürlicher Kundensegmente im Global Superstore sowie die Vorhersage der **Kundenprofitabilität** mithilfe von Machine-Learning-Modellen.

## Fragestellung
Nicht alle Kund:innen tragen gleichermaßen zur Profitabilität eines Unternehmens bei.  
Diese Arbeit untersucht, welche natürlichen Kundengruppen im Global Superstore existieren und wie profitabel diese sind.

**RQ1:** Welche natürlichen Kundensegmente existieren im Global Superstore, und wie unterscheiden sich diese Segmente in ihrer Profitabilität?  
**RQ2:** Wie gut lässt sich die Profitabilität einzelner Kund:innen auf Basis von Kaufverhaltens-Daten vorhersagen, und welche Faktoren sind dabei entscheidend?

## Methodik
- **Clustering:** KMeans mit Elbow-Methode zur Segmentierung auf Kundenebene
- **Dimensionsreduktion:** PCA zur Visualisierung der Cluster
- **Regression:** OLS (Baseline), Ridge-Regression, Random Forest Regressor
- **Evaluation:** Train-Test-Split (80/20), 5-fache Cross-Validation, R², RMSE

## Zentrale Ergebnisse
- Drei Kundensegmente identifiziert: aktive Stammkunden, rabattgetriebene Gelegenheitskäufer, inaktive Kunden mit solidem Kaufverhalten
- Cluster 1 (rabattgetrieben) erzielt einen negativen Durchschnittsprofit von –17,87 $
- Bestes Modell: Ridge-Regression (alpha=30) mit Test-R² = 0.418 und RMSE = 32,04 $
- Stärkster Prädiktor: mean_discount

## Projektstruktur
- `data/` – Global Superstore Datensatz (.xls)
- `notebook/` – Jupyter Notebook mit vollständigem Workflow (EDA → Clustering → Regression)
- `images/` – Exportierte Visualisierungen aus dem Notebook

## Reproduzierbarkeit
1. Repository klonen
2. Dependencies installieren:
```bash
   pip install pandas numpy matplotlib seaborn scikit-learn statsmodels openpyxl xlrd
```
3. Notebook öffnen und über **Kernel → Restart & Run All** vollständig ausführen

## Datensatz
Global Superstore Dataset – bereitgestellt im Rahmen des Moduls ADS-04.  
Ursprungsquelle: Tableau Public Sample Data (2015).  
51.290 Bestellungen, 24 Variablen, Zeitraum 2011–2014.

## Autorin
**Neele Hüsgen** | Matrikelnummer: 200101  
Digital Business University of Applied Sciences  
Modul: ADS-04 Machine Learning in Python | Prüfer: Prof. Marcel Hebing
