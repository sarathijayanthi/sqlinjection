# sqlinjection
Exploiting SQL Injection vulnerability

# AIM:
To exploit SQL Injection vulnerability using Multidae web application in Metasploitable2

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode


### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

## EXECUTION STEPS AND ITS OUTPUT:

SQL Injection is a sort of infusion assault that makes it conceivable to execute malicious SQL statements. These statements control a database server behind a web application. Assailants can utilize SQL Injection vulnerabilities to sidestep application safety efforts. They can circumvent authentication and authorization of a page or web application and recover the content of the whole SQL database. 
Identify IP address using ifconfig in Metasploitable2
## OUTPUT
<img width="897" height="487" alt="image" src="https://github.com/user-attachments/assets/e7560c0c-ef96-407e-8345-445f608c344c" />

Use the above ip address to access the apache webserver of Metasploitable2 from kali/parrot linux. In Kali Linux use the ip address in a web browser.
##  OUTPUT
<img width="1042" height="906" alt="image" src="https://github.com/user-attachments/assets/2699cfaf-caae-4859-bda3-2894527fbe33" />


Select Multidae from the menu listed as shown above. The page is displayed as below:
##  OUTPUT

<img width="1047" height="906" alt="image" src="https://github.com/user-attachments/assets/3e594c62-52f0-4dab-8b04-86597f24dcaf" />


Click on the menu Login/Register and register for an account

##  OUTPUT

<img width="1036" height="902" alt="image" src="https://github.com/user-attachments/assets/916df7d4-38d8-4161-8e0d-753a79c3e8ce" />


Click on “Create Account” to display the following page:
##  OUTPUT
<img width="1032" height="508" alt="image" src="https://github.com/user-attachments/assets/f537cd1d-90fe-43d2-969f-63b40833bfc2" />


The login structure we will use in our examples is straightforward. It contains two input fields (username and password), which are both vulnerable. The back-end content creates a query to approve the username and secret key given by the client. Here is an outline of the page rationale:


($query = “SELECT * FROM users WHERE username=’$_POST[username]’ AND password=’$_POST[password]’“;).
 For the username put “ganesh” or “anything” and for the password put (anything’ or ‘1’=’1) or (admin’ or ‘1’=’1) then try to log in, and you’ll be presented with an admin login page.
##  Bypassing login field
The username field is vulnerable. Put (blaise’ #) or (blaise’--) in the username field and hit “Enter” to log in. We use “#” or “--” to comment everything in the query sentence that comes after the username filed telling the database to disregard the password field: (SELECT * FROM users WHERE username=’admin’ # AND password=’ ‘). By using line commenting, the aggressor eliminates a part of the login condition and gains access. This technique will make the “WHERE” clause true only for one user; in this case, it is “blaise.” Now after logging out you will see the login page. In the login page give blaise’ # . You can see the page now enters into the administrator page as before when giving the password.

Click the login button and you will see it enter into the administrator page



##  OUTPUT

<img width="1021" height="505" alt="image" src="https://github.com/user-attachments/assets/fd6cd4e7-9cf4-4c85-956e-ab0809bec9fe" />



## Union-based SQL injection

UNION-based SQL injection assaults enable the analyzer to extract data from the database effectively. Since the “UNION” operator must be utilized if the two inquiries have precisely the same structure, the attacker must craft a “SELECT” statement like the first inquiry. 
we will be using the “User Info” page from Mutillidae to perform a Union-Based SQL injection attack. Go to “OWASP Top 10/A1 — Injection/SQLi — Extract-Data/User Info” 

After logging out, Now choose the menu as shown below:
##  OUTPUT
<img width="1035" height="823" alt="image" src="https://github.com/user-attachments/assets/5944d2d6-3ef5-4c6d-83d0-f55a0ae7cc06" />
<img width="1060" height="540" alt="image" src="https://github.com/user-attachments/assets/112123ba-732f-4265-9c7b-a9a172386af6" />

<img width="1015" height="612" alt="image" src="https://github.com/user-attachments/assets/dc718b24-9e71-46b1-8817-bf093a22e444" />


From this point, all our attack vectors will be performed in the URL section of the page using the Union-Based technique.There are two different ways to discover how many columns are selected by the original query. The first is to infuse an “ORDER BY” statement indicating a column number. Given the column number specified is higher than the number of columns in the “SELECT” statement, an error will be returned.
##  OUTPUT
<img width="1038" height="167" alt="image" src="https://github.com/user-attachments/assets/726ef016-3ccc-46ce-a533-e1cdb1773508" />



Since we do not know the number of columns, we start at 1. To find the exact amount of columns, the number is incremented until an error related to the “ORDER BY” clause is returned. In this example, we incremented it to 6 and received an error message, so it means that the number of columns is lower than 6.

The browser url of this info page need to be modified with the url as below:
##  OUTPUT

<img width="867" height="337" alt="image" src="https://github.com/user-attachments/assets/35d6d776-c073-471b-810d-635328ef7e7a" />



After adding the order by 6 into the existing url , the following error statement will be obtained:
##  OUTPUT

<img width="921" height="355" alt="image" src="https://github.com/user-attachments/assets/fab694b5-8ec8-49ef-b06f-4be0e43aaf74" />



When we ordered by 5, it worked and displayed some information. It means there are five columns that we can work with. Following screenshot shows that the url modified to have statement added with ordered by 5 replacing 6.
## OUTPUT

<img width="897" height="302" alt="image" src="https://github.com/user-attachments/assets/ef8b15ea-61db-4f31-aa47-1e63890a2f9c" />



 As it is having 5 columns the query worked fine and it provides the correct result
##  OUTPUT
<img width="952" height="625" alt="image" src="https://github.com/user-attachments/assets/ac41fa9a-1d2a-4497-8cff-38433081e848" />




Instead of using the "order by" option, let’s use the "union select" option and provide all five columns. Ex: (union select 1,2,3,4,5).
##  OUTPUT

<img width="992" height="343" alt="image" src="https://github.com/user-attachments/assets/f542ee9d-b497-4e64-ba58-ee817250e850" />


As given in the screenshot below columns 2,3,4 are usable in which we can substitute any sql commands to extract necessary information.
##  OUTPUT


<img width="1011" height="605" alt="image" src="https://github.com/user-attachments/assets/f28f15c9-f353-4d53-91f0-00e974fdf7d6" />




Now we will substitute some few commands like database(), user(), version() to obtain the information regarding the database name, username and version of the database.
##  OUTPUT
<img width="946" height="345" alt="image" src="https://github.com/user-attachments/assets/37268b3c-0e07-4920-8424-18aa37e0bc43" />



The url when executed, we obtain the necessary information about the database name owasp10, username as root@localhost and version as 5.0.51a-3ubuntu5.
In MySQL, the table “information_schema.tables” contains all the metadata identified with table items. Below is listed the most useful information on this table.

Replace the query in the url with the following one:
union select 1,table_name,null,null,5 from information_schema.tables where table_schema = ‘owasp10’
##  OUTPUT

<img width="1005" height="315" alt="image" src="https://github.com/user-attachments/assets/20e88e7b-3858-49e3-a00a-4cac02be7c70" />
<img width="1082" height="665" alt="image" src="https://github.com/user-attachments/assets/c7252398-045b-4554-adc6-a3858b4b4bfb" />



The url once executed will  retrieve table names from the “owasp 10” database.
## Extracting sensitive data such as passwords 

When the attacker knows table names, he needs to discover what the column names are to extract data.

In MySQL, the table “information_schema.columns” gives data about columns in tables. One of the most useful columns to extract is called “column_name.”

Ex: (union select 1,colunm_name,null,null,5 from information_schema.columns where table_name = ‘accounts’).

Here we are trying to extract column names from the “accounts” table.
##  OUTPUT



<img width="1070" height="681" alt="image" src="https://github.com/user-attachments/assets/0bcae867-f196-473f-b9f7-a3facff3aa04" />



Once we discovered all available column names, we can extract information from them by just adding those column names in our query sentence.

Ex: (union select 1,username,password,is_admin,5 from accounts).
##  OUTPUT
<img width="1082" height="527" alt="image" src="https://github.com/user-attachments/assets/574b1bd3-88eb-4a1e-b067-d589a1c49b10" />



## Reading and writing files on the web-server
We can use the “LOAD_FILE()” operator to peruse the contents of any file contained within the web-server. We will typically check for the “/etc/password” file to see if we get lucky and scoop usernames and passwords to possible use in brute force attacks later.

Ex: (union select null,load_file(‘/etc/passwd’),null,null,null).


##  OUTPUT

<img width="1052" height="712" alt="image" src="https://github.com/user-attachments/assets/30703d1b-23e0-473a-8d8d-9c2c440e980f" />

## RESULT:
The SQL Injection vulnerability is successfully exploited using the Multidae web application in Metasploitable2.
