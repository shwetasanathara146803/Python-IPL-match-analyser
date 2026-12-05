🏏 IPL Match Analyzer
A Python-based data analysis project that analyses historical Indian Premier League (IPL) match data using Pandas, NumPy and Matplotlib.
📌 Project Overview
IPL Match Analyzer is a menu-driven Python application designed to analyse historical IPL match data. The main objective is to understand whether winning the toss gives a team an advantage in winning the match.

The project also analyses team performance, venue statistics, player achievements and head-to-head records between IPL teams.
🎯 Objectives
- Load and analyse real IPL match data.
- Clean missing and inconsistent data.
- Calculate team-wise wins and win percentages.
- Analyse the relationship between toss results and match results.
- Compare batting-first and fielding-first performance at different venues.
- Identify the top 10 Player of the Match award winners.
- Compare the historical performance of two IPL teams.
- Represent data using charts and graphs.
🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- VS Code
📂 Project Structure
IPL-Match-Analyzer/
│
├── main.py
├── ipl_analysis.py
├── matches.csv
├── summary.txt
└── README.md


⚙️ Features
1. Dataset Overview: Displays dataset rows, columns, data types and missing values.
2. Team Performance: Calculates matches played, matches won and win percentage.
3. Toss Analysis: Calculates how often the toss winner also wins the match.
4. Venue Analysis: Compares batting-first and fielding-first results.
5. Top 10 Players: Displays the most frequent Player of the Match award winners.
6. Head-to-Head Record: Compares the historical performance of two IPL teams.
7. Data Visualization: Generates three different charts using Matplotlib.
8. Save Report: Saves analysis results into a text file.
📊 Charts and Visualizations
1. Bar Chart – Wins by Each Team
Displays the total number of matches won by each IPL team. It helps identify and compare team performance.
2. Pie Chart – Toss Winner Match Result
Shows whether the team winning the toss also won the match. It compares toss winners who won and lost their matches.
3. Line Chart – Matches Played in Each Season
Displays the number of IPL matches played in different seasons and helps understand changes over the years.
📁 Dataset
The project uses historical IPL match data available on Kaggle.

Dataset: IPL Complete Dataset (2008–2020)

Source: Kaggle – IPL Complete Dataset

Download matches.csv and place it in the project folder before running the application.
🚀 Installation and Execution
Step 1: Install Python Libraries
pip install pandas numpy matplotlib


Step 2: Download the Dataset

Download the IPL dataset from Kaggle and place matches.csv in the project folder.

Step 3: Open the Project

Open the project folder in VS Code.

Step 4: Run the Program
python main.py


Step 5: Select an Option

Choose the required analysis from the menu displayed in the terminal.
📋 Main Menu
========== IPL MATCH ANALYZER ==========

1. Dataset overview
2. Team performance
3. Toss analysis
4. Venue analysis
5. Top Player of the Match winners
6. Head-to-head record
7. Show charts
8. Save report
0. Exit


📈 Expected Output
The application provides:
- Dataset information and statistics.
- Team-wise match performance.
- Toss-winning analysis.
- Venue-wise match comparisons.
- Top Player of the Match award winners.
- Head-to-head team comparisons.
- Graphical representations of IPL statistics.
- A saved text report containing analysis results.
Actual results depend on the dataset used and the calculations performed by the program.
🎓 Learning Outcomes
Through this project, we learn how to:
- Work with real-world datasets using Pandas.
- Perform numerical calculations using NumPy.
- Clean and process data.
- Analyse sports statistics.
- Create charts using Matplotlib.
- Develop a menu-driven Python application.
- Generate reports from analysed data.
📌 Conclusion
IPL Match Analyzer provides a simple and effective way to understand historical IPL match statistics. It helps analyse team performance, toss results, venue records and player achievements through data analysis and visualization.

The project uses actual historical match data to determine whether winning the toss provides an advantage in winning an IPL match.
👩‍💻 Project Information
- Project Name: IPL Match Analyzer
- Programming Language: Python
- Project Type: Data Analysis
- Libraries: Pandas, NumPy and Matplotlib
- IDE: Visual Studio Code
