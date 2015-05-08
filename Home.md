
Vehicle Track Performance Program
Purpose: The purpose of this project is to give the student additional experience in using file I/O, functions, arrays and strings. Arrays will be used to store and process data.
Due Date: 1:40 pm on the day of your final.
Data file description: 
Four data files (CAR1.DAT, CAR2.DAT, DAR3.DAT and CAR4.DAT ) are available in Blackboard in the final project folder. Each file contains track results with the following format:
• The test vehicle number (line 1).
• The test date (line 2).
• The test driver (line 3).
• Time, t, in seconds and distance, x, in feet (one pair of (t,x) values per line for all other lines)



1.4     125.4
1.6     156.6
1.8     190.4
2.0     226.6
2.2     265.3
2.4     306.1
2.6     348.9
2.8     393.5
3.0     439.9
3.2     488.0
3.4     537.7
3.6     588.8
3.8     641.2
4.0     694.6
4.2     749.2
4.4     804.7
4.6     861.2
4.8     918.4
5.0     976.2

Background:










Programming Requirements:
Write a C++ program that will accomplich the folllowing: (40 points)
1. Create a flowchart and write the pseudo code for the following prior to coding. ( 1 point)
2. The program asks a user which data file is to be used. Read the file name as string data, and open the file using a string variable. (2 points)
3. The program  reads the vehicle number, date and driver name as stings. Assume the file contains a maximum of 30 data points. (2 points)
4. Define arrrays for velocity (ft/sec) and acceleration (ft/sec2). Use a separate function to calculate each of these arrays. For example Velocity(t,x,v,size) where t and x are input arrrays, v is the output array and size are the number of data points.  (6 points)
5. Write a general array that can find the average of any array. Call this function twice, once to calculate the average velocity and once for the average acceleration. (4 points)
6. Write a general array that can find the maximum of any array. Call this function twice, once to calculate the maximum velocity and once for the maximum acceleration (4 points)
7. The output of the program is sent to a data file. The name of the file is specified by the user. Include the following in the datafile
test vehicle number (1 point)
test date (1 point)
driver (1 point)
averave velocity (2 points)
average acceleeraton (2 points)
maximum velocity (2 points)
maximun acceleration (2 points)
values for time, distance, velocity, acceleration for each ot the data points in the input data files (4 number per line) (4 points)
8. Run your program against any two of the data files. Demonstrate the program to your   instructor prior to final submission. (4 points)
9. Submit your program as a .txt file. Append the results of your two test runs. (2 points)