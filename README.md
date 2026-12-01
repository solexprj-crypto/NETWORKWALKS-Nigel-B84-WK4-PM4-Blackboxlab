# NETWORKWALKS-Nigel-B84-WK4-PM4-Blackboxlab
Penetesting hospital web application 
*GitHub post / README*

Use this as your repo README:

> # Black Box Web Assessment - Lab

> *Scope:* Black box assessment with no credentials provided.

> *Tools:* Nmap, Nikto, browser enumeration

> *Findings:*
> 1. Open directory listing exposed portal structure, including `portal.php`, `login.php`, `download.php`, and a `reports/` directory
> 2. `/reports/` returned 403 - restricted area correctly protected
> 3. Lab results page required authentication

> *Impact:* An unauthenticated visitor could enumerate portal file names and structure from the open listing.

> *Remediation:* Disable directory listing, remove sensitive files from web-accessible folders, enforce authentication on all report endpoints.<img width="1366" height="768" alt="29395" src="https://github.com/user-attachments/assets/4ea6ea73-3fdb-470e-a36d-bd59026b5e60" />
<img width="1366" height="768" alt="29396" src="https://github.com/user-attachments/assets/5ea66284-91cf-4170-b3de-ac8db0d23c18" />
<img width="1366" height="768" alt="29399" src="https://github.com/user-attachments/assets/80ba87f4-abbc-43dd-805d-f738383a2e22" />
<img width="1366" height="768" alt="29403" src="https://github.com/user-attachments/assets/5c4a8f99-6e43-45d7-b92a-251669204599" />
<img width="886" height="290" alt="29406" src="https://github.com/user-attachments/assets/269a4f8a-322d-4255-bd34-c67f61b31b0b" />
<img width="655" height="394" alt="29409" src="https://github.com/user-attachments/assets/d1f37e0b-7563-4a14-9694-9f54b6d17ad1" />
<img width="1351" height="167" alt="29408" src="https://github.com/user-attachments/assets/718122c2-9461-42ce-8e88-89ad7196cc68" />
