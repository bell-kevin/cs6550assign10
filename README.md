<a name="readme-top"></a>

# 


Skip To Content
Dashboard

    Kevin Bell
    Account
    Dashboard
    Courses
    Groups
    Calendar
    Inbox
    History
    Kaltura
    My Media
    Help


      

    CS 6550 ONL Spring 2026 31855AssignmentsModule 10 Assignment: Concurrency Control

Spring 2026

    Home
    Announcements
    Modules
    Assignments
    Discussions
    Quizzes
    Grades
    Syllabus
    People
    Chat
    Starfish
    Course Evaluations
    Zoom
    Lucid (Whiteboard)
    VitalSource Course Materials
    Simple Syllabus
    Student Resources

Module 10 Assignment: Concurrency Control
Module 10 Assignment: Concurrency Control
Due: Mon Mar 30, 2026 11:59pmDue: Mon Mar 30, 2026 11:59pm
Ungraded, 100 Possible Points100 Points Possible
Attempt
In Progress
NEXT UP: Submit Assignment
Unlimited Attempts Allowed
Module 10 Assignment: Concurrency Control
📜 Purpose

Follow these instructions to complete the assignment effectively. This task requires you to engage with key concepts from [topic], applying your understanding through [research, analysis, or practical tasks]. This assignment will reinforce foundational knowledge, helping you prepare for more advanced applications later in the course. Ensure you complete each part as outlined in the requirements to achieve the assignment goals.
🏆 Goals

    Understand the fundamentals of [topic].
    Compare and contrast [specific aspects or items].
    Apply [concepts or skills] to a real-world scenario.
    Develop critical thinking skills through [analysis or reflection].

📋 Requirements

Question 1 (25 points):

Consider Figure 18.11 of the book. Also available as part of db-book slide (slide 18.19).

![p](https://github.com/bell-kevin/cs6550assign10/blob/main/Screenshot%202026-03-29%20143928.png)

Consider the following three transactions in a schedule.

T1: lock(D), Lock(G), Lock(H), Unlock(D), Unlock(G), Unlock(H)

T2: Lock(E), Lock(I), unlock(I), unlock(E)

T3: Lock(B), Lock(F), Lock(E), Lock(I), Unlock(B), Unlock(I), Lock(B), Unlock(B), Unlock(E), Unlock(F)

Does this schedule follow Tree protocol? Yes or No? Why?

 

Consider the following two transactions in a schedule

T1: Lock(A), Lock(B) Lock(G), Unlock(G), Unlock(B), Unlock(A)

T2: Lock(E), Lock(I), Unlock(E), Unlock(I)

Does this schedule follow Tree Protocol? Yes or No? Why?

 

Question 2 (25 points):

Consider five transactions T1, T2, T3, T4, and T5. 

Assume that each data items mentioned below is held in exclusive mode and requested in exclusive mode. 

T1 holds data item A, B and requests data item C. 

T2 holds data item C and D and requests data item E and F. 

T3 holds data time E and requests data item A

T4 hods data item F and requests data item G. 

T5 holds data item G and requests data item D and E. 

Are the transactions in deadlock (Use wait for graph to determine)? If so, I want to come out of the deadlock by rollbacking minimum number of transactions. How can I do it?

Question 3 (25 points):

TS(T1) = 1 TS(T2) = 2 TS(T3) = 3

R-TS(A) = W-TS(A) = R-TS(B) = W-TS(B) = R-TS(C) = W-TS(C) = 0

Does the following schedule follow TimeStamp Ordering protocol (TSO)? Show your work by showing changes in the values in R-TS and W-TS of A,B and C with each operation performed in each of the transactions. 
Timestamp Protocol Q3 Table T1 	T2 	T3
READ(A) 		
WRITE(A) 		
READ(B) 		
	READ(B) 	
	READ(C) 	
		READ(A)
WRITE(B) 		
	WRITE(B) 	
		READ(C)
		WRITE(C)

 

Question 4 (25 points):

Add lock and unlock statements for the following schedule to make it follow two  phase locking protocol? What will be a serial schedule based on two phase locking protocol?

Example lock and unlock statements can be Lock-S(A), Lock-X(A) and Unlock(A)
Two Phase Locking Q4 Table T1 	T2 	T3
READ(A) 		
WRITE(A) 	READ(B) 	
	WRITE(B) 	
	READ(C) 	
	WRITE(C) 	
READ(B) 		
WRITE(B) 		
		READ(C)
		WRITE(C)


![p](https://github.com/bell-kevin/cs6550assign10/blob/main/Screenshot%202026-03-29%20141937.png)
📌 Additional Instructions
Submission

Submit a single file answering all four questions called Assignment10.tex

Choose a submission type
Alternative formats


<p align="right"><a href="#readme-top">back to top</a></p>
