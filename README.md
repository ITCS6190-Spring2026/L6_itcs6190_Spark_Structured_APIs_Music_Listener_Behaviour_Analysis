Music Streaming Analysis Using Spark Structured APIs
________________________________________
Overview
This project analyzes simulated music streaming behavior using Apache Spark Structured APIs (PySpark DataFrames).
The objective of this assignment is to demonstrate practical use of:
•	DataFrame transformations
•	Joins
•	Aggregations
•	Window functions
•	Ranking
•	Time-based filtering
•	Writing structured output files
The analysis processes generated listening logs and song metadata to extract insights about user listening patterns and behavior.
________________________________________
Dataset Description
Two CSV datasets are used in this project:
1. listening_logs.csv
Contains user listening activity.
Columns:
•	user_id
•	song_id
•	timestamp
•	duration_sec
Each row represents an individual song play event.
________________________________________
2. songs_metadata.csv
Contains song metadata information.
Columns:
•	song_id
•	title
•	artist
•	genre
•	mood
This dataset is joined with the listening logs to enable genre-level and user-level analysis.
________________________________________
Repository Structure
.
├── datagen.py
├── main.py
├── listening_logs.csv
├── songs_metadata.csv
├── outputs/
├── README.md
└── Requirements
•	datagen.py → Generates synthetic input data.
•	main.py → Contains all Spark Structured API transformations and analysis logic.
•	outputs/ → Stores structured results for each task.
________________________________________
Output Directory Structure
After running the Spark job, the following directories are generated:
outputs/
├── task1_user_favorite_genres/
├── task2_avg_listen_time_per_user/
├── task2_overall_avg_listen_time/
├── task3_genre_loyalty_top10/
└── task4_night_owl_users/
Each folder contains:
•	_SUCCESS
•	part-00000-xxxxx.csv (actual computed results)
________________________________________
Tasks and Outputs
Task 1 – User Favorite Genres
For each user:
•	Join listening logs with metadata
•	Compute total listening time per genre
•	Count number of plays per genre
•	Identify the favorite genre
Output:
outputs/task1_user_favorite_genres/
________________________________________
Task 2 – Average Listen Time
Task 2A – Average Listen Time per User
For each user:
•	Total plays
•	Total listening seconds
•	Average listening time per play
Output:
outputs/task2_avg_listen_time_per_user/
Task 2B – Overall Average Listen Time
Across all users:
•	Total plays
•	Total listening seconds
•	Overall average listening time
Output:
outputs/task2_overall_avg_listen_time/
________________________________________
Task 3 – Top 10 Genre Loyalty Scores
A custom loyalty score is calculated as:
loyalty_score = plays_in_genre / total_user_plays
Users are ranked by loyalty score and the top 10 users are selected.
Output:
outputs/task3_genre_loyalty_top10/
________________________________________
Task 4 – Night Owl Users (12 AM – 5 AM)
Identifies users who listen between midnight and 5 AM.
Metrics calculated:
•	Night play count
•	Night total listening seconds
•	Night average listening time
Output:
outputs/task4_night_owl_users/
________________________________________
Execution Instructions
Prerequisites
Ensure the following software is installed:
1.	Python 3.x
2.	PySpark
3.	Apache Spark
4.	Java 17 (Important – see note below)
________________________________________
Important Java Requirement
During development, an error occurred due to Java version incompatibility:
UnsupportedOperationException: getSubject is not supported
This happened because the environment was using Java 25, which is not fully compatible with Hadoop components used internally by Spark.
The issue was resolved by switching to Java 17:
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
hash -r
java -version
The version should display something similar to:
openjdk version "17.x.x"
After switching to Java 17, Spark executed successfully without errors.
________________________________________
Running the Analysis Tasks
Running Locally
1. Generate the Input Data
python3 datagen.py
This creates:
•	listening_logs.csv
•	songs_metadata.csv
________________________________________
2. Execute the Spark Analysis
spark-submit main.py
This will:
•	Print preview tables in the terminal
•	Create the outputs/ directory
•	Write results for all tasks
________________________________________
3. Verify the Outputs
Check generated folders:
ls outputs/
To inspect a specific result:
ls outputs/task1_user_favorite_genres
cat outputs/task1_user_favorite_genres/part-00000-*.csv
________________________________________
Errors and Resolutions
During development, a major issue encountered was a Java compatibility error when running Spark. The application initially failed with the error UnsupportedOperationException: getSubject is not supported. This occurred because the environment was using Java 25, which is not fully compatible with certain Hadoop components used internally by Spark. After identifying that the issue was related to the Java runtime rather than the Spark code itself, the problem was resolved by switching the environment to Java 17 using environment variables (JAVA_HOME and PATH). Once Java 17 was configured properly, Spark executed without errors.
Another issue occurred while running datagen.py, where the system returned ModuleNotFoundError: No module named 'pandas'. This was resolved by installing pandas using:
python3 -m pip install pandas
These challenges reinforced the importance of verifying environment compatibility when working with distributed systems like Spark. While the application logic was correct, runtime dependencies—particularly Java versions—significantly impacted execution. After resolving these configuration issues, the full analysis pipeline executed successfully, producing structured outputs for all required tasks.
Overall, this project demonstrated practical implementation of Spark Structured APIs, including joins, aggregations, window functions, ranking, and time-based filtering, while also highlighting the importance of proper environment setup when working with big data frameworks.

