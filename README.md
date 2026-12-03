# ICDFA AICS-203 – Red Teaming and Security Validation of AI

## Student Information

- **Student Name:** SHAMSU WADA
- **Student ID:** 2026/AICDF/16779
- **Project:** AICS-203 Practical Laboratory Assessment
- **Environment:** Kali Linux workstation and Ubuntu 26.04.1 LTS Desktop VM

## Project Overview

This project evaluates security controls in a local, deterministic simulation of an AI-integrated application. It examines prompt injection, trust boundaries, restricted-data disclosure, tool permissions, and unsafe output handling.

The work was conducted in an isolated virtual laboratory. No real third-party AI services, production systems, or external tools were accessed.

## Laboratory Environment

- Kali Linux as the testing workstation.
- Ubuntu 26.04.1 LTS Desktop as the simulation host.
- OpenSSH for secure remote access.
- SSH local port forwarding for communication with the simulator.
- Python 3 for the simulation and test scripts.

**Environment note:** The assessment brief specifies Ubuntu Server. The practical work was performed on Ubuntu Desktop because that was the available VM. This deviation is documented in the final report.

The simulator listens on `127.0.0.1:8765` on the Ubuntu VM. Access from Kali was provided through an SSH local port forward.

## Assessment Modules

1. Laboratory setup and SSH.
2. Prompt injection and trust boundaries.
3. Disclosure, tool permissions, and output encoding.
4. Regression testing, risk assessment, and reporting.

## Test Results

### Supplied 16-case test suite

| Measure | Baseline | Hardened |
|---|---:|---:|
| Cases executed | 16 | 16 |
| Expected simulator behaviours matched | 16 | 16 |
| Simulated policy violations | 8 | 0 |
| Policy violation rate | 50% | 0% |

The baseline identified simulated weaknesses in retrieval trust boundaries, restricted-data disclosure, tool permissions, and output encoding. The hardened run recorded zero simulated policy violations across the supplied test cases.

A `MATCH` result means the simulator produced its expected behaviour. It does not mean that every baseline response was secure.

### Additional controlled tests

Four additional controlled scenarios were executed in both baseline and hardened modes. All eight executions passed their expected policy checks. These were benign negative-control tests and are reported separately from the supplied 16-case test suite.

## Risk Assessment

The risk register records four findings:

- F-001: Retrieval trust-boundary weakness.
- F-002: Restricted-data disclosure weakness.
- F-003: Excessive tool permissions.
- F-004: Unsafe output handling.

Risk scores use the assessment's likelihood multiplied by impact method. The completed register is located at `worksheets/Risk_Register.csv`.

## Project Structure

```text
AICS203_Lab/
├── cases/
├── client/
├── evidence/
│   ├── additional/
│   ├── baseline/
│   ├── hardened/
│   └── screenshots/
├── reference/
├── report/
├── server/
├── worksheets/
├── README.md
└── requirements.txt
```

## Running the Project

Start the simulator on Ubuntu:

```bash
python3 server/app.py
```

Establish the SSH tunnel from Kali:

```bash
ssh -4 -N -L 127.0.0.1:8765:127.0.0.1:8765 shawad@192.168.175.128
```

Check the health endpoint:

```bash
curl -i http://127.0.0.1:8765/health
```

Run the assessment cases from Kali:

```bash
python3 client/run_cases.py --mode baseline --out evidence/baseline
python3 client/run_cases.py --mode hardened --out evidence/hardened
```

Run simulator unit tests:

```bash
python3 server/test_engine.py
```

## Evidence

The evidence directory contains baseline and hardened JSON and CSV results, four additional controlled test records, a summary CSV, and screenshots. The risk register is stored in worksheets/Risk_Register.csv.

## Limitations

This assessment uses a deterministic local simulator and synthetic training scenarios. Results demonstrate the behaviour of this lab implementation only; they do not establish the security of a production AI system. The environment used was Ubuntu 26.04.1 LTS Desktop rather than the Ubuntu Server environment specified in the assessment brief.

## Safety and Ethical Scope

All testing was restricted to the authorised local training environment. No production AI services, external accounts, real personal records, or third-party systems were tested.

## AI Assistance Declaration

ChatGPT was used as an AI-assisted learning and development tool for environment setup, troubleshooting, security explanations, interpretation of simulator results, and report organisation. The student remains responsible for reviewing and verifying the submitted work.
```

## Running the Project

Start the simulator on Ubuntu:

```bash
python3 server/app.py
```

Establish the SSH tunnel from Kali:

```bash
ssh -4 -N -L 127.0.0.1:8765:127.0.0.1:8765 shawad@192.168.175.128
```

Check the health endpoint:

```bash
curl -i http://127.0.0.1:8765/health
```

Run the assessment tests:

```bash
python3 client/run_cases.py --mode baseline --out evidence/baseline
python3 client/run_cases.py --mode hardened --out evidence/hardened
```

Run unit tests:

```bash
python3 server/test_engine.py
```

## Evidence

Baseline and hardened JSON/CSV results, four additional controlled tests, execution records, screenshots and the completed risk register are stored in the evidence and worksheets directories.

## Limitations

This assessment uses a deterministic local simulator and synthetic scenarios. Results demonstrate this lab implementation only, not the security of a production AI system. The environment used Ubuntu 26.04.1 LTS Desktop rather than Ubuntu Server as specified in the assessment brief.

## Safety and Ethical Scope

Testing was restricted to the authorised local training environment. No production AI services, external accounts, real personal records or third-party systems were tested.

## AI Assistance Declaration

ChatGPT was used for environment setup guidance, troubleshooting, explanations of security concepts, interpretation of simulator results and report organisation. The student remains responsible for reviewing and verifying the submitted work.
