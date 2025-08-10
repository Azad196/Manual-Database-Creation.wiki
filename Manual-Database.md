Lets assume, we do not have spfile and pfile provided.

In that case, we will use available init.ora file from $ORACLE_HOME/dbs location.

Step 1: In the terminal, first move to dbs location.
<img width="760" height="57" alt="image" src="https://github.com/user-attachments/assets/8f5fc9d5-d340-4769-8a6f-353240594725" />

Step 2: There you will find init.ora file.
<img width="747" height="221" alt="image" src="https://github.com/user-attachments/assets/17b8c72b-d8a0-498c-af43-459231236b3b" />

Step 3: Now, we need to copy all the required details from init.ora file.
<img width="843" height="402" alt="image" src="https://github.com/user-attachments/assets/28ce1b72-2ed3-429d-9219-4c3ad4c63ec6" />

Step 4: After that we create new file on same dbs location, considering database name as 'orcl'. The file name should be "initorcl.ora".
        And then we need to open that file in Vi Editor.
<img width="452" height="22" alt="image" src="https://github.com/user-attachments/assets/954c0b9c-8fdc-4377-a7fd-8e05bd417882" />

Step 5: Once the file opened in Vi Editor, we can now edit the details with some changes regarding the orcl database.
        After changes, we will then save that file.
<img width="1273" height="840" alt="image" src="https://github.com/user-attachments/assets/5469af1a-4072-47a3-92b3-74463cc7a7a9" />

Step 6: We can now verify the changes, by using "cat initorcl.ora" command.
<img width="1278" height="387" alt="image" src="https://github.com/user-attachments/assets/a5915bc4-e49e-4ebb-9bdf-c47fe54596b5" />

Step 7: Now, we need to create directories of adump and control files.
<img width="1117" height="65" alt="image" src="https://github.com/user-attachments/assets/8874de1b-d1c0-4cfd-a850-f6062b646d82" />

Step 8: Now, we need to create password file.
        To create password file,
<img width="442" height="25" alt="image" src="https://github.com/user-attachments/assets/c87c6686-cad4-4c86-a2ba-f9e628afe22e" />

After this, we need to Edit this by adding orcl
<img width="522" height="52" alt="image" src="https://github.com/user-attachments/assets/2c02508f-ffca-44a6-9f26-d88076afb5a9" />

Now, we need to set environment, with sid "orcl"
<img width="526" height="67" alt="image" src="https://github.com/user-attachments/assets/f91a27b8-0522-487d-8d56-a023cba49a13" />

After setting the environment, we need to be in "dbs" location to create password file
Set Password : Sha$1234
<img width="522" height="101" alt="image" src="https://github.com/user-attachments/assets/bd04d44d-82b1-4fbc-8f6c-71419839bfca" />

To verify, if the password file created
<img width="733" height="241" alt="image" src="https://github.com/user-attachments/assets/03436f40-3835-436a-83f6-8796d9220200" />

Step 9: As we have already set the environment with sid "orcl"
        Now, we can get connected to our Instance.
<img width="772" height="270" alt="image" src="https://github.com/user-attachments/assets/7279615c-bc45-4771-b673-59b1fe132169" />

Step 10: As we have pfile, so we can maximum start with "nomount"

