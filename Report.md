# LAB 4: ACTIVE ACTIVITY
## Web Application Vulnerability Assessment Using OWASP Juice Shop

---

## 1.0 Student Information

| Information | Details |
|---|---|
| Name | NURIN NAZIRAH BINTI MOHD NURHISYAM WAN |
| Class | L01-B04 |
| Lab | Lab 4 - Active Activity |
| Target | OWASP Juice Shop |

---

## 2.0 Introduction

This laboratory activity focuses on conducting an active vulnerability assessment against OWASP Juice Shop, an intentionally vulnerable web application developed for cybersecurity education and security testing.

The purpose of this assessment is to identify and analyze potential web application vulnerabilities through controlled security testing.

The assessment will be conducted within a local testing environment to ensure that all activities are performed safely and within the authorized scope.

### 2.1 Objectives

- To understand the process of active vulnerability assessment.
- To identify potential vulnerabilities in a web application.
- To perform controlled security testing using appropriate tools.
- To collect evidence and analyze the identified vulnerabilities.
- To document findings, limitations, and security recommendations.

---

## 3.0 Target Setup (Victim)

### 3.1 Target Application

The selected target for this laboratory activity is OWASP Juice Shop.

OWASP Juice Shop is an intentionally vulnerable web application designed to provide a practical environment for learning web application security.

**Target Information:**

| Information | Details |
|---|---|
| Application | OWASP Juice Shop |
| Application Type | Web Application |
| Environment | Localhost |
| Target URL | http://localhost:3000 |
| Hosting Method | Local Installation (GitHub Repository + Node.js) |
| Operating System | Windows |
| Database | SQLite |

### 3.2 Target Installation and Configuration

OWASP Juice Shop was selected as the vulnerable target application for this laboratory activity.

The application source code was obtained from the official OWASP Juice Shop GitHub repository using Git.

The following command was used to download the repository:

```bash
git clone https://github.com/juice-shop/juice-shop.git --depth 1
```

After downloading the repository, the project directory was accessed using:

```bash
cd juice-shop
```

The required project dependencies were then installed using:

```bash
npm install
```

**Evidence:**

### 3.2.1 Dependency Installation

The required dependencies for OWASP Juice Shop were installed using Node Package Manager (npm).

The installation process involved downloading the required packages, installing frontend dependencies, and generating the frontend production build.

<img width="1106" height="566" alt="img 1" src="https://github.com/user-attachments/assets/3bfb169e-9d9b-4f92-a49a-000a6908f2ef" />

**Figure 1: Initial Dependency Installation**

<img width="1134" height="540" alt="img 2" src="https://github.com/user-attachments/assets/ad4f9c1e-82c6-408e-8b4e-3a92e4b1719f" />

**Figure 2: Frontend Dependencies Installation**

<img width="1522" height="675" alt="img 3" src="https://github.com/user-attachments/assets/53897b66-7243-4d69-a356-fdbabf9fbbac" />

**Figure 3: Frontend Production Build Completion**

### 3.3 Target Setup and Execution

OWASP Juice Shop was successfully configured and executed as the vulnerable target application.

The application was launched using:

```bash
npm start
```

The server successfully started listening on port 3000.

<img width="757" height="736" alt="img 4" src="https://github.com/user-attachments/assets/f85e1c2a-c9b4-416e-92f5-399918d1c535" />

**Figure 4: Successful OWASP Juice Shop Server Execution**

The application was accessed through Microsoft Edge using the local URL http://localhost:3000.

<img width="1516" height="726" alt="img 5" src="https://github.com/user-attachments/assets/dbd8d479-80af-4621-88a8-1e3cb807282d" />

**Figure 5: OWASP Juice Shop Homepage**

---

### 4.0 Own Hosts (Attacker)

Kali Linux was selected as the attacker machine for conducting security testing against the OWASP Juice Shop target application.

The Kali Linux environment was accessed through a virtual machine.

The following commands were used to identify the attacker's system information:

```bash
hostname
uname -a
ip addr
```

**Attacker Machine Information:**

| Information | Details |
|---|---|
| Machine | Kali Linux |
| Hostname | kali |
| Operating System | Kali Linux |
| Kernel Version | 6.12.38+kali-amd64 |
| Architecture | x86_64 |
| Network Interface | eth0 |
| IP Address | 192.168.56.104 |

<img width="644" height="472" alt="img 6" src="https://github.com/user-attachments/assets/3a7a502c-e9bf-4d78-bc9f-65031cdb07df" />

**Figure 6: Kali Linux Attacker Machine Information**

---

## 5.0 Methodology and Tools

### 5.1 Testing Methodology

The vulnerability assessment will be conducted using a systematic approach to identify potential security weaknesses in the OWASP Juice Shop application.

The following methodology will be followed:

1. Prepare and verify the target environment.
2. Identify the attacker and target machine network configurations.
3. Perform host discovery to verify network connectivity.
4. Conduct port scanning and service identification.
5. Perform web application security testing.
6. Analyze the collected results and identify potential vulnerabilities.
7. Document the findings, evidence, impacts, and recommendations.

### 5.2 Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Edge | Access the OWASP Juice Shop application |
| Git | Download the OWASP Juice Shop repository |
| Node.js and npm | Install dependencies and run the target application |
| Kali Linux | Perform security testing as the attacker machine |
| cURL | Verify HTTP connectivity and inspect server responses |
| Nmap | Perform host discovery and port scanning |

### 5.3 Network Configuration Verification

The network configuration of the Kali Linux attacker machine was verified using the `ip route` command.

The command was used to identify the configured network range, network interface, and source IP address.

The results confirmed that Kali Linux was connected to the `192.168.56.0/24` network through the `eth0` interface.

<img width="520" height="54" alt="img 7" src="https://github.com/user-attachments/assets/86b0aeee-65c5-4344-8e28-6dad7d129b69" />

**Figure 7: Kali Linux Network Route Configuration**

### 5.4 Network Discovery

Network discovery was performed using Nmap to identify active devices within the Host-Only network.

The following command was executed in Kali Linux:

```bash
nmap -sn 192.168.56.0/24
```
<img width="581" height="172" alt="img 8" src="https://github.com/user-attachments/assets/80ca792d-9e57-4dcc-b51f-eef2c10a7474" />

**Figure 8: Nmap Network Discovery Results**

### 5.5 Port and Service Detection

Port and service detection was performed using Nmap to identify the services running on the target machine.

The following command was executed in Kali Linux:

```bash
nmap -sV -p 3000 192.168.56.1
```

The scan identified port 3000/tcp as open on the target machine.

The service returned HTTP response data associated with the OWASP Juice Shop web application.

<img width="620" height="577" alt="img 9" src="https://github.com/user-attachments/assets/5cd46be3-69ec-48bc-8f2a-d8a037e026b0" />

**Figure 9: Nmap Port and Service Detection Results**

### 5.6 HTTP Service Verification Using cURL

The HTTP service was verified using the cURL command from the Kali Linux attacker machine.

The following command was executed:

```bash
curl -I http://192.168.56.1:3000
```

The command sends an HTTP HEAD request to the OWASP Juice Shop application to retrieve its response headers.

The application returned an `HTTP/1.1 200 OK` status code, indicating that the HTTP service was accessible and responding successfully from the Kali Linux machine.

<img width="344" height="238" alt="img 10" src="https://github.com/user-attachments/assets/47ac3a4c-6925-4b0d-a52e-cf926854d1eb" />

**Figure 10: HTTP Service Verification Using cURL**

### 5.7 HTTP Method Enumeration Using Nmap

Nmap was used to examine the HTTP methods advertised by the OWASP Juice Shop web application running on port 3000.

The following command was executed:

```bash
nmap -sV -p 3000 --script http-methods 192.168.56.1
```

The scan retrieved the HTTP response headers and identified the following methods in the `Access-Control-Allow-Methods` header: GET, HEAD, PUT, PATCH, POST and DELETE.

These results provide information about the HTTP methods advertised by the application. Further assessment would be required to determine whether each method is actually permitted and how it is handled by the application.

<img width="742" height="607" alt="img 11" src="https://github.com/user-attachments/assets/a9f031f0-2f1e-4560-a7a4-55d5c42c033e" />

**Figure 11: HTTP Method Enumeration Results Using Nmap (Part 1)**

<img width="742" height="469" alt="img 12" src="https://github.com/user-attachments/assets/59481a54-5deb-414e-afc6-0da045833d13" />

**Figure 12: HTTP Method Enumeration Results Using Nmap (Part 2)**

---

## 6.0 Findings and Evidence

### 6.1 Finding 1 – Exposed HTTP Service on Port 3000

**Finding:** The OWASP Juice Shop application was found running on TCP port 3000 of the Windows host.

**Evidence:**

The Nmap service scan confirmed that port 3000 was open on the Windows host.

<img width="620" height="577" alt="img 9" src="https://github.com/user-attachments/assets/86bb6ac1-7120-4a15-ab68-3ad4b31744c1" />

**Figure 9: Nmap Port and Service Detection Results**

The HTTP connectivity test using cURL returned an `HTTP/1.1 200 OK` response, confirming that the application was accessible from the Kali Linux attacker machine.

<img width="344" height="238" alt="img 10" src="https://github.com/user-attachments/assets/210efe3f-acd7-4cf7-9e86-775eff1c0cd8" />

**Figure 10: HTTP Service Verification Using cURL**

**Analysis:**

The application was reachable through the host-only network. Although the open port is expected for the running Juice Shop application, exposing a web service creates an entry point that should be appropriately protected and monitored.

---

### 6.2 Finding 2 – HTTP Methods Advertised by the Application

**Finding:** The OWASP Juice Shop application advertised several HTTP methods in its HTTP response headers.

**Evidence:**

The Nmap HTTP method enumeration identified the following methods in the `Access-Control-Allow-Methods` header: GET, HEAD, PUT, PATCH, POST and DELETE.

<img width="742" height="607" alt="img 11" src="https://github.com/user-attachments/assets/a9f031f0-2f1e-4560-a7a4-55d5c42c033e" />

**Figure 11: HTTP Method Enumeration Results Using Nmap (Part 1)**

The scan also retrieved additional HTTP response information and application details from the target.

<img width="742" height="469" alt="img 12" src="https://github.com/user-attachments/assets/4626fe10-0d4c-458e-afe2-5c8f48fb92c7" />

**Figure 12: HTTP Method Enumeration Results Using Nmap (Part 2)**

**Analysis:**

The presence of methods such as PUT, PATCH and DELETE indicates that these methods are advertised by the application's response headers. However, this does not confirm that the application actually permits these operations or that a vulnerability exists.

---

## 7.0 Limitations

The vulnerability assessment was conducted within a controlled virtual environment using Kali Linux as the attacker machine and OWASP Juice Shop running on the Windows host.

Several limitations were identified during the assessment:

1. **Limited Testing Environment:** The assessment was performed using a host-only network in VirtualBox. Therefore, the results represent communication within the isolated virtual environment.

2. **Limited Port Assessment:** The Nmap service detection focused on port 3000, where the OWASP Juice Shop application was running. Other ports and services were not included in this specific assessment.

3. **Limited HTTP Method Testing:** The HTTP method enumeration identified methods advertised in the application's response headers. However, further testing was not performed to verify whether every advertised method could successfully execute its intended operation.

4. **Limited Vulnerability Testing:** The assessment focused on network discovery, port and service detection, HTTP connectivity verification and HTTP method enumeration. It did not cover every possible web application vulnerability.

5. **Time Constraints:** The assessment was conducted within the available laboratory time, which limited the scope and depth of testing.

---

## 8.0 Interpretation and Analysis

The vulnerability assessment provided an overview of the network accessibility and HTTP configuration of the OWASP Juice Shop application.

Based on the assessment results, several observations were identified:

1. **Network Accessibility:** The Nmap network discovery scan successfully identified active hosts within the `192.168.56.0/24` network. This confirmed that the Kali Linux attacker machine and Windows host were connected through the host-only network.

2. **Open Port Identification:** The Nmap service scan identified TCP port 3000 as open on the Windows host. This indicated that the OWASP Juice Shop application was accessible through the network.

3. **HTTP Service Availability:** The cURL verification returned an `HTTP/1.1 200 OK` response. This confirmed successful HTTP communication between Kali Linux and the target application.

4. **HTTP Method Enumeration:** The Nmap HTTP method enumeration identified GET, HEAD, PUT, PATCH, POST and DELETE in the `Access-Control-Allow-Methods` response header. These methods provide information about the HTTP methods advertised by the application but do not independently confirm security vulnerabilities.

Overall, the assessment demonstrated how network discovery, port scanning, HTTP verification and HTTP method enumeration can be used to gather information about a web application.

The results also highlight the importance of reviewing network exposure and HTTP configuration as part of a web application security assessment. However, additional testing would be necessary to determine whether any exploitable vulnerabilities are present.

---

## 9.0 Conclusion

In conclusion, this laboratory activity provided practical experience in conducting a web application security assessment using OWASP Juice Shop as the target application.

The assessment was performed using Kali Linux as the attacker machine and a Windows host running OWASP Juice Shop. Several reconnaissance techniques were successfully carried out, including network discovery, port and service detection, HTTP service verification using cURL and HTTP method enumeration using Nmap.

The findings confirmed that the OWASP Juice Shop application was accessible through TCP port 3000 and that its HTTP response headers advertised several HTTP methods, including GET, HEAD, PUT, PATCH, POST and DELETE.

This laboratory activity improved my understanding of how reconnaissance tools can be used to identify network hosts, discover open ports and gather information about web application services. It also highlighted the importance of reviewing network exposure and HTTP configurations to maintain application security.

Overall, the activity provided valuable hands-on experience with basic web application security assessment techniques and demonstrated the importance of performing security testing in a controlled and authorized environment.

