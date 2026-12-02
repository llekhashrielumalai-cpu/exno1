# Exno:1
Data Cleaning Process

# AIM
To read the given data and perform data cleaning and save the cleaned data to a file.

# Explanation
Data cleaning is the process of preparing data for analysis by removing or modifying data that is incorrect ,incompleted , irrelevant , duplicated or improperly formatted. Data cleaning is not simply about erasing data ,but rather finding a way to maximize datasets accuracy without necessarily deleting the information.

# Algorithm
STEP 1: Read the given Data

STEP 2: Get the information about the data

STEP 3: Remove the null values from the data

STEP 4: Save the Clean data to the file

STEP 5: Remove outliers using IQR

STEP 6: Use zscore of to remove outliers

# Coding and Output
            <<include your coding and its corressponding output screen shots here>>
```
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from scipy import stats
data = pd.read_csv('student_data_cleaning_outliers.csv')
data
```
<img width="571" height="609" alt="image" src="https://github.com/user-attachments/assets/099db650-3af6-4ed1-b190-32bcb084b6cc" />
```
data.info()
```
<img width="372" height="230" alt="image" src="https://github.com/user-attachments/assets/3a544b18-ae32-43b1-9493-60c7470e6761" />
```
data.describe()
```
<img width="493" height="206" alt="image" src="https://github.com/user-attachments/assets/a0f06175-b1fc-4c09-9b8f-cb68e68c4d0a" />
```
data.isnull().sum()
```
<img width="252" height="122" alt="image" src="https://github.com/user-attachments/assets/18f2fb33-014c-45f6-b4f3-026727780273" />
```
clean_data = data.copy()

for col in clean_data.select_dtypes(include=np.number).columns:
    clean_data[col] = clean_data[col].fillna(clean_data[col].mean())

clean_data
```
<img width="606" height="710" alt="image" src="https://github.com/user-attachments/assets/be8268f4-00b5-48bf-adaf-6e2ef1926d6c" />
```
clean_data.isnull().sum()
```
<img width="254" height="150" alt="image" src="https://github.com/user-attachments/assets/16c5d2f8-6c7c-40b3-b107-be3707057c27" />
```
clean_data.to_csv('clean_data.csv', index=False)

print("Clean data saved successfully")
```

<img width="313" height="79" alt="image" src="https://github.com/user-attachments/assets/f12f684c-aaad-466a-8235-732930e05c55" />
```
ir = pd.read_csv('clean_data.csv')
sns.boxplot(data=ir)
plt.show()
```
<img width="359" height="282" alt="image" src="https://github.com/user-attachments/assets/04c2a31b-e4d0-4865-a406-6392239d5653" />
```
q1 = ir['Marks'].quantile(0.25)
q3 = ir['Marks'].quantile(0.75)

iqr = q3 - q1

print("IQR:", iqr)
```

<img width="141" height="78" alt="image" src="https://github.com/user-attachments/assets/e7c1d16b-1015-43e1-ae8c-a68491d62852" />
```
# Result
          <<include your Result here>>
