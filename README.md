# AIT Library Study Room Utilization Analysis

## Overview
This project analyzes the utilization of study rooms in the AIT Library using booking datasets and Python-based data analysis. The goal is to identify underutilization patterns and propose solutions to optimize room allocation and enhance student collaboration.

## Features
- Aggregates daily booking data from CSV files
- Calculates occupancy rates, peak/off-peak utilization, and temporal trends
- Visualizes room usage, time-of-day patterns, and monthly trends
- Performs root cause analysis for underutilization
- Quantifies business impact and improvement opportunities

## Key Findings
- **Average room occupancy:** 42.3% (Target: 70-80%)
- **Peak utilization gap:** 37.7% below optimal
- **Off-peak slots unbooked:** 68%
- **Consistent underutilization across months**
- **16,117 available slots** signal missed collaboration opportunities

## Solution Proposal
Development of an **AIT PeerConnect Application**:
- Real-time room availability and booking
- Smart matching for study groups
- Integration with academic schedules
- Community features for collaboration

## Usage
1. Place daily booking CSV files in the `./csv/` directory.
2. Run the Jupyter notebook `Library Room Utilization Analysis.ipynb` to perform the analysis.
3. Review visualizations and summary statistics for actionable insights.

## Requirements
- Python 3.x
- pandas, matplotlib, seaborn, scipy, numpy

## Success Metrics
- Increased room occupancy rate
- Improved student collaboration
- Enhanced resource allocation

## License
This project is for educational and analytical purposes.
