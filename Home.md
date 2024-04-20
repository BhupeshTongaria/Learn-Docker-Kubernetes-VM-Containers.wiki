
***
Welcome to the Learn-Docker wiki!

# What is Docker
Docker is a containerization platform that allows developers to package applications and their dependencies into lightweight, portable containers, enabling consistent deployment and scaling across various environments.

Overall Status: <b><font color = amber> Differnces between Docker and VMs</b>

| Aspect               | Docker Containers      | Virtual Machines (VMs) |
|--|--|--|

| Technology           | Containerization       | Virtualization |

| Overhead             | Low                    | High |

| Resource Usage       | Lightweight            | Resource-intensive |

| Isolation            | Process-level isolation | Full operating system isolation |

| Startup Time         | Seconds                | Minutes |

| Operating System     | Shares host OS kernel  | Each VM has its own OS kernel |

| Dependency Size      | Small (shared kernel)  | Large (includes full OS) |

| Performance          | Near-native            | Slightly degraded due to virtualization |

| Deployment Flexibility | Can run multiple containers on one host | Each VM requires its own host |

| Scaling              | Horizontal scaling with containers | Vertical scaling with larger VM instances |


Overall Status: <b><font color = amber>Review Completed</b>
|  Security Control| Status  |  Remarks|
|--|--|--|
| Threat model (manual) | <b><font color = Green>Done</b> | [Overall Threat Model](https://dev.azure.com/slb-swt/carbon/_wiki/wikis/carbon.wiki/42716/Infrastructure)  |
| Architecture diagram (manual) | <b><font color = orange>In Progress</b> | [Architecture](https://dev.azure.com/slb-swt/carbon/_wiki/wikis/carbon.wiki/35953/Architecture) |
| Cloud Critical Controls Completion (manual) | <b><font color = green>Done</b> | [Zenith Cloud Critical Control - Azure - Q4 2023](https://slb001-my.sharepoint.com/:x:/g/personal/sloucks_slb_com/ETTVOsv4vj5NnhrLCV2G2JYBZ-BXWb_zj5AnFqWFr1R-rA?e=tZCu9R) |
| Data Privacy Compliance - DPQP (manual) | <b><font color = green>Approved</b> | [DPM-QP-004026](https://slb.service-now.com/nav_to.do?uri=u_quality_process_task.do?sys_id=1750afc387d4b1902f0e32273cbb35fc%26sysparm_view=Data_Privacy_QP) |
| Trade Control Compliance - TCC (manual) |  <b><font color = Green>Done</b> |[Zenith Seismic Processing TCC](https://slb001.sharepoint.com/sites/TCCSoftwareMatrix/SiteAssets/tccapp/pages/index.aspx#/viewOnlyInterview?classificationID=2160) |
| Network Usage Compliance - [DPM-NAQP-0001967] | <b><font color = green>Approved</b> | [NAQP Report] |
| Application source code scan (SAST) | <b><font color = Green>Review Completed</b> | [Details](#**static-application-security-testing-%26-software-composition-analysis**) |
| Application Dynamic Testing (DAST) for Websites and REST APIs | <b><font color = green>Review Completed</b>  |    |
| Authorization/Authentication/Security Testing | <b><font color = green>Review Completed</b>  |     |
| SSL Certificate Check | <b><font color = green>Review Completed</b>  |z-voltron-adapter deployment is pending in EVT and P4D |
| Web Headers Check | <b><font color = green>Done</b> | All are Passed |
|Open Source Components Vulnerability Check | <b><font color = green>Review Completed</b> | [Details](#**static-application-security-testing-%26-software-composition-analysis**) |
|Open Source Components License Check|<b><font color = green>Review Completed</b> | [Details](#**static-application-security-testing-%26-software-composition-analysis**) |
|Containers Security Compliance|<b><font color = green>Review Completed</b>| [Details](#**container-security-compliance**)  |
