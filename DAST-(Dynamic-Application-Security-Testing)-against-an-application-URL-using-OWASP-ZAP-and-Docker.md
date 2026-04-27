## **Docker and OS (sub-system) installation in Windows OS:**
***

**NOTE:** All actions should be executed with "Administrator" privilege

1. Open the command prompt as administrator.

2. Execute "wsl.exe --install <Distro>". 
> For example, "wsl.exe --install ubuntu"

   If wsl --install fails,

   > Run these manually (Admin CMD):

>     dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
>     dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

>   Then:

>     wsl --set-default-version 2

>   Reboot → then install Ubuntu:

>     wsl --install -d Ubuntu

3. After installation, type "wsl.exe --list --verbose" to verify.
> Output should be: 

> C:\Windows\System32>wsl.exe --list --verbose
>    
>    NAME              STATE           VERSION
>    
>    Ubuntu            Running         2

4. Download and install Docker as an administrator on your local machine. 

5. Open "Docker Desktop"

6. After installation, type "wsl.exe --list --verbose" to verify.
> Output should be: 

> C:\> wsl.exe --list --verbose
>    
>    NAME              STATE           VERSION
>    
>    Ubuntu            Running         2
>   
>    docker-desktop    Running         2


## **OWASP ZAP docker pull and execution:**
***

1. Execute the command "docker pull ghcr.io/zaproxy/zaproxy:stable"

2. Run ZAP Baseline Scan (Quick – Read Only) - A baseline scan is passive – it spiders the site and runs passive checks without attacking.

c:\> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t <URL OF THE APPLICATION LIKE https://google.com/> -r baseline-report.html -J baseline-report.json -l WARN

What this does:

-t → Target URL;
-r → HTML report output;
-J → JSON report output;
-l WARN → Only log warnings and above

Reports will be saved to ./zap-reports/ on your local machine.

3. Run ZAP Full Scan (Active Attack Scan) - This actively attacks the application. Only run with permission.

C:\> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-full-scan.py -t <URL OF THE APPLICATION LIKE https://google.com/> -r full-scan-report.html -J full-scan-report.json -l WARN -m 10

Additional flags:

-m 10 → Spider for 10 minutes max;
-z "-config scanner.strength=HIGH" → (optional) Set scanner strength

4.  Run ZAP API Scan (If testing APIs) - If the app has an OpenAPI/Swagger spec.

c:\> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py -t <URL OF THE APPLICATION LIKE https://google.com/>/api/openapi.json -f openapi -r api-scan-report.html -J api-scan-report.json

5. Run ZAP with Authentication (If Login Required).

Create a zap-auth.yaml config file:

yaml format:

<img width="607" height="614" alt="image" src="https://github.com/user-attachments/assets/cbc320f6-b331-401d-870d-3a787666e741" />

Then run:

c:/> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap.sh -cmd -autorun /zap/wrk/zap-auth.yaml

6. View Your Reports - After the scan completes.

7. Understanding the Report.

The HTML report contains:

<img width="737" height="298" alt="image" src="https://github.com/user-attachments/assets/8a37617e-97d1-4148-a9a4-18507ed16cd2" />

8. Generate Additional Report Formats.

# Generate XML report

c:\> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-full-scan.py -t <URL OF THE APPLICATION LIKE https://google.com/> -x full-scan-report.xml -l WARN

# Generate Markdown report

c:\> docker run --rm -v <ABSOLUTE PATH LIKE C:\Users\<USER NAME>\zap-reports>:/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable zap-full-scan.py -t <URL OF THE APPLICATION LIKE https://google.com/> -x full-scan-report.md -l WARN

<img width="744" height="444" alt="image" src="https://github.com/user-attachments/assets/e1a35bf6-5848-4f54-9597-e965bd19e44a" />


