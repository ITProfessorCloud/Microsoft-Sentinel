# ASIM-NetworkSession

KQL queries built on the ASIM Network Session schema (`_Im_NetworkSession`), so they work across any firewall or network source that has an ASIM parser.

## Available Detections

| Rule | Description | Blog |
| --- | --- | --- |
| [Internal host failed connection fan-out (ASIM Network Session)](https://github.com/ITProfessorCloud/Microsoft-Sentinel/blob/main/KQL/ASIM-NetworkSession/Analytic%20Rules/internal-host-failed-connection-fan-out.json) | Detects an internal host that suddenly fails connections to far more distinct destinations than its own history supports. The rule scores each internal source against its own hourly fan-out peak from the previous 14 days, excluding the detection window, and fires only when the fan-out is new for that source and at least one corroborating signal is present: estate-wide spread, a threat intelligence match on a destination, concentration on lateral movement ports, a port sweep, or raw volume above 5000 failures. This shape catches a compromised host mapping the estate, worm propagation, and blocked command and control fan-out, while staying silent on standing noise from monitoring platforms and scheduled scanners. | [Read Blog](https://www.itprofessor.cloud/fixing-the-excessive-failed-connections-analytic-rule/) |
