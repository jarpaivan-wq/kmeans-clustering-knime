# 🛠️ Setup Guide - K-Means Clustering with KNIME

## Installation Requirements

### System Requirements

**Minimum:**
- CPU: Dual-core processor
- RAM: 4 GB
- Storage: 2 GB free space
- OS: Windows 7+, macOS 10.13+, Linux

**Recommended:**
- CPU: Quad-core processor or better
- RAM: 8 GB or more
- Storage: 5 GB free space
- SSD for better performance

### Software Requirements

1. **KNIME Analytics Platform**
   - Version: 5.0 or higher
   - Download: https://www.knime.com/downloads
   - License: Free (Open Source)

2. **Java Runtime Environment**
   - JRE 11 or higher (included with KNIME)
   - Automatic installation during KNIME setup

3. **Optional: Python Integration**
   - Python 3.8+ for extended functionality
   - Not required for basic clustering workflow

## Step-by-Step Installation

### 1. Download KNIME Analytics Platform

**Windows:**
```
1. Visit: https://www.knime.com/downloads
2. Click "Download KNIME Analytics Platform"
3. Select Windows installer (.exe)
4. Choose 64-bit version
```

**macOS:**
```
1. Visit: https://www.knime.com/downloads
2. Select macOS package (.dmg)
3. Open downloaded file
4. Drag KNIME to Applications folder
```

**Linux:**
```
1. Visit: https://www.knime.com/downloads
2. Select Linux package (.tar.gz)
3. Extract: tar -xzf knime_*.tar.gz
4. Run: ./knime
```

### 2. Install KNIME

**Windows Installation:**
```
1. Run downloaded .exe file
2. Follow installation wizard
3. Accept license agreement
4. Choose installation directory
5. Select components (default: all)
6. Create desktop shortcut (recommended)
7. Click Install
8. Launch KNIME after installation
```

**First Launch:**
- KNIME will create a workspace directory
- Default location: C:\Users\[username]\knime-workspace (Windows)
- Select or create workspace when prompted

### 3. Configure KNIME Workspace

**Initial Configuration:**
1. Launch KNIME Analytics Platform
2. Select workspace location
3. Wait for KNIME to load extensions
4. Close welcome screen

**Verify Installation:**
```
Help → About KNIME Analytics Platform
Check version: Should be 5.0+
```

## Project Setup

### 1. Clone or Download Repository

**Option A: Git Clone (Recommended)**
```bash
git clone https://github.com/jarpaivan-wq/kmeans-clustering-knime.git
cd kmeans-clustering-knime
```

**Option B: Manual Download**
```
1. Visit GitHub repository
2. Click "Code" → "Download ZIP"
3. Extract to desired location
```

### 2. Import Workflow into KNIME

**Method 1: Drag and Drop**
```
1. Open KNIME Workbench
2. Navigate to workflow file: workflow/KnimeClustering.knwf
3. Drag file into KNIME Explorer panel
4. Drop in workspace (left panel)
5. Workflow will be imported automatically
```

**Method 2: File Menu**
```
1. File → Import KNIME Workflow
2. Select archive file: workflow/KnimeClustering.knwf
3. Choose destination in workspace
4. Click Finish
```

**Method 3: From KNIME Hub (If Available)**
```
1. File → Import KNIME Workflow from Hub
2. Search for "K-Means Clustering Analysis"
3. Select and import
```

### 3. Configure Data Source

**Prepare Your Data:**
```
Supported formats:
- Excel (.xlsx, .xls)
- CSV (.csv)
- Database connections
- Text files (.txt, .tsv)

Requirements:
- Numerical features for clustering
- Column headers in first row
- Clean or manageable missing values
```

**Update Excel Reader Node:**
```
1. Double-click "Excel Reader" node
2. Browse → Select your data file
3. Configure:
   - Sheet name
   - Column headers
   - Data range (optional)
4. Click OK
```

**Using Sample Data:**
```
1. Use provided: data/sample_clustering_data.csv
2. Configure CSV Reader node
3. Path: [your-path]/sample_clustering_data.csv
```

### 4. Adjust Workflow Parameters

**K-Means Configuration:**
```
For each K-Means node:
1. Double-click node
2. Adjust parameters:
   - Number of clusters (k)
   - Max iterations (default: 300)
   - Initialization method (k-means++)
   - Random seed (for reproducibility)
3. Apply changes
```

**Normalization Settings:**
```
1. Open "Normalizer" node
2. Select normalization method:
   - Min-Max normalization
   - Z-Score normalization (recommended)
3. Choose columns to normalize
```

**PCA Configuration:**
```
1. Open "PCA" node
2. Set number of components (2-3 for visualization)
3. Enable variance threshold if needed
```

## Execution Guide

### Running the Workflow

**Full Execution:**
```
1. Right-click on workflow name (top level)
2. Select "Execute All"
3. Monitor progress in console
4. Wait for all nodes to turn green
```

**Partial Execution:**
```
1. Select specific node
2. Right-click → Execute
3. Only selected node and dependencies run
```

**Reset and Re-run:**
```
1. Right-click workflow
2. Select "Reset"
3. All nodes turn yellow (unexecuted)
4. Execute again as needed
```

### Viewing Results

**Cluster Assignments:**
```
1. Right-click on output node
2. Select "Data Preview"
3. View cluster assignments in table
```

**Visualizations:**
```
1. Scatter Plot nodes show automatically
2. Double-click for interactive view
3. Zoom, pan, and explore clusters
```

**Export Results:**
```
1. Configure "Excel Writer" node
2. Set output path
3. Execute node
4. Results saved to specified location
```

## Troubleshooting

### Common Issues

**Issue 1: Workflow won't import**
```
Solution:
- Verify KNIME version (5.0+)
- Check file is not corrupted
- Try alternative import method
- Restart KNIME
```

**Issue 2: Excel Reader fails**
```
Solution:
- Verify file path is correct
- Check file permissions
- Ensure file is not open in Excel
- Try CSV format instead
```

**Issue 3: Memory errors**
```
Solution:
- Increase KNIME memory allocation:
  File → Preferences → KNIME → Memory
- Close unnecessary applications
- Reduce dataset size for testing
- Use data sampling nodes
```

**Issue 4: Nodes show errors (red)**
```
Solution:
- Double-click node to see error message
- Check input data format
- Verify column names and types
- Reset and re-execute
```

### Performance Optimization

**For Large Datasets:**
```
1. Use sampling for initial testing
2. Increase memory allocation
3. Enable parallel execution
4. Consider chunking data
```

**Memory Configuration:**
```
1. File → Preferences → KNIME
2. Set max memory: 4096 MB or higher
3. Restart KNIME
```

## Next Steps

After successful setup:

1. ✅ Run with sample data
2. ✅ Verify results make sense
3. ✅ Try with your own data
4. ✅ Experiment with parameters
5. ✅ Explore different k values
6. ✅ Analyze cluster profiles

## Additional Resources

**KNIME Documentation:**
- Official Guide: https://docs.knime.com
- Video Tutorials: https://www.knime.com/learning
- Community Forum: https://forum.knime.com

**Support:**
- GitHub Issues: [Repository Issues Page]
- Email: [Your contact]

## Updates

**Check for Updates:**
```
Help → Check for Updates
Install available updates
Restart KNIME
```

---

**Setup complete! You're ready to start clustering.** 🚀

For questions or issues, please open an issue on GitHub.