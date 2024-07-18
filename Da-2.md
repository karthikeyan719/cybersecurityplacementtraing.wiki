## BURPSUITE
how i perform a burp suite:- 

step 1 - open the terminal and enter the root user by use follow code (sudo su)

step 2 - now to use burp suite application enter follow code in the terminal (burp suite) 
![1](https://github.com/user-attachments/assets/1c771afe-d71f-432e-ba74-9b345ef4c31c)

step 3 - open a webpage with login dashboard(webpage used is altoro mutual) to act like a victim and enter a random UID and password. now press login button 
![4](https://github.com/user-attachments/assets/daa2709e-c64f-4d23-a5db-e897a5d7445f)

step 4 - now we will be change some network settings ,so enter browser settings , open network settings and change to manual proxy. 
![2](https://github.com/user-attachments/assets/7dfca30d-ac70-4746-8ecb-576cbb5772d6)

step 5 - we will enter our IP address and port manually, now click OK button 
![3](https://github.com/user-attachments/assets/b4b06fcf-a3d3-4eac-98f5-437578e20d25)

step 6 - by starting the scanning face of webpage we will be able to UID and password. now by forward load request we insert payload 
![5](https://github.com/user-attachments/assets/94c67d19-41de-4051-8e43-10fd72c7ffba)


step 7 - to insert payload ,we have to send a request to intruder by clicking 3 line drop menu by clicking "send to intruder" button
![7](https://github.com/user-attachments/assets/092b3493-4bac-40c7-a4a6-b0a08421c887)

step 8 - to attach payload we have to download a payload (xss payload from https://github.com/payloadbox/xss-payload-list.git)

step 9 - after the complete the download of payload , in burpsuite application move to intruder tab ,load the payload with menu given 
![8](https://github.com/user-attachments/assets/b3c324ff-041f-4120-b889-247879139154)

step 10 - click on the start attack button in right top conner. 
![9](https://github.com/user-attachments/assets/d1045d69-bbd6-4870-b6ec-7f7d9ac9877b)


the injection of payload will start that all we learned today!