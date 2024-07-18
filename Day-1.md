## Wireshark
Open the Wireshark using Terminal or Application:
![348770286-aa21702f-68de-48cb-a942-6f9d9b417ae5](https://github.com/user-attachments/assets/99b26d71-effe-41e0-acc3-9d89d676c03f)

For GUI version please follow the steps:

Open Application from the left top corner

Pentesting > Sniffing & Spoofing > Wireshark.

Open the vulnerable website for example : testfire.net

Now start capture the packets using wireshark by clicking on the interface:

348770286-aa21702f-68de-48cb-a942-6f9d9b417ae5

![wireshack2](https://github.com/user-attachments/assets/9b23e393-7f64-4d11-bae8-4c3838e3fdb1)


Now enter the id and password in the login page:

![348770286-aa21702f-68de-48cb-a942-6f9d9b417ae5](https://github.com/user-attachments/assets/945f34c4-db82-42bd-9b30-f06b17db088e)

![wireshack1](https://github.com/user-attachments/assets/4c55fae9-6e94-4769-9487-1be7fabfc7fc)

After entering the password and look at the captured packets by wireshark:
    Now enter the code on the search bar to get the "POST" packets

        http.request.method=="POST"
![WIRESHACK3](https://github.com/user-attachments/assets/06035809-6dcc-48bf-a0ed-38b44dec86a9)

Look at the http protocol line and select it:
    By the right bottom corner we might see a big box with many details in it
    Scroll down and get the uid & passwd names.

![WIRESHACK4](https://github.com/user-attachments/assets/050de863-0d2a-4722-807d-471921ea39d3)

that all we learned today!