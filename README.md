# ENGR 418 Human Activity Recognition
Human activity recognition using machine learning and smartphone sensor data.
# Human Activity Recognition Using Machine Learning

# Human Activity Recognition Using Machine Learning

**ENGR 418: Applied Machine Learning for Engineers**  
University of British Columbia, Okanagan Campus  
December 2026

## Project Overview

Human Activity Recognition (HAR) is an application of machine learning that utilizes sensor measurements to identify and classify human movements and body positions. The purpose of this project is to demonstrate an understanding of the concepts taught throughout ENGR 418 by applying them to a real-world classification problem using an existing labelled dataset.

Human activity recognition has applications in wearable devices, personal fitness tracking, healthcare monitoring, and other fields that rely on the interpretation of human movement. Depending on the application, these devices may have limitations in available storage and computational resources. Therefore, achieving the highest possible classification accuracy may not always be the primary objective.

Two approaches to the classification problem were investigated: a lightweight **Lite model** and a more complex **Heavy model**. The comparison demonstrates the engineering considerations involved in developing and selecting a machine learning model for real-world applications.

## Dataset

The project uses the publicly available [Human Activity Recognition Using Smartphones](https://doi.org/10.24432/C54S4K) dataset, obtained from the University of California, Irvine Machine Learning Repository.

The dataset was developed through experiments involving 30 volunteers between the ages of 19 and 48. Participants performed six activities while wearing a Samsung Galaxy S II smartphone at their waist. The smartphone's accelerometer and gyroscope recorded linear acceleration and angular velocity along three axes at a sampling frequency of 50 Hz.

### Dataset Characteristics

| Parameter | Description |
|---|---:|
| Participants | 30 |
| Total samples | 10,299 |
| Training samples | 7,352 |
| Testing samples | 2,947 |
| Available features | 561 |
| Activity classes | 6 |
| Sampling frequency | 50 Hz |

### Activity Classes

| Activity | Class Label |
|---|---:|
| Walking | 1 |
| Walking upstairs | 2 |
| Walking downstairs | 3 |
| Sitting | 4 |
| Standing | 5 |
| Lying down | 6 |

The original feature tables, activity labels, and participant identifiers were compiled into a single CSV file, `HAR_data.csv`, while preserving the original training and testing partitions.

## Installation and Usage

The project is designed to run using [Google Colab](https://colab.research.google.com/)

### Running the Notebook

1. Download `ENGR418_Model_final.ipynb` and `HAR_data.csv` from this repository.
2. Navigate to Google Colab.
3. Select **File → Upload notebook** and upload the Python notebook.
4. Open the Files panel on the left side of the Colab interface.
5. Upload `HAR_data.csv`, ensuring the filename matches exactly.
6. In the first code cell, select the desired model configuration:
   - `MODEL_SIZE = "light"` for the Lite model.
   - `MODEL_SIZE = "heavy"` for the Heavy model.
7. Select **Runtime → Run all** to execute the notebook.
8. Review the training, validation, and testing results displayed below the code cells.
9. Repeat the process with the alternative model configuration to compare performance.

The notebook also generates confusion matrices for both models and demonstrates an individual activity prediction by randomly selecting a participant and sample from the test dataset.

## Experimental Results

| Performance Metric | Lite | Heavy |
|---|---:|---:|
| Classification Algorithm | Logistic Regression | RBF SVM |
| Number of Features | 192 | 561 |
| Training Accuracy | 98.10% | 99.52% |
| Mean Validation Accuracy | 91.17% | 90.61% |
| Validation Macro-F1 | 0.9093 | 0.9042 |
| Testing Accuracy | 94.16% | 95.52% |
| Testing Macro-F1 | 0.9349 | 0.9546 |
| Correct Test Predictions | 2,755 | 2,815 |
| Incorrect Test Predictions | 192 | 132 |
| Saved Model Size | 18.58 KiB | 6,467.74 KiB |
| Validation Accuracy-Size Score | 86.87 | 77.95 |
| Testing Accuracy-Size Score | 89.27 | 82.86 |

Minor differences in classification performance and saved model sizes may occur between execution environments and library versions.

### Overall Model Performance

The Heavy model achieved the highest training and testing accuracies, correctly classifying 60 additional samples from the test dataset compared to the Lite model. However, the Lite model achieved slightly higher average validation accuracy despite retaining approximately one-third of the available features and using a less complex classification algorithm.

The variation in classification accuracy between validation folds was greater than the difference in mean validation accuracy between the models, making it difficult to establish which model generalizes better to unseen participants.

### Classification Performance by Activity

The Heavy model showed a considerable improvement in the classification of walking upstairs, whereas the Lite model performed better when classifying walking downstairs and on level ground.

Both models experienced difficulties distinguishing between sitting and standing, consistent with findings from the original dataset study. Since both activities involve relatively little physical movement, smartphone orientation and features associated with gravitational acceleration may be important when distinguishing between them.

### Model Complexity

The Heavy model required approximately 348 times the storage of the Lite model while achieving a testing accuracy only 1.36 percentage points higher. The Lite model also achieved a higher accuracy-size score during both validation and testing.

## Conclusions

Through the development and comparison of the Lite and Heavy human activity recognition models, this project demonstrated a practical application of machine learning concepts taught throughout ENGR 418. The results show the importance of feature selection, regularization, classification algorithm selection, and cross-validation. Although the Heavy model achieved higher testing accuracy, its substantially larger storage size demonstrates that increasing model complexity does not necessarily produce a justifiably large improvement in model performance.

Considering the objective of this project, the Lite model provides a more favourable balance between classification accuracy and model size, particularly for wearable devices with limited computational resources. However, the selection of either model depends on the application requirements and the consequences of misclassification. A medical device that relies on correct human activity classification may not want to trade classification accuracy for a more lightweight model.

Further research involving this project could involve adapting and testing both models on newer hardware than the Samsung Galaxy SII smartphone used to collect the data. Evaluating different sensor locations and a wider range of participants could also improve our understanding of model generalization. Overall, this project demonstrated the importance of balancing predictive performance with practical engineering constraints.


## Repository Contents

- `README.md`: Project documentation and usage instructions.
- `ENGR418_Model_final.ipynb`: Complete machine learning source code.
- `HAR_data.csv`: Compiled human activity recognition dataset.
- `results/`: Experimental results, performance comparisons, and confusion matrices.
- Note: Project Technical Report is not included in this repository to avoid publicly publishing graded school documents.

## Project Contributors

- Ashton Onufreychuk Lavigne, UBCO
- Jaiden Bednar, UBCO
- Simon Dunn, UBCO

## Dataset Reference

J. Reyes-Ortiz, D. Anguita, A. Ghio, L. Oneto, and X. Parra, “Human Activity Recognition Using Smartphones,” UCI Machine Learning Repository, 2013.

DOI: https://doi.org/10.24432/C54S4K

The original dataset is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0). The CSV provided in this repository is an adaptation of the original dataset, combining the feature tables, activity labels, participant identifiers, and dataset partitions.
