# Thomsen Tech Journal

# Table of Contents

1. [Stated Goal of the Assignment](#stated-goal-of-the-assignment)
2. [Steps from the Process](#steps-from-the-process)
3. [Additional Notes](#additional-notes)
4. [Troubles Encountered](#troubles-encountered)
5. [Further Questions](#further-questions)

## Stated Goal of the Assignment

Download Bert.exe and Bert.dll to your home lab system.
Determine the tcp port that Bert is listening on
Fuzz the Bert Service
Develop a Bert Remote Buffer Overflow Exploit

## Steps from the Process
**Document any notes that were taken while working on the assignment.**

1) Open bert in Immunity Debugger

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/53cec797-63e0-447f-ba6f-2df9a702a218)

2) Find the port bert.exe is running on

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/1365bacc-b29e-42a9-a576-fc8a6868224c)

3) Access the Bert Server using the `nc -nv [WindowsIP] 8777`

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/7d51ed9f-df18-4801-a760-923eed634472)

4) Create a fuzzer file to be used against bert

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/c8219e4c-b1ff-4983-8bf8-b713d76f16b1)

5) Run the fuzzer file to see the total number of bytes to be used to make a pattern for the next step 

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/66a8943d-0981-4978-a746-44316612b044)

6) Run the `msf-pattern_create -l 5900` to generate the pattern and create a new fuzzer file. Restart Bert then run the command. 

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/c0acd209-0789-40b7-ba31-77bb610e1ccd)

7) Grab the new EIP that is created after executing FUZZA2.py

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/7948a949-fc29-4701-98a5-a60d59b4e676)

8) Run a new command `msf-pattern_offset -l 5900 -q [EIP]`

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/3ecdc17e-ccba-4ea6-8469-1fb629857242)

9) Run the mona command `!mona config -set workingfolder C:\logs\%p`

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/fa9b201e-9d8f-4ba6-86a5-c5217f4c893f)

10) Run the mona command `!mona find -s "\xff\xe4" -m bertdll.dll` and grab the first output

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/de311379-0201-4d3d-8970-2eb41389b275)

11) Run the msfvenom command to create buffer code to be used in a buffer overflow

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/a8d7203c-7f54-4ffc-821b-1c1578648467)

12) Run fuzzer 3 against bert with the new buf

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/d4565817-2b33-4f37-bd6e-2cf69bfe8203)

13) Run the fuzzer against bert and utilize the reverse shell into the system (Had to have [Micah K.](https://github.com/MicahKezar) run the code as my environment was borked. 

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/f245bd32-04b5-497b-9b70-223ff2c4ff04)

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/7e46c2a4-b523-408d-be27-831eb84ab685)

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/63b1a83a-0f8e-42e9-95a5-1dce7aa7ef16)

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/89aca6c2-8808-41c8-bd57-3b0f4dcbdc4b)


## Additional Notes
**Include any additional notes or observations made while working on the assignment.**

Fuzzer files found [HERE]()

## Troubles Encountered
**List out any issues that were encountered while working on the assignment. **

I was able to see that a connection was created, however I am unable to access it via listening port for some reason. The server just closed immediately after connection.

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/83ab5d18-1a7f-4ad5-a5cb-a03e25e49c9e)

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/6b7e7aba-e820-4760-8222-71c009191e51)



## Further Questions
**List out any questions that arose while working on the assignment.**

