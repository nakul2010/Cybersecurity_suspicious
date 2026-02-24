Cybersecurity Threat Detection Using Machine Learning
Project Overview

With the rapid shift to cloud-based infrastructure, monitoring web traffic for suspicious activity has become essential. Traditional rule-based systems are helpful, but they often fail to detect evolving or previously unseen attack patterns.

In this project, I analyzed web traffic logs collected from AWS CloudWatch to identify suspicious web threat interactions. The goal was to explore traffic behavior, engineer meaningful features, and build machine learning models capable of detecting abnormal sessions.

This project combines data analysis, anomaly detection, and supervised machine learning to simulate a real-world cloud security monitoring system.

Dataset

The dataset used in this project is available here:


Cybersecurity_ Suspicious Web T…

Dataset Details

Total Records: 282

Total Features: 16

Source: AWS CloudWatch traffic logs

Domain: Cybersecurity / Cloud Monitoring

Key Features

bytes_in – Data received by server

bytes_out – Data sent by server

creation_time & end_time – Session timestamps

src_ip & dst_ip – Source and destination IP addresses

src_ip_country_code – Country of origin

protocol – Network protocol used

response.code – HTTP response status

dst_port – Destination port

rule_names – Detection rule triggered

detection_types – Suspicious label indicator

Data Preprocessing

Before modeling, the dataset was carefully prepared:

Removed duplicate records

Converted timestamp columns to datetime format

Standardized country codes

Verified absence of missing values

Created a new feature:

duration_seconds (session duration)

The dataset was relatively clean, which allowed more focus on analysis and modeling rather than heavy cleaning.

Exploratory Data Analysis (EDA)

The analysis revealed several important patterns:

Strong correlation between bytes_in and bytes_out

All sessions used HTTPS protocol (Port 443)

HTTP response code was consistently 200

Session duration remained constant (fixed monitoring window)

Certain country codes contributed more traffic volume

Visualizations Included

Correlation heatmap

Country-wise detection distribution

Time-series traffic flow plots

Source–destination IP network graph

The network graph provided a visual understanding of how different IP addresses interacted with the server.

Feature Engineering

To improve model performance:

Scaled numeric features using StandardScaler

Applied One-Hot Encoding to src_ip_country_code

Generated duration_seconds feature

Created binary target variable:

is_suspicious

These transformations prepared the dataset for both supervised and unsupervised models.

Machine Learning Models
1. Random Forest Classifier

Train-Test Split: 70% – 30%

Features used:

bytes_in

bytes_out

scaled_duration_seconds

Test Accuracy: 100%

While the accuracy appears perfect, this is likely due to:

Small dataset size

Clear separation between suspicious and normal traffic

Further validation with larger datasets would be necessary in real-world deployment.

2. Isolation Forest (Anomaly Detection)

An unsupervised approach was implemented to detect abnormal sessions without relying on labeled data.

This method identifies outliers based on deviations in:

Traffic volume

Session behavior

Isolation Forest is particularly useful in real-time monitoring systems where labels may not always be available.

3. Neural Network Models

Feedforward and deep neural network architectures were tested using TensorFlow/Keras.

Achieved high accuracy on test data

Included dropout layers to reduce overfitting

Compared performance against Random Forest

This allowed comparison between traditional ML models and deep learning approaches.

Key Insights

Suspicious sessions are distinguishable based on byte patterns.

Traffic volume is a strong indicator of abnormal behavior.

Geographic source analysis can help prioritize monitoring.

Unsupervised anomaly detection can complement classification models.

Business Recommendations

Deploy ML-based monitoring alongside rule-based systems.

Continuously retrain models with updated traffic logs.

Integrate detection models into SIEM platforms.

Monitor traffic from high-risk regions more closely.

Implement automated alerting for anomaly detection.

Folder Contents

Jupyter Notebook (complete analysis & modeling)

Dataset (CSV file)

Project Report (PDF & DOCX)

Visualizations

Model implementation code

Challenges Faced

Working with a relatively small dataset

Avoiding overfitting in classification models

Ensuring realistic interpretation of 100% accuracy

Balancing supervised vs unsupervised approaches

Conclusion

This project demonstrates how machine learning techniques can enhance cybersecurity monitoring in cloud environments.

By combining preprocessing, feature engineering, supervised classification, and anomaly detection, a practical threat detection framework was developed.

With larger datasets and real-time deployment, this approach can significantly strengthen proactive security monitoring and reduce the risk of undetected threats.
