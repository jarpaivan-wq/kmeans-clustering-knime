# 🎯 K-Means Clustering Analysis with KNIME Analytics Platform

Advanced customer segmentation using K-Means clustering algorithm with comprehensive validation, dimensionality reduction, and optimization techniques.

![KNIME Workflow](images/workflow_overview.png)

## 📊 Project Overview

This project implements a complete clustering pipeline using KNIME Analytics Platform to segment data into meaningful groups. The workflow includes data preprocessing, feature engineering, multiple k-value testing, validation metrics, and PCA-based visualization.

**Key Features:**
- Automated K-Means clustering with multiple k values (k=2, 3, 4, 5)
- Silhouette Coefficient validation for optimal cluster selection
- PCA (Principal Component Analysis) for dimensionality reduction and visualization
- Comprehensive data preprocessing and normalization
- Interactive visualizations and result exportation

## 🎯 Business Value

**Use Cases:**
- Customer segmentation for targeted marketing
- Risk profiling in financial services
- Product categorization
- Behavioral pattern identification
- Resource allocation optimization

**Benefits:**
- Data-driven decision making
- Improved targeting and personalization
- Optimized resource allocation
- Actionable business insights

## 🛠️ Technical Stack

- **Platform:** KNIME Analytics Platform 5.x
- **Algorithm:** K-Means with k-means++ initialization
- **Validation:** Silhouette Coefficient analysis
- **Dimensionality Reduction:** PCA (Principal Component Analysis)
- **Preprocessing:** Normalization, missing value handling, outlier treatment
- **Visualization:** Scatter plots, cluster distribution charts

## 📁 Project Structure

```
kmeans-clustering-knime/
│
├── README.md                     # This file
├── workflow/
│   └── KnimeClustering.knwf     # Complete KNIME workflow
│
├── images/
│   └── workflow_overview.png    # Visual workflow diagram
│
├── data/
│   └── sample_data.csv          # Sample dataset (synthetic)
│
├── results/
│   └── methodology.md           # Detailed methodology
│
└── documentation/
    ├── setup_guide.md           # Installation and setup
    └── interpretation_guide.md  # How to interpret results
```

## 🔍 Workflow Pipeline

### Phase 1: Data Preparation

**Input Processing:**
- Excel/CSV data import
- Missing value detection and imputation
- Outlier identification and treatment

**Feature Engineering:**
- Column filtering for relevant features
- Mathematical transformations
- Feature scaling and normalization

### Phase 2: Clustering Analysis

**K-Means Implementation:**
- Multiple k values tested: 2, 3, 4, 5 clusters
- K-means++ initialization for better convergence
- Iterative optimization until convergence

**Parallel Processing:**
- Simultaneous execution of different k values
- Efficient computational resource utilization
- Comparative analysis across configurations

### Phase 3: Validation & Optimization

**Silhouette Analysis:**
- Silhouette Coefficient calculation per cluster
- Overall clustering quality assessment
- Optimal k selection based on metrics

**Metrics Evaluated:**
- Cluster cohesion (intra-cluster distance)
- Cluster separation (inter-cluster distance)
- Silhouette Score range: [-1, 1], higher is better

### Phase 4: Dimensionality Reduction

**PCA Application:**
- Reduce features to 2D/3D for visualization
- Preserve maximum variance
- Enable interpretable cluster visualization

**Visualization:**
- Scatter plots with cluster coloring
- Cluster distribution analysis
- Visual validation of separation quality

### Phase 5: Results & Export

**Output Generation:**
- Cluster assignments for each data point
- Cluster profiles and characteristics
- Validation metrics summary
- Excel export for further analysis

## 📈 Key Results

### Clustering Performance

**Optimal Configuration:**
- **Recommended k:** [To be determined by your analysis]
- **Silhouette Score:** [Your result here]
- **Cluster Separation:** Clear distinction between groups
- **Convergence:** Achieved within [X] iterations

### Cluster Characteristics

*Note: Results depend on your specific dataset and analysis*

**Example Interpretation:**
- Cluster 1: [High-value segment characteristics]
- Cluster 2: [Medium-value segment characteristics]
- Cluster 3: [Low-value/at-risk segment characteristics]
- [Additional clusters based on optimal k]

## 🚀 Getting Started

### Prerequisites

**Required Software:**
- KNIME Analytics Platform 5.0 or higher
- Recommended: 8GB+ RAM for large datasets
- Excel/CSV compatible data source

**Download KNIME:**
```
https://www.knime.com/downloads
```

### Installation Steps

1. **Install KNIME Analytics Platform**
   - Download from official website
   - Follow installation wizard
   - Launch KNIME Workbench

2. **Clone this Repository**
   ```bash
   git clone https://github.com/jarpaivan-wq/kmeans-clustering-knime.git
   cd kmeans-clustering-knime
   ```

3. **Import Workflow**
   - Open KNIME Workbench
   - File → Import KNIME Workflow
   - Select `workflow/KnimeClustering.knwf`
   - Choose destination in your workspace

### Running the Analysis

**Step 1: Configure Data Source**
- Right-click on "Excel Reader" node
- Configure path to your data file
- Adjust column settings if needed

**Step 2: Adjust Parameters (Optional)**
- Modify k values for clustering
- Adjust normalization settings
- Configure PCA components

**Step 3: Execute Workflow**
- Right-click on workflow → Execute All
- Monitor execution progress
- Review results in output nodes

**Step 4: Analyze Results**
- Check Silhouette Coefficient values
- Review PCA visualizations
- Export cluster assignments
- Interpret business insights

## 📊 Sample Data

**Synthetic Dataset Provided:**
- **Records:** 1,000+ sample data points
- **Features:** Representative variables
- **Purpose:** Demonstration and testing
- **Format:** CSV file

**Note:** Replace with your own data for real analysis. Ensure data privacy and confidentiality when using production data.

## 🎓 Methodology

### Data Preprocessing Approach

1. **Missing Value Treatment**
   - Median imputation for numerical features
   - Mode imputation for categorical features
   - Removal of rows with excessive missing data (>50%)

2. **Outlier Handling**
   - IQR method for outlier detection
   - Capping at 1st and 99th percentiles
   - Optional: Outlier removal for extreme cases

3. **Feature Normalization**
   - StandardScaler (z-score normalization)
   - Ensures equal weight for all features
   - Critical for distance-based algorithms like K-Means

### K-Means Algorithm Configuration

**Initialization:** k-means++ for better starting centroids
**Distance Metric:** Euclidean distance
**Convergence Criteria:** 
- Maximum iterations: 300
- Tolerance: 1e-4
**Random State:** Fixed for reproducibility

### Optimal k Selection Strategy

**Quantitative Approach:**
- **Silhouette Analysis:** Primary metric
  - Score > 0.5: Good clustering
  - Score > 0.7: Strong clustering
  - Score < 0.3: Weak clustering

**Qualitative Approach:**
- Business interpretability
- Actionability of segments
- Resource constraints
- Practical implementation feasibility

### PCA Configuration

**Components:** 2-3 for visualization
**Variance Explained:** Target 70%+ cumulative variance
**Standardization:** Applied before PCA
**Interpretation:** Component loadings analysis

## 💡 Best Practices

### Data Preparation
- ✅ Clean data thoroughly before clustering
- ✅ Remove highly correlated features (>0.9)
- ✅ Ensure sufficient sample size (min 100 records per expected cluster)
- ✅ Normalize/standardize all numerical features

### Clustering Configuration
- ✅ Test multiple k values (minimum 3-5 different k's)
- ✅ Use multiple random initializations
- ✅ Validate results with domain knowledge
- ✅ Consider hierarchical clustering for initial k estimation

### Validation & Interpretation
- ✅ Always calculate Silhouette Scores
- ✅ Visualize clusters using PCA
- ✅ Profile each cluster (mean, median, distribution)
- ✅ Validate business interpretability

### Production Deployment
- ✅ Document cluster definitions clearly
- ✅ Create scoring rules for new data
- ✅ Monitor cluster stability over time
- ✅ Retrain periodically with new data

## 🔧 Customization Guide

### Adding More K Values

```
1. Duplicate existing K-Means node
2. Configure new k value
3. Connect to preprocessing branch
4. Add to comparison analysis
5. Include in Silhouette evaluation
```

### Changing Distance Metrics

```
1. Open K-Means Learner node
2. Navigate to Options tab
3. Select distance metric:
   - Euclidean (default)
   - Manhattan
   - Cosine
   - Custom
```

### Adjusting PCA Components

```
1. Open PCA Apply node
2. Set number of components (2-3 for visualization)
3. Review explained variance
4. Adjust if needed for better representation
```

## 📚 Additional Resources

### KNIME Learning
- [KNIME Official Documentation](https://docs.knime.com)
- [KNIME Hub - Workflow Examples](https://hub.knime.com)
- [KNIME YouTube Channel](https://youtube.com/knime)

### Clustering Theory
- Scikit-learn K-Means Documentation
- "Introduction to Data Mining" by Tan, Steinbach, Kumar
- "Cluster Analysis" by Brian Everitt

### Related Projects
- [Payment Intention Detection System](https://github.com/jarpaivan-wq/Search-Spider-Project-NLP)
- [Other projects by author]

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes
4. Test the workflow thoroughly
5. Commit your changes (`git commit -m 'Add improvement'`)
6. Push to the branch (`git push origin feature/improvement`)
7. Open a Pull Request

## 📧 Contact

**Iván A. Jarpa Manríquez**
- **Role:** Business Intelligence Analyst | Data Scientist
- **Experience:** 10+ years in analytics and debt recovery
- **Specialization:** Clustering, NLP, ML, Business Intelligence
- **GitHub:** [github.com/jarpaivan-wq](https://github.com/jarpaivan-wq)
- **LinkedIn:** [Your LinkedIn Profile]

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- KNIME Analytics Platform for providing excellent open-source data analytics tools
- The data science community for continuous knowledge sharing
- All contributors and users of this project

---

## 📝 Citation

If you use this workflow in your research or project, please cite:

```
Jarpa Manríquez, I. A. (2026). K-Means Clustering Analysis with KNIME Analytics Platform.
GitHub Repository: https://github.com/jarpaivan-wq/kmeans-clustering-knime
```

---

**⚡ Built with passion for data science and unsupervised learning**

*Last updated: January 2026*