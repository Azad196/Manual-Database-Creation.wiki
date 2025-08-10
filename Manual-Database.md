# Lets assume, we do not have spfile and pfile provided.

# In that case, we will use available init.ora file from $ORACLE_HOME/dbs location.

## Step 1: In the terminal, first move to dbs location.
<img width="760" height="57" alt="image" src="https://github.com/user-attachments/assets/8f5fc9d5-d340-4769-8a6f-353240594725" />

## Step 2: There you will find init.ora file.
<img width="747" height="221" alt="image" src="https://github.com/user-attachments/assets/17b8c72b-d8a0-498c-af43-459231236b3b" />

## Step 3: Now, we need to copy all the required details from init.ora file.
<img width="843" height="402" alt="image" src="https://github.com/user-attachments/assets/28ce1b72-2ed3-429d-9219-4c3ad4c63ec6" />

## Step 4: After that we create new file on same dbs location, considering database name as 'orcl'. The file name should be "initorcl.ora".
##         And then we need to open that file in Vi Editor.
<img width="452" height="22" alt="image" src="https://github.com/user-attachments/assets/954c0b9c-8fdc-4377-a7fd-8e05bd417882" />

## Step 5: Once the file opened in Vi Editor, we can now edit the details with some changes regarding the orcl database.
##         After changes, we will then save that file.
<img width="1271" height="830" alt="image" src="https://github.com/user-attachments/assets/2eadab38-20aa-445f-92b1-a81c7ab145aa" />

## Step 6: We can now verify the changes, by using "cat initorcl.ora" command.
<img width="1281" height="386" alt="image" src="https://github.com/user-attachments/assets/a844a12c-0788-4fd7-b3bc-6de31e6bc1ac" />

## Step 7: Now, we need to create directories of adump and control files.
<img width="1117" height="65" alt="image" src="https://github.com/user-attachments/assets/8874de1b-d1c0-4cfd-a850-f6062b646d82" />

## Step 8: Now, we need to create password file.
##         To create password file,
<img width="442" height="25" alt="image" src="https://github.com/user-attachments/assets/c87c6686-cad4-4c86-a2ba-f9e628afe22e" />

## After this, we need to Edit this by adding orcl
<img width="522" height="52" alt="image" src="https://github.com/user-attachments/assets/2c02508f-ffca-44a6-9f26-d88076afb5a9" />

## Now, we need to set environment, with sid "orcl"
<img width="526" height="67" alt="image" src="https://github.com/user-attachments/assets/f91a27b8-0522-487d-8d56-a023cba49a13" />

## After setting the environment, we need to be in "dbs" location to create password file
## Set Password : "Sha#1234"
<img width="522" height="101" alt="image" src="https://github.com/user-attachments/assets/bd04d44d-82b1-4fbc-8f6c-71419839bfca" />

## To verify, if the password file created
<img width="733" height="241" alt="image" src="https://github.com/user-attachments/assets/03436f40-3835-436a-83f6-8796d9220200" />

## Step 9: As we have already set the environment with sid "orcl"
##         Now, we can get connected to our Instance.
<img width="772" height="270" alt="image" src="https://github.com/user-attachments/assets/7279615c-bc45-4771-b673-59b1fe132169" />

## Step 10: As we have pfile, so we can maximum start with "nomount".
## Instance Started
<img width="500" height="207" alt="image" src="https://github.com/user-attachments/assets/f1a12289-a1b3-4cde-b5bb-f273d509cbdd" />

## Step 11: Now, we need to create our Database.
##          For that, we need to run a script. 
##          Create a new script file as "createdborcl.sql"
<img width="483" height="31" alt="image" src="https://github.com/user-attachments/assets/0575df5a-bd16-457e-a3c2-1c41e48e89c3" />

## The script would be 
<img width="1341" height="572" alt="image" src="https://github.com/user-attachments/assets/4b69a5a1-3182-4a0a-82cd-e392828f279a" />

## After this, we need to run this from SQL, to create our database.
<img width="737" height="106" alt="image" src="https://github.com/user-attachments/assets/affbfc11-2147-48c0-92e9-71c31bc2c7e7" />

## Step 12: Now, we need to run few more scripts to build data dictionary views.
## 1. <img width="368" height="50" alt="image" src="https://github.com/user-attachments/assets/46c4b090-599a-4af7-8a02-cda0ebdbbdb0" />

## 2. <img width="357" height="30" alt="image" src="https://github.com/user-attachments/assets/42d416df-e659-4611-8106-6756d8ced325" />

## 3. <img width="347" height="32" alt="image" src="https://github.com/user-attachments/assets/f308fb6f-13fe-4353-a671-efe55974d71a" />

## Now, at last running optional script, for that we must be in SYSTEM user.
<img width="302" height="73" alt="image" src="https://github.com/user-attachments/assets/33d9c35a-4b18-4133-94a1-0c7247cb83f7" />

## 4. <img width="362" height="30" alt="image" src="https://github.com/user-attachments/assets/871daa47-4760-4fe2-98b7-b84843c708d5" />



