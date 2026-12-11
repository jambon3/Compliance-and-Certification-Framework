# Microsoft Intune – Windows Update Compliance Mapping

## 1. Overview

This document describes how Microsoft Intune Windows Update policies support the implementation of cybersecurity controls under:

- CMMC 2.0 Level 2
- NIST SP 800-171 Revision 2
- ISO/IEC 27001:2022

The purpose is to establish a documented Windows Update management process that supports vulnerability remediation, endpoint security, configuration management and controlled software deployment.

Microsoft Intune is used to centrally configure and manage Windows Update policies across company-managed endpoints.

**Scope:** Company-managed Windows devices in Canada.

**Management platform:** Microsoft Intune.

**Policy:** Windows Update Ring.

## 2. Compliance Framework Mapping

### 2.1 CMMC 2.0 Level 2 – NIST SP 800-171 Rev. 2

The following security requirements are relevant to Windows Update management.

| Control | Requirement | Intune Implementation |
|---|---|---|
| SI.L2-3.14.1 | Identify, report and correct system flaws in a timely manner. | Deploy Windows security and quality updates within established remediation timeframes. |
| SI.L2-3.14.2 | Provide protection from malicious code at appropriate locations. | Maintain updated Windows components and support endpoint protection mechanisms. |
| SI.L2-3.14.3 | Monitor security alerts and advisories and take appropriate action. | Monitor Microsoft security advisories and assess applicable patches. |
| SI.L2-3.14.4 | Update malicious code protection mechanisms when new releases are available. | Maintain updated endpoint protection components through appropriate security policies. |

**Implementation objective:**

Establish a repeatable process for identifying Windows vulnerabilities, evaluating available updates, deploying patches and verifying successful installation.

### 2.2 ISO/IEC 27001:2022 – Annex A

The following ISO controls are relevant to the Windows Update management process.

| Control | Control Name | Intune Implementation |
|---|---|---|
| A.8.1 | User Endpoint Devices | Apply consistent update and security configurations to managed Windows endpoints. |
| A.8.7 | Protection Against Malware | Support endpoint malware protection through updated operating system components and security mechanisms. |
| A.8.8 | Management of Technical Vulnerabilities | Identify vulnerabilities and deploy applicable security updates. |
| A.8.9 | Configuration Management | Maintain documented and centrally managed Windows Update configurations. |
| A.8.32 | Change Management | Test and validate updates before production deployment. |

**Implementation objective:**

Maintain secure endpoint configurations through centralized update management, vulnerability remediation and controlled deployment procedures.

## 3. Windows Update Policy Configuration

The following configuration represents the recommended starting point for Canadian company-managed Windows devices.

### 3.1 Update Settings

| Setting | Configuration |
|---|---|
| Microsoft product updates | Allow |
| Windows drivers | Allow |
| Quality update deferral | 0 days |
| Feature update deferral | 30 days |
| Upgrade Windows 10 to Windows 11 | Yes, subject to compatibility and approval |
| Feature update uninstall period | 10 days |
| Enable pre-release builds | Not Configured |
| Select pre-release channel | Not Configured |

### 3.2 User Experience Settings

| Setting | Configuration |
|---|---|
| Automatic update behavior | Auto install at maintenance time |
| Active hours start | 8:00 AM |
| Active hours end | 5:00 PM |
| Option to pause Windows updates | Disable |
| Option to check for Windows updates | Enable |
| Change notification update level | Use default Windows Update notifications |

### 3.3 Deadline Settings

| Setting | Configuration |
|---|---|
| Use deadline settings | Allow |
| Deadline for feature updates | 7 days |
| Deadline for quality updates | 3 days |
| Grace period | 2 days |
| Auto reboot before deadline | No |

**Note:** These values are recommended starting configurations. Update deadlines, restart behavior and feature update deployment must be validated through pilot testing and organizational change management.

## 4. Vulnerability Management Process

Windows Update management should be integrated into the organization's vulnerability management process.

Recommended workflow:

1. **Identify:** Monitor Microsoft security advisories and vulnerability disclosures.
2. **Assess:** Determine whether affected Windows devices are exposed to the identified vulnerability.
3. **Prioritize:** Establish remediation priority based on severity, exposure and operational impact.
4. **Test:** Deploy updates to a controlled IT pilot group.
5. **Deploy:** Expand approved updates to production devices.
6. **Verify:** Review Intune deployment reports and confirm successful installation.
7. **Document:** Retain deployment results and remediation records as compliance evidence.

## 5. Deployment Strategy

Updates should be deployed in stages to minimize operational disruption.

| Device Group | Purpose | Deployment Stage |
|---|---|---|
| IT-Pilot-Devices | Initial update testing and validation | First |
| Canada-Production-Devices | General employee endpoints | Second |
| Canada-Critical-Devices | Operationally sensitive endpoints | Controlled deployment |

### Deployment Procedure

1. Assign the Windows Update Ring to the IT pilot group.
2. Monitor installation status and device compatibility.
3. Validate critical business applications.
4. Investigate failed installations and unexpected behavior.
5. Obtain appropriate approval before expanding deployment.
6. Deploy to Canadian production devices.
7. Monitor compliance and outstanding updates.

## 6. Audit Evidence Requirements

The organization should maintain evidence demonstrating that Windows Update management controls are implemented and operating effectively.

| Evidence | Description | Compliance Relevance |
|---|---|---|
| Intune Update Ring configuration | Documents configured Windows Update settings. | CMMC SI.L2-3.14.1 / ISO A.8.9 |
| Dynamic device group membership | Identifies devices targeted by the policy. | ISO A.8.1 / A.8.9 |
| Update deployment reports | Demonstrates update deployment activity. | CMMC SI.L2-3.14.1 |
| Update compliance reports | Shows successful and failed installations. | CMMC SI.L2-3.14.1 |
| Vulnerability remediation records | Documents identified vulnerabilities and corrective actions. | ISO A.8.8 |
| Security advisory assessments | Documents evaluation of applicable security advisories. | CMMC SI.L2-3.14.3 |
| Change management records | Demonstrates testing, approval and controlled deployment. | ISO A.8.32 |

## 7. Monitoring and Maintenance

IT administrators should periodically review:

- Windows Update installation status.
- Devices with pending security updates.
- Failed update installations.
- Devices that have not checked in with Intune.
- Vulnerability remediation progress.
- Windows 11 compatibility.
- Update-related operational incidents.
- Exceptions and devices requiring manual remediation.

**Microsoft Intune monitoring location:**

Microsoft Intune Admin Center → Devices → Windows → Windows updates.

## 8. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| IT Administrator | Configure and maintain Windows Update policies. |
| IT Security | Monitor security advisories and assess vulnerability exposure. |
| IT Management | Approve deployment procedures and significant changes. |
| Endpoint Support | Investigate failed installations and remediate affected devices. |
| Compliance / Audit | Review supporting documentation and implementation evidence. |

## 9. Limitations and Compliance Considerations

- An Intune policy configuration alone does not demonstrate successful patch deployment.
- Dynamic device groups must accurately identify the intended endpoints.
- Windows Update deadlines must be monitored and validated.
- Critical systems may require separate update deployment procedures.
- Feature update deferrals should be coordinated with separate Intune Feature Updates policies.
- Windows driver updates should be evaluated for hardware compatibility.
- Exceptions must be documented, justified and periodically reviewed.
- Windows Update management does not replace vulnerability scanning or endpoint detection and response.

**Important:** This policy supports the implementation of relevant CMMC and ISO 27001 controls. It does not independently establish compliance or certification. The organization must demonstrate that applicable requirements are implemented, monitored and operating effectively.

## 10. References

### CMMC and NIST

- [CMMC Program – Department of Defense](https://dodcio.defense.gov/CMMC/)
- [32 CFR Part 170 – Cybersecurity Maturity Model Certification](https://www.ecfr.gov/current/title-32/subtitle-A/chapter-I/subchapter-G/part-170)
- [NIST SP 800-171 Revision 2 – Protecting Controlled Unclassified Information](https://csrc.nist.gov/pubs/sp/800/171/r2/upd1/final)

### ISO

- [ISO/IEC 27001:2022 – Information Security Management Systems](https://www.iso.org/standard/27001)

### Microsoft

- [Windows Update for Business documentation](https://learn.microsoft.com/en-us/windows/deployment/update/)
- [Manage Windows Update settings in Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-update-settings)

## 11. Document Control

| Property | Value |
|---|---|
| Document | Intune Windows Update Compliance Mapping |
| Environment | Canada |
| Platform | Microsoft Intune |
| Frameworks | CMMC 2.0 / NIST SP 800-171 / ISO 27001:2022 |
| Document type | Technical Implementation and Compliance Mapping |
| Owner | IT Department |
| Review frequency | Every 6 months or following significant changes |

---

**End of Document**
