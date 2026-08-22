# 2D CNN-Based Transfer Learning for Mineral Prospectivity Mapping

This repository contains the Python implementation of the two-dimensional convolutional neural network (2D CNN) transfer learning framework developed for mineral prospectivity mapping (MPM) in data-limited areas.

The code was developed for porphyry copper prospectivity mapping in the Kerman Cenozoic Magmatic Arc (KCMA), Iran. The framework transfers spatial and geological patterns learned from a source area to a target area where only a limited number of known mineral occurrences are available.

## Study Areas and Input Data

In the original study, three spatial domains were considered:

* **Area I (Target area):** F1
* **Area II (Source area):** F4
* **Area III (Source area):** F5

The corresponding Excel files are used as follows:

| File            | Description                                                                                                    |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| `F1.xlsx`       | Complete predictor-layer dataset for the target area (Area I), used for generating the final prospectivity map |
| `F4.xlsx`       | Complete predictor-layer dataset for source Area II                                                            |
| `F5.xlsx`       | Complete predictor-layer dataset for source Area III                                                           |
| `F4-Train.xlsx` | Training samples and known mineral-occurrence labels from source Area II                                       |
| `F5-Train.xlsx` | Training samples and known mineral-occurrence labels from source Area III                                      |
| `Test.xlsx`     | Evaluation samples from the target area (Area I)                                                               |

The complete-area files (`F1.xlsx`, `F4.xlsx`, and `F5.xlsx`) contain the spatial predictor layers required for constructing the CNN input cubes and extracting spatial patches. The `F4-Train.xlsx` and `F5-Train.xlsx` files contain the labeled training samples used for transfer learning, whereas `Test.xlsx` contains the labeled target-area samples used for model evaluation.

The predictor dataset contains ten exploration evidence layers:

* Fault_LD
* Fault_NW
* RockType
* Cu
* RTP
* Analytic_signal
* K
* FeO
* Argillic
* Phyllic

## Selecting the Source Area

The same code can be used to train the model using either source Area II or source Area III.

The source domain is selected using the following variable:

```python
# Set to "F4" for Area II or "F5" for Area III.
source_area = "F4"
```

Set:

```python
source_area = "F4"
```

to train the model using **Area II**, or:

```python
source_area = "F5"
```

to train the model using **Area III**.

The selected source area is then automatically associated with its corresponding training samples, spatial cube, and coordinate arrays:

```python
if source_area == "F4":

    source_df = F4_train
    source_cube = F4_cube
    source_x = F4_x
    source_y = F4_y

elif source_area == "F5":

    source_df = F5_train
    source_cube = F5_cube
    source_x = F5_x
    source_y = F5_y
```

The target area remains F1 in both cases, and the final prospectivity prediction is generated over `F1.xlsx`.

## Spatial Patch Extraction

The CNN uses spatial patches rather than individual pixels as model inputs. In the original study, the predictor layers had a **100 m × 100 m cell size**, and a spatial neighborhood extending approximately **500 m around each known mineral occurrence** was considered.

Accordingly, an **11 × 11 pixel patch** was used:

```python
patch_size = 11
```

With a 100 m cell size, the center of an 11 × 11 patch represents a neighborhood extending approximately 500 m in each direction from the central pixel.

The patch size is not fixed for other applications. Users applying this code to a different study area can modify `patch_size` according to:

1. the spatial resolution (cell size) of their predictor layers, and
2. the desired spatial neighborhood around each target point.

For example, if a different study uses another cell size or requires a different spatial neighborhood, the `patch_size` parameter should be adjusted accordingly.

## CNN Architecture

The model is a 2D CNN designed to learn spatial relationships among multiple exploration evidence layers. Each input patch contains:

* spatial dimensions defined by `patch_size × patch_size`, and
* ten predictor channels corresponding to the exploration evidence layers.

The CNN consists of three convolutional blocks followed by a fully connected layer and a binary output layer. Batch normalization, spatial dropout, L2 regularization, and early stopping are used during model training.

The final layer uses a sigmoid activation function to produce a prospectivity probability for each input patch.

## Model Training and Evaluation

The model is trained using labeled samples from the selected source area and evaluated using the labeled samples from the target area.

The workflow includes:

1. Loading the complete predictor datasets.
2. Constructing spatial data cubes for the source and target areas.
3. Extracting spatial patches around labeled source-area samples.
4. Training the 2D CNN using the selected source domain.
5. Evaluating predictions using target-area samples.
6. Performing neighborhood-based ROC analysis.
7. Determining the optimal classification threshold from the ROC analysis.
8. Calculating evaluation metrics including AUC, AUPRC, precision, recall, and F1-score.
9. Generating a prospectivity map for the complete target area.

## Neighborhood-Based ROC Evaluation

In addition to conventional evaluation using the labeled target samples, the code performs a neighborhood-based ROC analysis.

For each known target-area occurrence, predictions are generated for the surrounding spatial neighborhood defined by the selected patch size. These neighborhood predictions are then used to construct the ROC curve and calculate the corresponding AUC.

The threshold maximizing the difference between the true positive rate and false positive rate is selected as the optimal classification threshold.

## Prospectivity Map

After model training and evaluation, the trained CNN is applied across the valid spatial positions of the complete target-area cube (`F1.xlsx`).

The resulting probability values are stored as a continuous prospectivity map and exported as an Excel file containing:

* X coordinate
* Y coordinate
* Predicted prospectivity probability

The resulting dataset can subsequently be imported into GIS software for visualization and further spatial analysis.

## Reproducibility

A fixed random seed is specified in the notebook to improve reproducibility of the model-training procedure.

The code also uses early stopping with restoration of the best model weights to reduce overfitting during training.

## Software

The implementation was developed in Python using the following main packages:

* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* TensorFlow / Keras
* tqdm

## Usage

To reproduce the source-area experiments conducted in the study:

1. Place the required Excel input files in the same working directory as the Jupyter Notebook.
2. Open `2D_CNN_Transfer_Learning_MPM.ipynb`.
3. Set `source_area` to either `"F4"` or `"F5"` depending on the desired source domain.
4. Verify the `patch_size` according to the spatial resolution and desired neighborhood.
5. Run the notebook sequentially.
6. The model will be trained using the selected source area and evaluated on the target-area samples from `Test.xlsx`.
7. The final prospectivity map will be generated for the target area represented by `F1.xlsx`.

## Citation

If you use this code in academic research, please cite the associated publication:

**Citation information will be added after publication.**

## Repository

This repository provides the implementation accompanying the study on 2D CNN-based transfer learning for mineral prospectivity mapping in data-limited regions.
