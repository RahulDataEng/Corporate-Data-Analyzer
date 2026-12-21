# 📊 Corporate Data Analyzer

### A Python-Based Desktop Application for Automated Data Analysis, Report Generation & Visualization

## 📌 Project Overview

**Corporate Data Analyzer** is a Python-based desktop application designed to simplify corporate data exploration, automated reporting, and data visualization.

The application provides an integrated interface where users can import Excel or CSV datasets, explore tabular records, generate customized summary reports, and create professional charts without manually writing complex analysis queries or code.

It streamlines the data analysis workflow by bringing data loading, report generation, and visualization capabilities together in a single desktop application.
![Main Interface](main_Interface.png)
## ✨ Key Features

### 1. 📂 File Import & Data Preview
- **Excel & CSV Support:** Import `.xlsx` and `.csv` datasets directly into the application.
- **Seamless Data Loading:** Load datasets using an integrated file browser.
- **Data Preview:** View and verify imported tabular records within the application.
- **Data Readiness:** Explore your dataset before performing analysis.

### 2. 📑 Automated Report Builder
- **Flexible Grouping:** Group datasets using any available text-based column.
- **Multiple Aggregation Functions:** Calculate:
  - Sum
  - Mean
  - Average
  - Count
  - Median
- **Dynamic Analysis:** Perform calculations on numeric columns such as Unit Price, Quantity, and Discount.
- **Live Report Preview:** Preview customized summary tables directly inside the application.
- **Report Export:** Export generated summary reports for further analysis and documentation.

### 3. 📈 Interactive Chart Builder
- **Multiple Chart Types:** Generate different visualizations, including:
  - Pie Chart
  - Bar Chart
  - Line Chart
- **Chart Preview:** Inspect generated visualizations before exporting.
- **PNG Export:** Save charts as high-resolution PNG images.
- **Presentation Ready:** Use exported charts in reports, presentations, and business documentation.

## 🔄 Application Workflow

1. **Load Dataset:** Launch the application and import an Excel or CSV file.
2. **Explore Data:** Preview the imported records within the interface.
3. **Configure Report:** Select a text column for grouping and a numeric column for analysis.
4. **Generate Summary:** Choose an aggregation method and preview the results.
5. **Export Report:** Save the generated summary for external use.
6. **Create Visualization:** Navigate to the Chart Builder and select your preferred chart type.
7. **Export Chart:** Preview and save your visualization as a PNG image.

## 🛠️ Technical Architecture

The application follows an **Object-Oriented Programming (OOP)** approach to maintain modularity, readability, and organized code structure.

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data loading, manipulation, and aggregation |
| Matplotlib | Chart generation and visualization |
| OpenPyXL | Excel file reading and writing |
| Tkinter | Desktop graphical user interface |

### Object-Oriented Foundation

- **Modular Design:** Python classes organize data loading, report generation, and chart rendering.
- **Data Processing:** Pandas handles efficient tabular data operations.
- **Visualization:** Matplotlib generates charts from analyzed datasets.
- **User-Friendly Interface:** Desktop interface simplifies the complete analysis workflow.

## ⚙️ Prerequisites & Installation

### Requirements
- Python 3.8 or higher
- Windows or another Python-supported operating system
- Required Python libraries

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Corporate-Data-Analyzer.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Corporate-Data-Analyzer
```

### Step 3: Install Required Libraries

```bash
pip install pandas matplotlib openpyxl
```

### Step 4: Run the Application

```bash
python "Data Analysis Project.py"
```

## 📁 Project Structure

```text
Corporate-Data-Analyzer/
│
├── Data Analysis Project.py   # Main application script
│
├── README.md                  # Project documentation
│
└── Dataset/                   # Sample datasets (optional)
```

## 📖 Usage Guide

### Loading Your Dataset

1. Launch the Corporate Data Analyzer application.
2. Use the file browser to select your Excel or CSV dataset.
3. The application loads and displays the dataset records.
4. Review the imported data before starting the analysis.

### Customizing Summary Reports

1. Navigate to the **Report Builder** tab.
2. Select a text column for grouping your data.
3. Choose a numeric column, such as Unit Price, Quantity, or Discount.
4. Select an aggregation method (Sum, Mean, Average, Count, or Median).
5. Click **Preview Report** to inspect the summarized results.
6. Click **Export Report** to save your generated report.

### Generating Charts

1. Navigate to the **Chart Builder** tab.
2. Select your preferred chart type (Pie, Bar, or Line).
3. Configure the required chart data.
4. Preview the visualization within the application.
5. Export your chart as a PNG image.

## 🎯 Project Objectives

- Simplify corporate data analysis through desktop automation.
- Reduce manual effort in generating summary reports.
- Make data exploration accessible through a user-friendly interface.
- Convert raw datasets into meaningful business insights.
- Support better data interpretation through graphical visualizations.

## 🚀 Future Enhancements

- Additional chart types and visualization options.
- Advanced filtering and sorting functionality.
- Automated PDF and Excel report generation.
- Dashboard-style data visualization.
- Enhanced data-cleaning capabilities.
- Support for additional data formats.

## 👨‍💻 Author

**Rahul Kumar Shah**

Aspiring Data Analyst | Python Programmer | SQL & Excel Enthusiast

Passionate about data analytics, Python automation, and transforming raw data into meaningful business insights.

---

⭐ **If you find this project useful, consider giving the repository a star!**

💡 Suggestions, feedback, and contributions are always welcome.
