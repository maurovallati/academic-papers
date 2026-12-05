---
title: "A Data-Driven Approach for Fibres Recognition via Spectrophotometry"
authors: ["Megan Robinson", "Saikat Ghosh", "Chenyu Du", "Parikshit Goswami", "Mauro Vallati"]
venue: "Proceedings of the 18th International Conference on Agents and Artificial Intelligence, ICAART 2026 - Volume 3, Marbella, Spain, March 5-7, 2026"
year: 2026
type: "conference"
doi: "10.5220/0014286800004052"
url: "https://doi.org/10.5220/0014286800004052"
pages: "2507-2514"
publisher: "SCITEPRESS"
keywords: ["Textile Recognition", "Machine Learning", "Spectrophotometry"]
version: "Author accepted manuscript"
bibtex: "paper.bib"
bibtex_key: "DBLP:conf/icaart/RobinsonGDGV26"
abstract: "The increasing volume of textile waste presents significant environmental and economic challenges, necessitating the development of efficient automated sorting techniques to support a more effective textile waste recycling. Automated sorting is a notoriously complex task, due to deployment constraints and to the variability of textiles. To advance the work on automated textile sorting, this study investigates the use of data-driven approaches on spectrophotometer-based reflectance measurements for recognising fibres. Spectrophotometry offers significant advantages in terms of operational simplicity and reliability, making it a promising choice for use in textile sorting facilities where environmental conditions are difficult to control. Considering an extensive dataset of specifically acquired pure textile samples, in this work we leverage on AutoML solutions to determine the best architecture to discriminate between cotton and polyethylene terephthalate (PET) fibres."
---

> **Author accepted manuscript.** Megan Robinson, Saikat Ghosh, Chenyu Du, Parikshit Goswami, Mauro Vallati. A Data-Driven Approach for Fibres Recognition via Spectrophotometry. Proceedings of the 18th International Conference on Agents and Artificial Intelligence, ICAART 2026 - Volume 3, Marbella, Spain, March 5-7, 2026, 2026.
> Published version: https://doi.org/10.5220/0014286800004052

# A Data-Driven Approach for Fibres Recognition via Spectrophotometry

Megan Robinson, Saikat Ghosh, Chenyu Du, Parikshit Goswami, Mauro Vallati

## Abstract

The increasing volume of textile waste presents significant environmental and economic challenges, necessitating the development of efficient automated sorting techniques to support a more effective textile waste recycling. Automated sorting is a notoriously complex task, due to deployment constraints and to the variability of textiles. To advance the work on automated textile sorting, this study investigates the use of data-driven approaches on spectrophotometer-based reflectance measurements for recognising fibres. Spectrophotometry offers significant advantages in terms of operational simplicity and reliability, making it a promising choice for use in textile sorting facilities where environmental conditions are difficult to control. Considering an extensive dataset of specifically acquired pure textile samples, in this work we leverage on AutoML solutions to determine the best architecture to discriminate between cotton and polyethylene terephthalate (PET) fibres.

# INTRODUCTION

The textile industry has been rapidly expanding over recent years. Thanks to globalisation, clothing can be made at increasingly low prices, thus encouraging a *fast-fashion* mindset in consumers where clothing is considered disposable (Gschwandtner 2022). According to the literature, the textile industry is now responsible for 5% of the total waste worldwide (Stanescu 2021), hence substantially contributing to global resource depletion, greenhouse gas emissions, and micro-plastic pollution (Gschwandtner 2022; Yalcin-Enis et al. 2019; Moazzem et al. 2020). To mitigate these severe impacts, a critical need has emerged to improve textile recycling efficiency and enable fibre-to-fibre recycling. The foundational challenge in this process is the accurate and rapid sorting of textiles by their fibre composition, as misclassification renders them non-recyclable, relegating them to landfill (Shukhratov et al. 2024).

Current industrial sorting primarily relies on manual labour, a process that is slow, expensive, and prone to error (Nørup et al. 2019), that leads to an estimated 87% of discarded textiles ending up in landfills or being incinerated, and only around 15% recycled or reused (Moazzem et al. 2020). While recent years have seen the development of automated sorting systems, these technologies, which are often based on near-infrared (NIR) spectroscopy and hyperspectral imaging (HSI), face significant barriers to widespread adoption. They are hampered by high operational costs, the need for controlled operating conditions, and technical limitations with some widely used fabrics (Berg and Pasand 2021; Bolinius 2022; Du et al. 2022; Huang et al. 2022). These represent critical barriers to deployment in sorting facilities environments where simplicity and robustness are of essence (Ciurczak et al. 2021; Gowen et al. 2007).

This paper introduces a pragmatic data-driven approach for textile fibre recognition that leverages the operational simplicity and robustness of spectrophotometry. Unlike the more complex NIR and HSI systems, spectrophotometry offers a quick non-destructive method for capturing spectral reflectance data with minimal sample preparation. Samples can be analysed in a matter of seconds, and spectrophotometry is robust with regards to environmental conditions. Our core hypothesis for using spectrophotometry is that the distinct physical properties of textile fibres can produce a recognisable spectral signature. The even structure of manmade fibres allows for higher specular reflectance due to their surface geometry compared to the uneven shape of natural fibres. Specular reflection occurs when light is reflected from a smooth surface at a specific angle, while diffuse reflection happens when light is scattered in multiple directions by rough surfaces, as those of natural fibres.

To test our hypothesis we develop and validate a machine learning classification model capable of distinguishing between pure cotton and polyester textiles. This specific distinction is crucial for recycling, as these materials are the most widely used in post-consumer textiles, and they demand completely different processing pathways. Starting from a range of features that can be extracted from benchtop spectrophotometers, we explore various feature engineering techniques and leverage on AutoML approaches to train an accurate recognition model (Hutter et al. 2019). The achieved results indicate that spectrophotometry can provide a viable solution for deployable fibres recognition, and our discussion highlight the challenges that need to be addressed before deployment in sorting facilities.

# BACKGROUND AND RELATED WORK

Traditional textile sorting relies heavily on manual labour to categorise textiles for recycling (Cura and Mäkelä 2024). The procedure necessitates a thorough visual and tactile inspection of each textile item, followed by appropriate categorisation (Palm et al. 2014). Although some semi-automated technologies, like optical sorting systems, may be incorporated into these practises, human participation and evaluation remain essential components of the sorting process (Mo 2022). This approach significantly depends on the knowledge and skill of the workers to ensure precise sorting outcomes. Therefore, it is subjective, labour-intensive, and susceptible to human error (Hall 2021; Hanbay et al. 2016).

There has been some progress with creating commercial automated sorting processes, including Fibersort (Dahlbom et al. 2023) and SIPTex (Berg and Pasand 2021; Bolinius 2022), however these are far from being deployed on a wide scale due to high operational costs, limited infrastructure and the need for standardised input streams to ensure consistent sorting performance. Both of these systems utilise near-infrared (NIR) spectroscopy, which is also a widely used technology in research (Riba et al. 2022; Davis et al. 2015; Becker et al. 2024). For example, (Zhou et al. 2019) used SIMCA (Wold and Sjostrom 1977) to classify NIR spectra for pure textile samples. (Du et al. 2022) and (Liu et al. 2020) both use convolutional neural networks for classifying different kinds of waste textiles.

Hyperspectral imaging (HSI) has also been explored for identifying textile fibre types in several studies (Bonifazi et al. 2022; Carolina et al. 2019; Huang et al. 2022). These techniques are able to analyse the spectral properties of a textiles and be used to classify fibre types with high accuracy. However, both NIR and HSI systems have some drawbacks which limit their ability to be deployed on a large scale. For instance, the presence of moisture can significantly impact NIR spectra (Huang et al. 2022), which affects the classification ability, while HSI is extremely sensitive to lighting conditions and to the presence of contaminants in the analysed sample.

Compared to NIR spectroscopy and HSI, spectrophotometry offers significant advantages in terms of operational simplicity and robustness. Literature shows that while NIR spectroscopy covers a broader spectral range (typically 780 - 2500 nm), it requires complex chemometric calibration models - often using Partial Least Squares Regression - which are sensitive to sample matrix variability and environmental conditions, thereby limiting reproducibility and deployability, and requiring specialist knowledge for interpretation and (re)calibration (Ciurczak et al. 2021; Ozaki et al. 2006). HSI further complicates analysis by producing high-dimensional spatial-spectral data cubes that are prone to overfitting, especially when sample sizes are limited (Gowen et al. 2007; Carolina et al. 2019). Furthermore, blended textiles are regularly classified with lower accuracy than pure samples for both NIR and HSI.

The above-described aspects pose practical constraints on routine use, particularly in non-specialist laboratories or industrial environments, such as textile sorting facilities, where there is the need for quick analysis and for robustness with regards to dirt, humidity, and other environmental conditions. In contrast, spectrophotometric techniques are widely standardised, robust to environmental noise, require minimal sample preparation and produce in a matter of seconds easily interpretable absorbance data without need for sophisticated modelling (Bessell 1999).

<figure id="fig2" data-latex-placement="t!">
<img src="figures/samples.png" />
<figcaption>Examples of the samples collected for this study. a) Pure polyester samples, b) Pure cotton samples</figcaption>
</figure>

# DATA DESCRIPTION

To construct the dataset to be used for training and testing our models, we collected 200 pure cotton and 213 pure polyester samples, spanning a wide array of colours, patterns and textures. The aim was to collect a large array of samples covering as many different colours and textures as possible in order to best represent the variability encountered in post-consumer textile waste. Samples have high variability not only in terms of graphical patterns, but also in terms of the type of weaves and density (grams per square meters). We focus on cotton and polyester because they are the most frequently used fibres for garment textiles, both in pure and blended form (Subramanian et al. 2022). Textile samples were ordered directly from fabric merchants to guarantee their composition and purity. Examples of the samples collected can be seen in Figure <a href="#fig2" data-reference-type="ref" data-reference="fig2">1</a>.

To extract features, we use a Datacolor Spectro 1000 bench-top spectrophotometer, that can collect colour and reflectance measurements for each data sample. It is a precision instrument employed in analytical chemistry to quantitatively determine the concentration of a substance in solution or the absorbance of a solid sample by measuring its light absorption or reflectance spectrum. It operates by illuminating the sample with a polychromatic light source and analysing the intensity of light transmitted through or reflected from the sample as a function of wavelength.

<figure id="fig:1" data-latex-placement="t">
<img src="figures/Textile waste.png" />
<figcaption>The proposed approach to recognise fibres.</figcaption>
</figure>

From the large set of variables that can be generated by the spectrophotometer, an expert in colorimetry and textile composition selected a subset of 38 variables they believe could be useful for determining textile composition to extract from each sample. A spectrophotometer can provide a mixture of absolute and relative measurements, where relative measurements are related to a reference sample and assess how different the measured and the reference samples are. Following some preliminary experiments with a small dataset of samples, it has been decided that only the variables relating to the sample itself would be used for the recognition task. The included features can be divided into the following classes:

- *Whiteness Metrics.* A set of 8 features measuring how close a material is to pure white, factoring in brightness and colour bias.

- *Yellowness Metrics.* 3 features that reflect how far a material deviates from true white towards yellow. They can also help identify ageing, contamination, or low-quality whitening.

- *Tint and Brightness.* A set of 5 features measuring the tint bias towards a specific colour, and the brightness by assessing the reflectance at different wavelengths.

- *CIE Colour System.* This set of 14 features refers to the global standard for quantifying colour, and it does so by positioning the colour into a complex 3D space.

- *RGB Colour Reference.* 3 features that represent the sample colour using red, green, and blue components as in the well-known digital standard.

- *Additional Parameters.* This set includes 5 features: ISO Visual Density, measuring how much light a sample absorbs; Wavelength of Max Absorption, indicating the colourant’s peak absorption point, and; Luminous R(x), R(y), R(z), reporting reflectance values corresponding to red, green and blue wavelengths.

All variables are numerical, with ranges varying from very small (0.03) to significantly larger (1487.70), involving both positive and negative values. Class names were converted to numerical labels, where PET was labelled as 0.0 and Cotton as 1.0. The dataset is divided with an 80:20 train-test-split prior to feature extraction. The testing dataset is not considered in any step of the training, but only during the final evaluation.

# APPROACH AND METHODS

The overall implemented pipeline is presented in Figure <a href="#fig:1" data-reference-type="ref" data-reference="fig:1">2</a> and discussed in detail in the following sections.

## Feature Engineering

Due to the large variation in the ranges for different features, standard scaling is performed on the raw data. The data set also does not include any missing data, due to the nature of the analysis performed by the spectrophotometer.

Starting from the initial set of 38 numerical features, dimensionality reduction techniques are employed to uncover latent structure and reduce multicollinearity among the input features. To explore both linear and non-linear structures in the data, we consider three dimensionality reduction techniques: Principal component analysis (PCA) (Chan et al. 2022), linear discriminant analysis (LDA) (Graf et al. 2022), and Kernel PCA (Bharadiya 2023).

Two feature selection approaches are then used to provide input for the classification model: a filter based method using SelectKBest from scikit-learn (Pedregosa et al. 2011) and a model based method using Random Forest (Breiman 2001).

Combining dimensionality reduction and feature selection has been demonstrated to provide a good tradeoff in terms of interpretability, computational efficiency, and predictive power when moderately sized feature sets are used (Jia et al. 2022).

To identify the best combination of dimensionality reduction and selection, grid search is employed to identify the best hyperparameters for each component. The search is conducted using *GridSearchCV* from the scikit-learn library, which performs an exhaustive search over a specified parameter grid. The parameters optimised during this process, listed in Table <a href="#table:table1" data-reference-type="ref" data-reference="table:table1">1</a>, included the number of PCA components, the number of kernel PCA components, the best K value for SelectKBest, the number of trees in the random forest and the threshold used for feature importance.

<div class="center">

|      **Feature Component**       | **Parameters** |
|:--------------------------------:|:--------------:|
|        No. PCA components        |   5, 10, 15    |
|    No. Kernel-PCA components     |   5, 10, 15    |
|          Select best k           |   10, 15, 20   |
|    No. trees in random forest    |    50, 100     |
| Threshold for feature importance |  mean, median  |

Parameter grid used for grid search for feature extraction and selection pipeline. {#table:table1}

</div>

The parameter combinations and their performance are then evaluated using 5-fold cross-validation on the training data. The best performing configuration is then selected to be used to construct the final feature extraction and selection approach, which is then applied to the full preprocessed spectrophotometer dataset prior to model experiments.

## Model Training and Evaluation

Starting from the features identified at the previous step, the task of the model is to correctly classify a given sample as pure cotton or pure polyester. Considering the good performance achieved by Neural network models on similar tasks (Huang et al. 2022; Liu et al. 2020), we decide to focus on the same class of models. Specifically, we employ AutoML system AutoKeras (Jin et al. 2023) to identify the best model for the classification task at hand. To balance performance and computational efficiency, AutoKeras’ *StructuredDataClassifier* was configured to evaluate 30 different neural network architectures for 50 epochs each, with a validation split of 0.2. A maximum model size of one million parameters was enforced to prevent overfitting and reduce computational burden. These design choices are supported by best practices in neural network architecture search and findings in AutoML literature (Jin et al. 2019). Early stopping is also incorporated. To ensure the correctness of the results, the best model architecture identified by AutoKeras is then created from scratch using the normal Keras (<span class="nocase">Chollet et al.</span> 2015) package.

Three additional machine learning approaches (Random forest, Support Vector Machine and K-Nearest Neighbours) are also trained and evaluated using the same train and test sets of data for comparison to the final model (Zhou 2021).

<div class="center">

|      **Feature Component**       | **Opt. Param.** |
|:--------------------------------:|:---------------:|
|        No. PCA components        |        5        |
|    No. Kernel-PCA components     |        5        |
|          Select best k           |       10        |
|    No. trees in random forest    |       50        |
| Threshold for feature importance |      mean       |

Parameters determined by gridsearch to produce the best results for the feature extraction and selection step. {#table:table2}

</div>

Stratified 5-fold cross validation is used on the training dataset to help avoid overfitting and ensure that the model can generalise on unseen data. To determine the ideal number of epochs for training, the training and validation accuracies are examined for the best AutoKeras model.

The metrics used to assess the performance of the models in this pipeline are classification accuracy, precision, recall and F1 score. For precision, recall and F1 score, the macro average values are calculated across both classes.

# EXPERIMENTAL EVALUATION

All experiments were performed on a Macbook Air, equipped with M1 chip, 8-core CPU, 7-core GPU and 16GB of RAM, using a Jupyter notebook (Kluyver et al. 2016).

First, we assess the usefulness of feature extraction and selection. The performed grid search identified the best parameters as shown in Table <a href="#table:table2" data-reference-type="ref" data-reference="table:table2">2</a>. The best results achieved by models identified via AutoKeras achieved a classification accuracy of 48.2% when used on the original set of normalised data features, i.e. including all 38 features (normalised) with no subsequent extraction and selection. As preliminary experiments using feature extraction and selection yield significantly higher accuracy, the rest of the analysis will rely on this first feature engineering step.

The use of AutoKeras on the engineered features identified the model architecture shown in Figure <a href="#fig3" data-reference-type="ref" data-reference="fig3">3</a> as the best performing model. The architecture includes first a multi category encoding layer, which is automatically added by AutoKeras when using categorical data to transform this data into numerical data suitable for use with neural networks. Following this is a normalisation layer, followed by two fully-connected (dense) layers with 32 units each and ReLU activation, then another fully-connected layer with 16 units and ReLU activation, and a final fully-connected classifier layer with 1 unit and sigmoid activation. The model was trained using Adam optimiser with a learning rate of 0.001 and binary cross-entropy loss function.

<figure id="fig3" data-latex-placement="t">
<img src="figures/ModelArchitecture.png" style="width:80.0%" />
<figcaption>Graphical depiction of the model architecture determined using AutoKeras.</figcaption>
</figure>

The results achieved by the best identified model in stratified cross validation on training data are shown in Table <a href="#table:table3" data-reference-type="ref" data-reference="table:table3">3</a>. Considering that the distribution of samples is well-balanced across folders, the variance in validation accuracy is not caused by unbalanced classes. Standard deviations show an acceptable level of variance between each of the fold, however the class distribution and confusion matrices have been examined for each to see whether there were any obvious reasons for the variance. There is a distinct drop in accuracy for PET in first fold, and Cotton in the second fold, where the overall classification accuracies are the lowest, compared to the other three folds. This suggests that the dip in accuracy for these folds could potentially be due to some learned bias towards PET in fold one and Cotton in fold two which does not occur in the other folds. A closer inspection of samples did not highlight any specific visible issue of the training data, that could justify the drop.

<div class="center">

|  **Fold**   |  **Acc.**  | **Prec.**  | **Recall** |  **F1**  |     |
|:-----------:|:----------:|:----------:|:----------:|:--------:|:---:|
|      1      |   70.59%   |   0.735    |   0.706    |   0.69   |     |
|      2      |   70.59%   |   0.713    |   0.706    |   0.70   |     |
|      3      |   85.29%   |   0.857    |   0.855    |   0.85   |     |
|      4      |   83.58%   |   0.838    |   0.837    |   0.84   |     |
|      5      |   83.58%   |   0.836    |   0.836    |   0.84   |     |
| **Std Dev** | **0.0667** | **0.0596** | **0.0672** | **0.07** |     |

Results, in terms of accuracy (acc.), precision (prec.), recall, and F1 score, per fold and standard deviation. {#table:table3}

</div>

After this analysis in cross validation on training data, the best model has been retrained using all available training data, and tested on the unseen testing instances. The final performance are shown in Table <a href="#table:table5" data-reference-type="ref" data-reference="table:table5">4</a>, where also compare against widely used, traditional machine learning models trained using the same engineered data. These were trained using scikit-learn’s default parameters for each model type. It is easy to notice that the final trained model outperforms these traditional machine learning models: the results are particularly surprising for Random Forest, considering that they tend to perform extremely well on tabular data (Grinsztajn et al. 2022).

<div class="center">

|  **Model**  |  **Acc.**  | **Prec.**  | **Recall** |  **F1**  |     |
|:-----------:|:----------:|:----------:|:----------:|:--------:|:---:|
| Final Model | **77.75%** | **0.7676** | **0.7786** | **0.77** |     |
|     RF      |   68.24%   |   0.669    |   0.674    |   0.67   |     |
|     SVM     |   74.12%   |   0.743    |   0.755    |   0.73   |     |
|     KNN     |   69.41%   |   0.686    |   0.695    |   0.68   |     |

Results for the final trained model and three traditional machine learning models, in terms of the target metrics: accuracy (acc.), precision (prec.), recall, and F1 score. {#table:table5}

</div>

The confusion matrix for the final textile classification model, as identified using AutoKeras, is shown in Figure <a href="#fig6" data-reference-type="ref" data-reference="fig6">4</a>. Very notably, the matrix confirms the ability of the approach to correctly identify the vast majority of samples, with limited false positives on both sides. Further, it indicates a well-balanced model, that is not biased towards one of the classes to be distinguished. The achieved results also suggest that additional factors, such as yarn and fabric structure, weave pattern or finish, may be influencing the classification power of the model: (Akgün and Alpay 2012) demonstrated that the percentage reflectance of polyester fabrics varies notably across plain, twill and sateen weaves, influenced by filament fineness and fabric layers - showing that weave structure alone can significantly alter spectral responses.

<figure id="fig6" data-latex-placement="t">
<img src="figures/confusion_matrix_final.png" style="width:40.0%" />
<figcaption>Confusion matrix for the final textile classification model.</figcaption>
</figure>

It is important to note that comparing with state-of-the-art methods in real-world facilities is not feasible, as manual sorting is hard to replicate and highly dependent on the skills of the people and on the overall conditions where the task is to be performed. However, the accuracy obtained by the proposed pipeline, coupled with the robustness of spectrophotometry, indicates strong potential for the deployment in automated textile sorting facilities.

# DISCUSSION

While collaborating with our industrial partners as part of the EPSRC UK “Textile waste refinery for the production of recycled plastic, cellulose and dye” project, we are actively investigating the challenges to be faced for the deployment of the proposed spectrophotometry-based fibres recognition in post-consumer textile sorting facilities.

A first challenge to consider is the need to extend the approach to blended textile samples, as in this study we focused on pure samples. While this step of course requires to significantly extend the dataset for training and testing, it is worth pointing out that there is a limited set of blends that cover the vast majority of the combinations used in garments, home furnishings and other house hold textiles. Specifically, beside the pure cotton and pure polyester, 50/50 and 65/35 blends are the most ubiquitous in the market. This basically means that with limited effort in terms of dataset extension, the proposed approach can be extended to consider blended fabrics.

Another important challenge to address comes from the fact that the dataset considered in this study is composed only of new, unused textile samples, which may not fully represent the variability found in post-consumer textile waste. While here we have been driven by the need for a reliable ground truth, it is important to recognise that dye degradation, wear, and contamination are all factors which could impact real-world classification performance. This is supported by findings from (Cura et al. 2021), who noted that post-consumer materials exhibit altered spectral characteristics due to factors such as laundering and environmental exposure. Specifically, it has been observed that aged polyester displayed significant shifts in reflectance patterns. It is important to expand the textile dataset to incorporate a wide range of real-world textile waste samples to assess model robustness under practical conditions.

In the envisaged implementation, the overall training process is run once, and then performance is monitored to understand if retraining is needed. Retraining might be required in cases where the infrastructure is worn-out, or if the characteristics of the textiles to be sorted change due to improvements in production or modification in the habits of consumers. This aligns with findings by (Faghih et al. 2025), who emphasises that models trained on static, laboratory-grade data often falter in dynamic, real-world recycling environments, leading to performance drift and necessitating periodic model updates. The characterisation of metrics and indicators that can inform when retraining is needed, is an open problem in the field, and a critical challenge for the deployment of machine learning approaches in real world applications.

Finally, in a deployed solution, it is important to understand how to automatise the analysis of samples, and how to ensure an optimal position of the spectrophotometer with regards to the samples to be analysed. On this regards, it will also be important to consider (i) how many tests per garment piece need to be performed, and (ii) the maximum time that can be spent on analysing a single piece of garment. The first point can help in ensuring that localised degradation does not negatively affect overall classification capabilities. The latter, can inform the overall process, and potentially indicate whether additional tests can be performed in case where confidence is low.

# CONCLUSION

In the context of the growing amount of textile waste, automated sorting is a crucial task that can help reducing the amount of waste endings in landfill or incinerated. In this work we introduced a pipeline for performing automated sorting of textiles by leveraging on spectrophotometer-based reflectance data. On a large empirical analysis, we demonstrated that the proposed approach can be suitable for the task, and is capable of achieving a classification accuracy of 77.75% for distinguishing between pure cotton and polyester samples. These findings highlight the potential of spectrophotometry as a cost-effective alternative to hyperspectral imaging and NIR spectroscopy in textile sorting applications.

Future work will focus on extending the approach to blended textile samples, to investigate the capability of the pipeline to handle also those mixed cases, and on exploring additional sources of data that can be used in combination with spectrophotometry to address cases with low confidence.

# ACKNOWLEDGEMENTS

The authors were supported by the EPSRC UK “Textile waste refinery for the production of recycled plastic, cellulose and dye”, Grant Ref EP/Y003888/1.

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-Akgun2012" class="csl-entry">

Akgün, Metin, and Hüsne Resul Alpay. 2012. “The Effect of Fabric Constructional Parameters on Percentage Reflectance and Surface Roughness of Polyester Fabrics.” *Textile Research Journal* 82 (7): 700–707. <https://doi.org/10.1177/0040517511431292>.

</div>

<div id="ref-BECKER2024107577" class="csl-entry">

Becker, A., A. Datko, N. Kroell, B. Küppers, K. Greiff, and T. Gries. 2024. “Near-Infrared-Based Sortability of Polyester-Containing Textile Waste.” *Resources, Conservation and Recycling* 206: 107577. https://doi.org/<https://doi.org/10.1016/j.resconrec.2024.107577>.

</div>

<div id="ref-berg_analysis_2021" class="csl-entry">

Berg, L., and J. M. H. Pasand. 2021. “An Analysis of the Textile Handling System in Sweden and Its Potential for Enhanced Circularity.” PhD thesis.

</div>

<div id="ref-Bessell1999" class="csl-entry">

Bessell, M. S. 1999. “Spectrophotometry: Revised Standards and Techniques.” *Publications of the Astronomical Society of the Pacific* 111 (765): 1426–33. <https://doi.org/10.1086/316419>.

</div>

<div id="ref-bharadiya_tutorial" class="csl-entry">

Bharadiya, Jasmin. 2023. “A Tutorial on Principal Component Analysis for Dimensionality Reduction in Machine Learning.” *International Journal of Innovative Research in Science Engineering and Technology* 8 (June): 2028. <https://doi.org/10.5281/zenodo.8002436>.

</div>

<div id="ref-bolinius_siptex_2022" class="csl-entry">

Bolinius, D. J. 2022. *Siptex. Swedish Innovation Platform for Textile Sorting. A Summary Report of the Final Stage of the Project*.

</div>

<div id="ref-bonifazi_end--life_2022" class="csl-entry">

Bonifazi, G., R. Gasbarrone, R. Palmieri, and S. Serranti. 2022. “End-of-Life Textile Recognition in a Circular Economy Perspective: A Methodological Approach Based on Near Infrared Spectroscopy.” *Sustainability* 14 (16): 10249.

</div>

<div id="ref-breiman2001randomForest" class="csl-entry">

Breiman, Leo. 2001. “Random Forests.” *Machine Learning* 45 (1): 5–32.

</div>

<div id="ref-carolina_hyperspectral_2019" class="csl-entry">

Carolina, B., W. Saeys, and A. Lambrechts. 2019. “Hyperspectral Imaging for Textile Sorting in the Visible–near Infrared Range.” *Journal of Spectral Imaging* 8 (October).

</div>

<div id="ref-math10081283" class="csl-entry">

Chan, Jireh Yi-Le, Steven Mun Hong Leow, Khean Thye Bea, et al. 2022. “Mitigating the Multicollinearity Problem and Its Machine Learning Approach: A Review.” *Mathematics* 10 (8). <https://doi.org/10.3390/math10081283>.

</div>

<div id="ref-chollet2015keras" class="csl-entry">

<span class="nocase">Chollet, François et al.</span> 2015. *Keras*. <a href="https://keras.io" class="uri">Https://keras.io</a>.

</div>

<div id="ref-ciurczak2021handbook" class="csl-entry">

Ciurczak, Edward W., Benoit Igne, Jerry Workman Jr, and David A. Burns, eds. 2021. *Handbook of near-Infrared Analysis*.

</div>

<div id="ref-Cura2021" class="csl-entry">

Cura, Katerina, Niina Rintala, Teemu Kamppuri, Eeva Saarimäki, and Pirjo Heikkilä. 2021. “Textile Recognition and Sorting for Recycling at an Automated Line Using near Infrared Spectroscopy.” *Recycling* 6 (1): 11. <https://doi.org/10.3390/recycling6010011>.

</div>

<div id="ref-cura_sorting_2024" class="csl-entry">

Cura, K., and M. Mäkelä. 2024. “Sorting and Composition Analyses of Discarded Textiles.” In *Recycling and Lifetime Management in the Textile and Fashion Sector*.

</div>

<div id="ref-dahlbom_sustainable_2023" class="csl-entry">

Dahlbom, M., I. A. Johansson, and T. Billstein. 2023. *Sustainable Clothing Futures*.

</div>

<div id="ref-davis_rapid_2015" class="csl-entry">

Davis, C., K. Busch, D. Rabbe, M. Busch, and J. Lusk. 2015. “Rapid, Non-Destructive, Textile Classification Using SIMCA on Diffuse Near-Infrared Reflectance Spectra.” *Journal of Modern Physics* 6: 711–18.

</div>

<div id="ref-du_efficient_2022" class="csl-entry">

Du, W., J. Zheng, W. Li, Z. Liu, H. Wang, and X. Han. 2022. “Efficient Recognition and Automatic Sorting Technology of Waste Textiles Based on Online Near Infrared Spectroscopy and Convolutional Neural Network.” *Resources, Conservation and Recycling* 180: 106157.

</div>

<div id="ref-Faghih2025" class="csl-entry">

Faghih, Elham, Zahra Saki, and Melissa Moore. 2025. “A Systematic Literature Review—AI-Enabled Textile Waste Sorting.” *Sustainability* 17 (10): 4264. <https://doi.org/10.3390/su17104264>.

</div>

<div id="ref-Gowen2007" class="csl-entry">

Gowen, Aoife A., Colm P. O’Donnell, Patrick J. Cullen, Gerard Downey, and Juan M. Frias. 2007. “Hyperspectral Imaging–an Emerging Process Analytical Tool for Food Quality and Safety Control.” *Trends in Food Science & Technology* 18 (12): 590–98. <https://doi.org/10.1016/j.tifs.2007.06.001>.

</div>

<div id="ref-graf_LDA" class="csl-entry">

Graf, Ricarda, Marina Zeldovich, and Sarah Friedrich. 2022. “Comparing Linear Discriminant Analysis and Supervised Learning Algorithms for Binary Classification—a Method Comparison Study.” *Biometrical Journal* 66 (December). <https://doi.org/10.1002/bimj.202200098>.

</div>

<div id="ref-grinsztajn2022tree" class="csl-entry">

Grinsztajn, Léo, Edouard Oyallon, and Gaël Varoquaux. 2022. “Why Do Tree-Based Models Still Outperform Deep Learning on Typical Tabular Data?” *Advances in Neural Information Processing Systems* 35: 507–20.

</div>

<div id="ref-gschwandtner_outlook_2022" class="csl-entry">

Gschwandtner, Christian. 2022. “Outlook on Global Fiber Demand and Supply 2030.” *Growth* 65: 113.

</div>

<div id="ref-hall_design_2021" class="csl-entry">

Hall, C. 2021. “Design for Recycling Knitwear: A Framework for Sorting, Blending and Cascading in the Mechanical Textile Recycling Industry.” PhD thesis.

</div>

<div id="ref-hanbay_fabric_2016" class="csl-entry">

Hanbay, K., M. F. Talu, and O. F. Ozguven. 2016. “Fabric Defect Detection Systems and Methods—A Systematic Literature Review.” *Optik* 127 (24): 11960–73.

</div>

<div id="ref-huang_non-destructive_2022" class="csl-entry">

Huang, J., H. He, R. Lv, G. Zhang, Z. Zhou, and X. Wang. 2022. “Non-Destructive Detection and Classification of Textile Fibres Based on Hyperspectral Imaging and 1D-CNN.” *Analytica Chimica Acta* 1224 (September): 340238.

</div>

<div id="ref-hutter2019automated" class="csl-entry">

Hutter, Frank, Lars Kotthoff, and Joaquin Vanschoren. 2019. *Automated Machine Learning: Methods, Systems, Challenges*. Springer Nature.

</div>

<div id="ref-jia2022feature" class="csl-entry">

Jia, Weikuan, Meili Sun, Jian Lian, and Sujuan Hou. 2022. “Feature Dimensionality Reduction: A Review.” *Complex & Intelligent Systems* 8 (3): 2663–93.

</div>

<div id="ref-Autokeras" class="csl-entry">

Jin, Haifeng, François Chollet, Qingquan Song, and Xia Hu. 2023. “AutoKeras: An AutoML Library for Deep Learning.” *Journal of Machine Learning Research* 24 (6): 1–6. <http://jmlr.org/papers/v24/20-1355.html>.

</div>

<div id="ref-jin2019autokeras" class="csl-entry">

Jin, Haifeng, Qingquan Song, and Xia Hu. 2019. “Auto-Keras: An Efficient Neural Architecture Search System.” *Proceedings of the 25th ACM SIGKDD International Conference on Knowledge Discovery & Data Mining*, 1946–56.

</div>

<div id="ref-Kluyver2016jupyter" class="csl-entry">

Kluyver, Thomas, Benjamin Ragan-Kelley, Fernando Pérez, et al. 2016. *Jupyter Notebooks – a Publishing Format for Reproducible Computational Workflows*. Edited by F. Loizides and B. Schmidt. IOS Press.

</div>

<div id="ref-liu_qualitative_2020" class="csl-entry">

Liu, Z., W. Li, and Z. Wei. 2020. “Qualitative Classification of Waste Textiles Based on near Infrared Spectroscopy and the Convolutional Network.” *Textile Research Journal* 90 (9-10): 1057–66.

</div>

<div id="ref-mo_development_2022" class="csl-entry">

Mo, D. 2022. *Development of a Computer Vision Model for Quality Inspection in Textile Industry*.

</div>

<div id="ref-moazzem_environmental_2020" class="csl-entry">

Moazzem, S., L. Wang, F. Daver, and E. Crossin. 2020. “Environmental Impact of Discarded Apparel Landfilling and Recycling.” *Resources Conservation and Recycling* 166 (December).

</div>

<div id="ref-norup2019evaluation" class="csl-entry">

Nørup, Nynne, Kaj Pihl, Anders Damgaard, and Charlotte Scheutz. 2019. “Evaluation of a European Textile Sorting Centre: Material Flow Analysis and Life Cycle Inventory.” *Resources, Conservation and Recycling* 143: 310–19.

</div>

<div id="ref-ozaki2006near" class="csl-entry">

Ozaki, Yukihiro, William F. McClure, and Alfred A. Christy, eds. 2006. *Near-Infrared Spectroscopy in Food Science and Technology*. John Wiley & Sons.

</div>

<div id="ref-palm_towards_2014" class="csl-entry">

Palm, D., M. Elander, D. Watson, et al. 2014. *Towards a Nordic Textile Strategy : Collection, Sorting, Reuse and Recycling of Textiles*.

</div>

<div id="ref-scikit-learn" class="csl-entry">

Pedregosa, F., G. Varoquaux, A. Gramfort, et al. 2011. “Scikit-Learn: Machine Learning in Python.” *Journal of Machine Learning Research* 12: 2825–30.

</div>

<div id="ref-riba_post-consumer_2022" class="csl-entry">

Riba, J., R. Cantero, P. Riba-Mosoll, and R/ Puig. 2022. “Post-Consumer Textile Waste Classification through Near-Infrared Spectroscopy, Using an Advanced Deep Learning Approach.” *Polymers* 14 (12): 2475.

</div>

<div id="ref-SHUKHRATOV2024200341" class="csl-entry">

Shukhratov, Islomjon, Andrey Pimenov, Anton Stepanov, Nadezhda Mikhailova, Anna Baldycheva, and Andrey Somov. 2024. “Optical Detection of Plastic Waste through Computer Vision.” *Intelligent Systems with Applications* 22: 200341.

</div>

<div id="ref-stanescu2021state" class="csl-entry">

Stanescu, Michaela Dina. 2021. “State of the Art of Post-Consumer Textile Waste Upcycling to Reach the Zero Waste Milestone.” *Environmental Science and Pollution Research* 28 (12): 14253–70.

</div>

<div id="ref-subramanian2022overview" class="csl-entry">

Subramanian, Karpagam, Manas Kumar Sarkar, Huaimin Wang, et al. 2022. “An Overview of Cotton and Polyester, and Their Blended Waste Textile Valorisation to Value-Added Products: A Circular Economy Approach–Research Trends, Opportunities and Challenges.” *Critical Reviews in Environmental Science and Technology* 52 (21): 3921–42.

</div>

<div id="ref-wold_simca_1977" class="csl-entry">

Wold, S., and M. Sjostrom. 1977. “SIMCA: A Method for Analyzing Chemical Data in Terms of Similarity and Analogy.” In *Chemometrics: Theory and Application*, vol. 52. ACS Symposium Series.

</div>

<div id="ref-yalcin-enis_risks_2019" class="csl-entry">

Yalcin-Enis, I., M. Kucukali-Ozturk, and H. Sezgin. 2019. “Risks and Management of Textile Waste.” In *Nanoscience and Biotechnology for Environmental Applications*, edited by K M Gothandam, Shivendu Ranjan, Nandita Dasgupta, and Eric Lichtfouse. Springer International Publishing.

</div>

<div id="ref-zhou_textile_2019" class="csl-entry">

Zhou, J., L. Yu, Q. Ding, and R. Wang. 2019. “Textile Fiber Identification Using Near-Infrared Spectroscopy and Pattern Recognition.” *Autex Research Journal* 19 (2): 201–9.

</div>

<div id="ref-zhou2021machine" class="csl-entry">

Zhou, Zhi-Hua. 2021. *Machine Learning*. Springer nature.

</div>

</div>
