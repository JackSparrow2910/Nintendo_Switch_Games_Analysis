# Nintendo_Switch_Games_Analysis
You can see main code [view_code](Nintendo_Switch_Games.py)<br>
Data are stored in [table](Nintendo_Switch_Games.csv)<br>
<br>
<b>---INSTALLATION---</b><br>
<br>
You must have Python 3.10 or above [Download Python](https://www.python.org/downloads/release/python-3120/)<br>
1. Download files<br>
2. Place these files in the same directory<br>
3. Open your system terminal in the same directory<br>
4. In the terminal enter these commands:<br>
- pip install pandas<br>
- pip install matplotlib<br>
- pip install numpy<br>
<br>
<b>---INFORMATION---</b><br>
<br>
This program filters, analyzes, and displays data from a table downloaded from Kaggle. The table contains the following columns: Position, Name, Publisher, Developer, VGChartz Score, Critic Score, User Score, Total Shipped, Release Date, and Last Update.

The program deletes all rows where VGChartz Score, Critic Score, and User Score are all NULL. It also fills remaining NULL values as follows:

If a row has only 1 NULL among the scores, that value is replaced with the average of the two remaining scores.

If a row has 2 NULL values among the scores, they are replaced with the value of the remaining non-NULL score.

The program adds a new column showing the average score for each game. It also displays statistical values (mean, median, mode, variance, and standard deviation).<br>
<img width="318" height="173" alt="Image" src="https://github.com/user-attachments/assets/d77fd033-26f4-451a-b4db-a3c884b3bfc3" /><br>
The program creates a bar chart showing the best game of each year (X-axis: Year, Y-axis: Score).
<img width="4000" height="4000" alt="Image" src="https://github.com/user-attachments/assets/eeed78e8-86c4-416e-b9c4-b52ba84eeac8" /><br>
It also creates a pie chart showing how many Nintendo Switch games were developed by Nintendo.
<img width="640" height="480" alt="Image" src="https://github.com/user-attachments/assets/e1528258-b4f9-4044-892c-a19ba494a2c7" /><br>
Finally, the program saves the updated CSV file and the two charts.
[Updated_File](update_nintendo_switch.csv)<br>
<br>
<b>---USED---</b><br>
<br>
-Pandas<br>
-NumPy<br>
-Matplotlib<br>
