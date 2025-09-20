# Python Open Labs with Polars

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://python.org)
[![Polars](https://img.shields.io/badge/Polars-Latest-green.svg)](https://pola.rs)

A comprehensive collection of hands-on Python data science labs using **Polars**, a modern, high-performance data manipulation library. These materials provide an introduction to core concepts for working with data in Python and were originally designed for instructor-led open lab sessions.

## 🚀 What is Polars?

Polars is a blazingly fast DataFrame library implemented in Rust with Python bindings. It offers:
- **10-100x faster** than pandas for many operations
- **Lazy evaluation** for optimal performance
- **Expression-based API** for intuitive data manipulation
- **Memory efficient** with automatic query optimization

## 📚 Lab Overview

Each lab consists of guided activities covering specific concepts followed by extended open time for self-guided practice. All labs include:
- Interactive Jupyter notebooks
- Real-world datasets from the Museum of Modern Art (MoMA)
- Hands-on exercises and challenges
- Solutions and filled notebooks

## 🎯 Lab Series

### Lab 1: Reading, Exploring, and Writing Data
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_1_reading_exploring_and_writing_data_with_polars/Open_Lab_1_reading_exploring_and_writing_data_with_polars.ipynb)

**Topics Covered:**
- Introduction to Polars DataFrames
- Reading various data formats (CSV, Excel, JSON)
- Basic data exploration and inspection
- Writing data to different formats

**Skills Developed:**
- Data loading and inspection
- Understanding data structure and types
- Basic data manipulation

---

### Lab 2: Working with Multiple Datasets
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_2_working_with_multiple_datasets_in_polars/Open_Lab_2_working_with_multiple_datasets_in_polars.ipynb)

**Topics Covered:**
- Loading multiple datasets
- Data joining and merging operations
- Combining datasets effectively
- Data preparation for analysis

**Skills Developed:**
- Data integration techniques
- Understanding different join types
- Dataset combination strategies

---

### Lab 3: Data Wrangling
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_3_data_wrangling_with_polars/Open_Lab_3_data_wrangling_with_polars.ipynb)

**Topics Covered:**
- Data cleaning and normalization
- Handling missing values
- String manipulation and text processing
- Date and time operations
- Data transformation techniques

**Skills Developed:**
- Data cleaning workflows
- Missing data strategies
- Text and date processing

---

### Lab 4: Exploratory Data Analysis
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_4_exploratory_analysis_with_polars/Open_Lab_4_exploratory_analysis_with_polars.ipynb)

**Topics Covered:**
- Summary statistics and descriptive analysis
- Data aggregation and grouping
- Statistical analysis with Polars
- Pattern discovery and insights

**Skills Developed:**
- Exploratory data analysis
- Statistical thinking
- Data summarization techniques

---

### Lab 5: Data Visualization
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_5_visualization_with_polars/Open_Lab_5_visualization_with_polars.ipynb)

**Topics Covered:**
- Creating visualizations with matplotlib
- Plot customization and styling
- Multiple plot types and layouts
- Integration with other visualization libraries

**Skills Developed:**
- Data visualization principles
- Plot design and customization
- Visual data exploration

## 🛠️ Getting Started

### Option 1: Google Colab (Recommended)
Click any "Open in Colab" button above to run the notebooks directly in your browser. No setup required!

### Option 2: Local Installation
```bash
# Clone the repository
git clone https://github.com/NCSU-Libraries/python-open-labs.git
cd python-open-labs

# Install dependencies
pip install polars matplotlib seaborn jupyter

# Launch Jupyter
jupyter notebook
```

### Option 3: Using Conda
```bash
# Create a new environment
conda create -n polars-labs python=3.9
conda activate polars-labs

# Install Polars and dependencies
conda install -c conda-forge polars matplotlib seaborn jupyter
```

## 📊 Datasets

All labs use real-world datasets from the **Museum of Modern Art (MoMA)** collection, including:
- Artwork information and metadata
- Artist biographical data
- Exhibition and acquisition records
- Collection statistics

These datasets are accessible in the [NC State University Libraries Data & Visualization Teaching Datasets repository](https://github.com/ncsu-libraries-data-vis/teaching-datasets/tree/main/moma_data).

## 🎓 Learning Path

**Beginner Path:**
1. Start with Lab 1 to understand Polars basics
2. Progress through Labs 2-3 for data manipulation skills
3. Complete Labs 4-5 for analysis and visualization

**Advanced Path:**
- Jump to specific labs based on your interests
- Use the filled notebooks as reference materials
- Experiment with the datasets in your own projects

## 🤝 Contributing

We welcome contributions! Please feel free to:
- Report issues or bugs
- Suggest improvements
- Submit pull requests
- Share your solutions and extensions

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Credits

**Original Authors:** Claire Cahoon and Walt Gurley (NC State University Libraries)

**Adapted from:** Previous workshop materials by Scott Bailey and Simon Wiles (Stanford Libraries)

**Data Source:** Museum of Modern Art (MoMA) collection datasets
- Original datasets: [MoMA collection GitHub repository](https://github.com/MuseumofModernArt/collection)
- [![DOI](https://zenodo.org/badge/doi/10.5281/zenodo.4408594.svg)](https://doi.org/10.5281/zenodo.4408594)

## 🔗 Related Resources

- [Polars Documentation](https://pola.rs/)
- [Polars User Guide](https://pola.rs/user-guide/)
- [Polars API Reference](https://pola.rs/py-polars/html/reference/)
- [NC State Libraries Data & Visualization Services](https://www.lib.ncsu.edu/data-visualization)

## 📝 Filled Notebooks (Solutions)

For reference and learning, you can also access the completed versions of all notebooks:

### Lab 1: Reading, Exploring, and Writing Data
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_1_reading_exploring_and_writing_data_with_polars/filled_Open_Lab_1_reading_exploring_and_writing_data_with_polars.ipynb)

### Lab 2: Working with Multiple Datasets
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_2_working_with_multiple_datasets_in_polars/filled_Open_Lab_2_working_with_multiple_datasets_in_polars.ipynb)

### Lab 3: Data Wrangling
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_3_data_wrangling_with_polars/filled_Open_Lab_3_data_wrangling_with_polars.ipynb)

### Lab 4: Exploratory Data Analysis
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_4_exploratory_analysis_with_polars/filled_Open_Lab_4_exploratory_analysis_with_polars.ipynb)

### Lab 5: Data Visualization
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/NCSU-Libraries/python-open-labs/blob/polars/Open_Lab_5_visualization_with_polars/filled_Open_Lab_5_visualization_with_polars.ipynb)

---

**Ready to start your data science journey with Polars?** 🚀

Choose any lab above and click "Open in Colab" to begin!