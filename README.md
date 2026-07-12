# SIEM-Splunk-Lab

## Objective

Analyze Sysmon logs in Splunk SIEM to investigate REvil ransomware attack behaviors and decode recovery sabotage commands.

## Skills Learned

- SIEM log and event analysis
- Threat Huniting
- Discover attack file used (ransomeware)
- Track attacker's activities
- Identifying and decoding hash


## Tools Used

- Splunk SIEM
- Free Form Matter Hash encoder/decoder


## Steps

Find ransomeware .txt file

<img width="1366" height="676" alt="Splunk Lab Screenshot 1" src="https://github.com/user-attachments/assets/9f4db6de-243c-429b-9262-61c4180360b1" />






Identify process ID associated with the ransomeware

<img width="1366" height="677" alt="Splunk Lab Screenshot 2" src="https://github.com/user-attachments/assets/bbdea9a4-96ee-4894-bb63-591856019b02" />





Identify ransomeware executable file

<img width="1366" height="676" alt="Splunk Lab Screenshot 3" src="https://github.com/user-attachments/assets/c21e9ab9-db38-4a6a-ab0e-a5d3be4677bd" />



Find encoded commandline used to disrupt system recovery methods

<img width="1366" height="679" alt="Splunk Lab Screenshot 4" src="https://github.com/user-attachments/assets/280d6e24-ecca-4b5c-93d8-249cb669f9cb" />



Decode to uncover the command used

<img width="1366" height="681" alt="Splunk Lab Screenshot 5" src="https://github.com/user-attachments/assets/95d6543e-0c41-403c-90b6-ca135fe0384e" />



Lab completion confirmation

<img width="1366" height="677" alt="Splunk Screenshot 6" src="https://github.com/user-attachments/assets/c602fddf-93e3-40bd-817f-9b45e4203249" />



