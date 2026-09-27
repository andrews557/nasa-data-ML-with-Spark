\# NASA Airfoil Noise — Machine Learning with Apache Spark



Machine learning project using \*\*PySpark\*\* and \*\*Spark MLlib\*\* to prepare, transform, model, and evaluate the NASA Airfoil Self-Noise dataset.



The project was completed as part of the \*\*Machine Learning with Apache Spark\*\* training environment on IBM Skills Network.



\## Project Objective



The objective is to build a machine learning workflow capable of predicting the \*\*Sound Level in decibels (`SoundLevelDecibels`)\*\* from aerodynamic characteristics of an airfoil.



The model uses the following input variables:



\* `Frequency`

\* `AngleOfAttack`

\* `ChordLength`

\* `FreeStreamVelocity`

\* `SuctionSideDisplacement`



Target variable:



\* `SoundLevelDecibels`



\## Machine Learning Workflow



The project follows this workflow:



```text

NASA Airfoil Raw Dataset

&#x20;       ↓

Data Loading

&#x20;       ↓

Data Cleaning

&#x20;       ↓

Duplicate / Missing Value Checks

&#x20;       ↓

Parquet Storage

&#x20;       ↓

VectorAssembler

&#x20;       ↓

StandardScaler

&#x20;       ↓

Train / Test Split

&#x20;       ↓

Linear Regression

&#x20;       ↓

Predictions

&#x20;       ↓

Model Evaluation

&#x20;       ↓

Model Persistence

```



\## Data Preparation



The raw NASA dataset is loaded into a Spark DataFrame and inspected before modeling.



The preparation process includes:



\* schema inspection;

\* validation of the number of rows and columns;

\* missing-value detection;

\* duplicate detection and removal;

\* column preparation;

\* creation of a cleaned dataset;

\* persistence of cleaned data in \*\*Parquet\*\* format.



\## Feature Engineering



\### VectorAssembler



Spark ML algorithms expect the explanatory variables to be represented as a feature vector.



`VectorAssembler` combines the five predictor columns into a single `features` vector.



```text

Frequency

AngleOfAttack

ChordLength

FreeStreamVelocity

SuctionSideDisplacement

&#x20;       ↓

VectorAssembler

&#x20;       ↓

features

```



\### StandardScaler



`StandardScaler` is used to standardize the feature vector.



The standardized values are stored in:



```text

scaledFeatures

```



This allows variables measured on different scales to be represented on a comparable scale.



\## Machine Learning Pipeline



The Spark ML pipeline contains three stages:



```text

VectorAssembler

&#x20;     ↓

StandardScaler

&#x20;     ↓

LinearRegression

```



The pipeline automates feature preparation, scaling, and model training.



\## Train/Test Split



The cleaned dataset is divided into training and testing datasets using:



```python

df.randomSplit(\[0.7, 0.3], seed=42)

```



This corresponds to an approximately:



\* 70% training set

\* 30% testing set



The fixed random seed improves reproducibility within the reference execution environment.



\## Model



The prediction model is based on \*\*Linear Regression\*\* from Spark MLlib.



The target variable is:



```text

SoundLevelDecibels

```



and the standardized feature vector is:



```text

scaledFeatures

```



\## Model Evaluation



The trained model is evaluated using regression metrics including:



\* \*\*MSE\*\* — Mean Squared Error

\* \*\*RMSE\*\* — Root Mean Squared Error

\* \*\*MAE\*\* — Mean Absolute Error

\* \*\*R²\*\* — Coefficient of Determination



These metrics provide complementary information about prediction error and model performance.



\## Model Persistence



The trained Spark `PipelineModel` can be persisted to disk and loaded later without retraining the entire model.



Example:



```python

pipelineModel.write().overwrite().save(model\_path)

```



and:



```python

from pyspark.ml.pipeline import PipelineModel



loadedPipelineModel = PipelineModel.load(model\_path)

```



The loaded pipeline can then be used to generate new predictions.



\## Technologies



\* Python

\* Apache Spark

\* PySpark

\* Spark SQL

\* Spark MLlib

\* Jupyter Notebook

\* Parquet

\* Git

\* GitHub



\## Notebook



The completed project is available in:



```text

Final\_Project.ReussiViaIDE-IBM.ipynb

```



The final reference execution was completed using the IBM Skills Network environment.



\## Repository



Repository:



`nasa-data-ML-with-Spark`



\## Author



\*\*N'ZI André Konan, Ph.D.\*\*



Pharmaceutical Sciences | Data Engineering | Machine Learning | Software Development



