# BCI Cognitive Analysis Project

A comprehensive Brain-Computer Interface (BCI) analysis project that examines cognitive patterns and engagement metrics across different demographic groups during content consumption.

## 📊 Project Overview

This project analyzes EEG data to understand cognitive engagement patterns across different user demographics (age and gender groups) when consuming various types of social media content (reels). The analysis focuses on measuring concentration, relaxation, stress, and fatigue levels to create cognitive profiles.

## 🧠 Key Features

- **Multimodal Engagement Score (MES)**: A weighted formula combining concentration, relaxation, stress, and fatigue indicators
- **Demographic Analysis**: Cognitive profiling across 4 user groups (18F, 18M, 19F, 19M)
- **Content Genre Analysis**: Engagement analysis across 5 content categories (humour, motivation, health, tragedy, lifestyle)
- **Machine Learning Classification**: Multiple ML models to predict user demographic categories
- **Baseline Normalization**: Data preprocessing with baseline adjustment for accurate measurements

## 📁 Project Structure

```
finalBCI/
├── datasets_by_category/          # Raw EEG session data
│   ├── 18F_*.csv                 # 18-year-old female sessions
│   ├── 18M_*.csv                 # 18-year-old male sessions
│   ├── 19F_*.csv                 # 19-year-old female sessions
│   ├── 19M_*.csv                 # 19-year-old male sessions
│   └── *_extracted_values.csv    # Baseline values for normalization
├── Final.ipynb                   # Main analysis notebook
└── README.md                     # Project documentation
```

## 🔬 Data Analysis Components

### 1. Cognitive Profiling

- **Engagement Score**: Weighted combination of alpha, beta, and fatigue metrics
- **Beta/Alpha Ratio**: Cognitive activity indicator
- **Beta/Theta Ratio**: Attention and alertness measure
- **Concentration Index**: Focus level measurement
- **Stress Levels**: Psychological stress indicators
- **Fatigue Score**: Mental exhaustion measurement

### 2. Content Genre Mapping

- **Humour**: Reels 1-3, 17, 24-26
- **Motivation**: Reels 4, 17, 24-26
- **Health**: Reels 5-6, 20-21
- **Tragedy**: Reels 7-9, 13-15, 23, 28-30
- **Lifestyle**: Reels 10-12, 16, 18-19, 22

### 3. Machine Learning Models

- Logistic Regression
- K-Nearest Neighbors
- Support Vector Machine
- Random Forest
- Gradient Boosting

## 📈 Key Findings

### Cognitive Profiles by Demographics

- **18M**: Highest engagement scores and beta/alpha ratios
- **19F**: Moderate engagement with balanced cognitive indicators
- **18F**: Lower engagement but stable stress levels
- **19M**: Variable engagement patterns with higher fatigue

### Most Engaging Content Genres

- **18F**: Health content (54.77 engagement score)
- **18M**: Health content (59.03 engagement score)
- **19F**: Motivation content (54.40 engagement score)
- **19M**: Humour content (57.91 engagement score)

## 🛠️ Technical Requirements

### Dependencies

```python
pandas
numpy
seaborn
matplotlib
scikit-learn
```

### Data Format

Each session CSV contains columns for:

- Time_s, FatigueScore, AlphaGravity, ConcentrationIndex, RelaxationIndex
- ReverseFatigue, AccumulatedFatigue, Theta, Alpha, Beta
- ThetaPeak_Hz, AlphaPeak_Hz, BetaPeak_Hz, Chill, Stress
- Focus, Anger, SelfControl

## 🚀 Usage

1. **Clone the repository**:

   ```bash
   git clone <repository-url>
   cd finalBCI
   ```

2. **Install dependencies**:

   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn
   ```

3. **Run the analysis**:

   ```bash
   jupyter notebook Final.ipynb
   ```

4. **Execute cells** in the notebook to run different analysis components:
   - Cell 0: Basic cognitive profiling
   - Cell 1: Comprehensive analysis with baseline normalization
   - Cell 2: Machine learning classification models

## 📊 Analysis Workflow

1. **Data Loading**: Read session CSVs and corresponding baseline values
2. **Preprocessing**: Normalize data by subtracting baseline measurements
3. **Feature Engineering**: Calculate engagement scores and cognitive ratios
4. **Statistical Analysis**: Generate demographic and genre-based summaries
5. **Machine Learning**: Train classification models for demographic prediction
6. **Visualization**: Create confusion matrices and performance metrics

## 🎯 Research Applications

- **Content Recommendation**: Optimize content delivery based on demographic cognitive patterns
- **Mental Health**: Monitor stress and fatigue levels in real-time
- **Educational Technology**: Adapt learning content based on engagement metrics
- **User Experience**: Improve interface design based on cognitive load analysis

## 📝 Methodology

- **Baseline Normalization**: Each session is normalized against individual baseline measurements
- **Weighted Scoring**: MES formula uses configurable weights for different cognitive indicators
- **Statistical Validation**: Multiple ML models ensure robust demographic classification
- **Temporal Analysis**: 30-reel sessions analyzed for engagement patterns over time

## 🔮 Future Enhancements

- Real-time BCI data processing
- Extended demographic categories
- Additional content genres
- Longitudinal cognitive tracking
- Mobile application integration

## 📄 License

This project is for research and educational purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📞 Contact

For questions or collaborations, please open an issue in this repository.
