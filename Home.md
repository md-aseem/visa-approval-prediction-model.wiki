## US Student Visa Prediction for Pakistan

This document describes the process of using AI/Machine learning to predict student visa approval chances for Pakistani Students. The model has been training on the data of ~1000 students who posted in the facebook group "Pakistani Students in USA" in the past 2 years(2022-2024). The application code, including training data and model creation is hosted on [github](https://github.com/md-aseem/visa-approval-prediction-model?tab=readme-ov-file). Please feel free to look into the code for complete details.

__This application is created solely for the purpose of helping others. Everything about this is transparent. The creator of the app seeks no financial benefit in any shape or form, including visa consulting.__

### Table of Contents

- Sample Data
- Model Accuracy Results
- Interesting Findings from the data
    - Effect of Degree Level on Visa Aproval
    - Effect of Scholarhip
    - Effect of Program of Study
    - Effect of Choice of Sponsor
    - Effect of Visa Attempts
- How this model makes predictions?
    - Training Data Scraping
- Disclaimer

### Sample Data

| Program                | Degree Level | University                               | Sponsor   | Scholarship         | Relatives               | Visa Attempt | Visa Result    |
|------------------------|--------------|------------------------------------------|-----------|---------------------|-------------------------|--------------|----------------|
| PhD in Physics         | PhD          | Purdue University                        | NaN       | Fully funded        | No                      | First        | Approved       |
| Cyber Security         | Masters      | UD                                       | Uncle     | NaN                 | Uncle                   | First        | Refused        |
| MBA                    | Masters      | Oklahoma City University                 | Parents   | NaN                 | Father s                | Third        | Refused        |
| Nutrition in Psychology| Masters      | Illinois State University                | Mother    | NaN                 | NaN                     | First        | Refused        |
| Computer Science       | Masters      | University of the Pacific                | Father    | NaN                 | NaN                     | Second       | Approved       |
| MBA                    | Masters      | New York Institute of Technology         | Father    | NaN                 | NaN                     | First        | Refused        |
| Data Science           | Masters      | University of New Haven                  | Father    | NaN                 | NaN                     | Second       | Rejected       |
| Technology Management  | Masters      | University of Massachusetts Dartmouth    | NaN       | NaN                 | NaN                     | First        | Refused        |
| Marketing              | Bachelors    | St Louis University                      | Father    | NaN                 | 2 brothers, 2 sisters   | Second       | Refused        |
| Information Technology | Bachelors    | NaN                                     | Father and| 14000 USD per year  | One younger brother     | Second       | Refused        |
| Mechanical Engineering | Masters      | NaN                                     | Father    | Yes                 | NaN                     | First        | Refused (221(g))|


### Model Accuracy Results

The machine learning model is trained a dataset of ~1000 studens who posted their details in the group "Pakistani Students in USA". [Artificial Neural Network](https://en.wikipedia.org/wiki/Neural_network_(machine_learning)) is used for predicting the outcomes because of its superior results. The machine learning model considers the following factor in making the predictions:
- University Ranking
- Degree Level(Bachelors, Masters etc)
- Program of Study (Engineering, Business etc)
- Sponsor of Study(Self, Parents etc)
- Previous Visa Attempts(0, 1 and so on)
- Consultant Faviroute universities
- Presence of Relatives in the US

The choice of these factors was based on available data and the statistic that 80% variance is explained by these factors.

The model's accuracy on unseen data is **76%** which means it can predict correctly 76% of the time. Detailed prediction of model's are as in the image:

![accuracy](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/accuracy.png)

Please refer to [confusion matrix](https://en.wikipedia.org/wiki/Confusion_matrix) to learn more about confusion matrix.

### Interesting Findings from the Data

Following is a brief discussion of effects of different factors on visa approval.
- **Effect of Degree Level**: The degree level seems to affect visa approval a lot. Phd, Masters, and Bachelors are, in order, favourable for visa approval. Phd has the highest chances of visa approval, while community college has the least chance(although latter statement is not statistically significant due to lack of data on community colleges)

![by_degree](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/by_degree.png)

- **Effect of Scholarship**: Having full or partial scholarship(more than 50%) increase the chances of visa approval significantly.

![By Scholarship](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/by_scholarship.png)

- **Effect of Program of Study**: Engineering has the best ratio of visa approval, while business studies has the worst. CS and IT also have bad visa approval ratios.

![By Program of Study](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/by_program.png)

- **Effect of Choice of Sponsor**: University Sponsored studies(full assistantship) has the best percentage of visa approval. Self sponsor has the worst ratio.

![By sponsor](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/by_sponsor.png)

- **Effect of Previous Visa Attempts**: The most likely visa approval is for the first attempt. Chances of approval decrease for further attemps.

![By Visa Attempts](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/by_attempts.png)


### How this Model Makes Predictions:

The machine learning model works based on the principles of maths and statistics. It learns from all the previous data and then uses the approximation to predict any outcome. Specifically, the model learns from the patterns in the previous student visa application data to figure out how different factors like university ranking, degree level, program of study, etc. relate to the chances of getting a visa approved or rejected. It then uses this learned knowledge to estimate the likelihood of visa approval for a new student application based on their specific details.

#### Training Data:

Training data was scraped from the facebook group "Pakistani Students in the US". Many students occasionally post their visa interview experiences along with their profiles. These profiles and interview were used as the training data. The data was anonymized. The training data shows that 45% of the student visas were approved and 55% were rejected.

![ratio](https://github.com/md-aseem/visa-approval-prediction-model/blob/main/figures/ratio.png)

### Disclaimer:

The visa prediction model and application are intended to provide an estimate of the likelihood of visa approval based on past data patterns. However, it is important to note that the actual visa decision process involves numerous factors and is ultimately at the discretion of the relevant authorities.

The predictions made by this model should not be considered definitive or legally binding. They are based on historical data and machine learning algorithms, which may not account for all possible scenarios or changes in visa policies over time.

Users of this application are advised to treat the predictions as general guidance and not rely solely on them for making decisions about their visa applications or academic plans. It is strongly recommended to consult official sources, immigration advisors, and relevant institutions for accurate and up-to-date information regarding visa requirements and processes.

The creators of this application and the underlying model do not accept any liability or responsibility for any losses, damages, or consequences arising from the use or misuse of the predictions provided by this application.

##### Contact

If you have any questions or ideas about improving the app, please contact me at [my email](mailto:aseemshehzad10@gmail.com)