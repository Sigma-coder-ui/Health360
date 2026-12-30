# Health360: Healthcare Risk and Disease Analytics

Health360 analyses 5,000 patient records to study heart disease, diabetes and stroke across age, BMI, lifestyle, symptoms and clinical values. The Tableau dashboards and story are embedded in a Flask website.

## Live Links

- [Tableau Public Story](https://public.tableau.com/app/profile/abhishek.sharma3540/viz/Health360_17986025341780/Health360Story)
- [Demo Video](https://drive.google.com/file/d/1dbVHO8H8ys5hj7tt5YTppGLMtImdAGP7/view?usp=sharing)
- [Project Documentation](Health360%20Project%20Documentation.pdf)

## Tools Used

- Tableau Public
- Python and Flask
- HTML and CSS
- Git and GitHub

## Dataset

`smart_healthcare_dataset.csv`: 5,000 records and 16 columns, with no missing values. It covers patient details, lifestyle, clinical values, symptoms and diseases.

## Features

- KPI cards for total patients, average age and heart disease rate
- Line, bar, donut, pie and heatmap charts
- Two dashboards: **Health Overview** and **Lifestyle & Clinical**
- A four-point Tableau story
- Website sections: Home, About, Dashboard, Story and FAQ

## Project Structure

```
Health360/
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── README.md
```

## How to Run

```bash
git clone https://github.com/Sigma-coder-ui/Health360.git
cd Health360
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser. An internet connection is needed to load the Tableau views.

## Key Findings

- 30.0% of patients have heart disease.
- Diabetes has 1,746 cases, heart disease 1,499 and stroke 1,243.
- Heart disease is about 87 to 88% in the 60+ age group.
- Diabetes is 0% up to age 55 and 100% from age 61.
- Diabetes is highest in the Obese group (38.5%).

## Limitations

The sharp age pattern suggests the data is synthetic. This project is for learning only and is not medical advice. The health risk score column was not used because every value is 100.

## Author

**Abhishek Sharma**, B.Tech CSE, Compucom Institute of Technology and Management (RTU)

[LinkedIn](https://www.linkedin.com/in/abhishek-sharma-jaipur) | [GitHub](https://github.com/Sigma-coder-ui)
