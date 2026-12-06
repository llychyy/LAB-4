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

**Figure 1: Initial Dependency Installation**

![Figure 1](img%201.png)

**Figure 2: Frontend Dependencies Installation**

![Figure 2](img%202.png)

**Figure 3: Frontend Production Build Completion**

![Figure 3](img%203.png)

---

## 4.0 Own Hosts (Attacker)

### 4.1 Attacker Machine

The attacker machine is the computer used to perform the security assessment against the target application.

**Attacker Information:**

| Information | Details |
|---|---|
| Operating System | Windows |
| Node.js Version | v26.13.0 |
| npm Version | 11.2.0 |
| Git Version | 2.56.0.windows.4 |
| Browser | Microsoft Edge |
| Testing Tools | [To be completed] |

### 4.2 Attacker Environment

[Explain how the attacker machine accesses the locally hosted target application.]

**Figure 3:** [Insert attacker environment screenshot]

---

## 5.0 Methodology and Tools

The assessment will involve controlled testing of the selected web application.

### 5.1 Testing Methodology

1. Prepare the target environment.
2. Verify that the target application is accessible.
3. Identify the selected testing areas.
4. Perform authorized security tests.
5. Record observations and collect evidence.
6. Analyze the results.

### 5.2 Tools Used

| Tool | Purpose |
|---|---|
| Microsoft Edge | Access the target application |
| Git | Download the application source |
| Node.js and npm | Run the application |
| [Additional tools] | [Purpose] |

---

## 6.0 Findings and Evidence

### 6.1 Finding 1: [Vulnerability Name]

**Description:**

[Explain the identified vulnerability.]

**Testing Procedure:**

[Document the actual testing steps.]

**Evidence:**

[Insert screenshot of testing results.]

**Impact:**

[Explain the potential security impact.]

**Recommendation:**

[Explain how the vulnerability can be mitigated.]

---

### 6.2 Finding 2: [Vulnerability Name]

**Description:**

[Explain the identified vulnerability.]

**Testing Procedure:**

[Document the actual testing steps.]

**Evidence:**

[Insert screenshot of testing results.]

**Impact:**

[Explain the potential security impact.]

**Recommendation:**

[Explain how the vulnerability can be mitigated.]

---

## 7.0 Limitations

The assessment is limited to the selected OWASP Juice Shop application within the local testing environment.

Any technical difficulties, testing restrictions, or limitations encountered during the assessment will be documented in this section.

[Add actual limitations encountered.]

---

## 8.0 Interpretation and Analysis

[Analyze the results obtained during the vulnerability assessment.]

Discuss the identified vulnerabilities, their potential impact, the effectiveness of the testing process, and possible security improvements.

---

## 9.0 Conclusion

[Summarize the assessment, confirmed findings, and knowledge gained from conducting the laboratory activity.]

---

## 10.0 References

1. OWASP Foundation - Juice Shop Project: https://owasp.org/www-project-juice-shop/
2. OWASP Juice Shop GitHub Repository: https://github.com/juice-shop/juice-shop

