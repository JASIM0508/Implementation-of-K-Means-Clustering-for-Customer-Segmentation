# Implementation-of-K-Means-Clustering-for-Customer-Segmentation

## AIM:
To write a program to implement the K Means Clustering for Customer Segmentation.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1. open colab notebook.
2. Enter the python code.
3. run the program. 
4. program run  successfully.
5. take screenshot for the output.

## Program:
```

/*
Program to implement the K Means Clustering for Customer Segmentation.
Developed by: Jasim Ahamed A
RegisterNumber:  212225040143

import pandas as pd
import matplotlib.pyplot as plt
from sklearn.cluster import KMeans

# Create sample Mall customer dataset
data_dict = {
    "CustomerID":[1,2,3,4,5,6,7,8,9,10],
    "Gender":["Male","Male","Female","Female","Female",
              "Female","Female","Male","Male","Female"],
    "Age":[19,21,20,23,31,22,35,23,64,30],
    "Annual Income (k$)":[15,16,17,18,19,20,21,22,23,24],
    "Spending Score (1-100)":[39,81,6,77,40,76,6,94,3,72]
}

data = pd.DataFrame(data_dict)

# Save as csv
data.to_csv("Mall_Customers.csv", index=False)

# Read dataset
data = pd.read_csv("Mall_Customers.csv")

print(data.head())
print(data.isnull().sum())

# Elbow Method
wcss=[]

for i in range(1,6):
    kmeans = KMeans(
        n_clusters=i,
        init='k-means++',
        n_init=10,
        random_state=42
    )

    kmeans.fit(data.iloc[:,3:])
    wcss.append(kmeans.inertia_)

plt.figure(figsize=(7,5))
plt.plot(range(1,6),wcss,marker='o')
plt.xlabel("No. of Clusters")
plt.ylabel("WCSS")
plt.title("Elbow Method")
plt.show()

# Train KMeans
km = KMeans(
    n_clusters=3,
    init='k-means++',
    n_init=10,
    random_state=42
)

y_pred = km.fit_predict(data.iloc[:,3:])

data["cluster"]=y_pred

# Plot clusters
plt.figure(figsize=(8,6))

for i in range(3):
    cluster=data[data["cluster"]==i]

    plt.scatter(
        cluster["Annual Income (k$)"],
        cluster["Spending Score (1-100)"],
        label=f"Cluster {i+1}"
    )

# Centroids
plt.scatter(
    km.cluster_centers_[:,0],
    km.cluster_centers_[:,1],
    s=200,
    marker='X',
    label="Centroids"
)

plt.xlabel("Annual Income (k$)")
plt.ylabel("Spending Score (1-100)")
plt.title("Customer Segments")
plt.legend()
plt.show()


*/
```

## Output:
<img width="851" height="231" alt="Screenshot 2026-12-02 143423" src="https://github.com/user-attachments/assets/4baf9804-c983-4b97-88f7-d7891489c046" />

<img width="935" height="450" alt="Screenshot 2026-12-02 143429" src="https://github.com/user-attachments/assets/7b81b24d-9bb5-4082-9a0d-88ab946e16cd" />

<img width="875" height="535" alt="image" src="https://github.com/user-attachments/assets/d80ef19b-1520-4d9f-9641-10bd36585697" />



## Result:
Thus the program to implement the K Means Clustering for Customer Segmentation is written and verified using python programming.
