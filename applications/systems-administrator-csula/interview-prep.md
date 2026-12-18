# Interview Preparation: Cal State LA, IT Infrastructure Services

**Created:** 2026-12-17
**Stage:** Round 1 completed 2026-12-17
**Format / panel:** **[FILL IN]**

Backed by `master/career_inventory.md`. Items marked **[FILL IN]** need your own details; don't improvise them in the room.

---

## Three things to land

1. You already run VMware infrastructure in production, the one desired qualification they list.
2. You cover the stack: Windows Server, virtualization, firewall, storage, and hardware.
3. You protect uptime: test first, document changes, have a way back.

---

## Core stories

### 1. VDI rebuild after datastore failure (disaster recovery)

- **Situation:** A major datastore appliance failed, taking down VDI and other auxiliary servers.
- **Role:** You _assisted the IT Director_. Say so, then be specific about your part.
- **Action:** **[FILL IN]** what you rebuilt, and in what order.
- **Result:** **[FILL IN]** time to recover, and what changed afterward.

### 2. ESXi Host 10 vGPU failure (hypervisor and hardware)

- **Situation:** While updating ESXi hosts, a vGPU driver update failed on Host 10.
- **Action:** Used SSH to reach the ESXi command line and unloaded the NVIDIA kernel module before remediating. Workloads were moved between hosts with vMotion during the updates.
- **Result:** Driver issue resolved; host updates done without downtime.

### 3. 10ZiG DMZ connection server (security zones)

- **Situation:** Thin clients outside the network needed to reach the internal 10ZiG manager.
- **Action:** Used a connection server in the DMZ to bridge them securely.
- **Why it matters:** Same principle as separating web, application, and database servers: the exposed system is not the one holding the sensitive role.

### 4. Denver firewall rule (a mistake, change control)

- **Situation:** A rule meant to let the Orange manager server detect Denver thin clients disconnected the Denver servers.
- **Action:** You had documented each change as you made it, so you could reverse it quickly.
- **Lesson:** **[FILL IN]** what you do differently now.

### 5. Remote Horizon lag (troubleshooting)

- **Situation:** Remote users had lag on their virtual desktops.
- **Action:** Checked connection speed and session metrics, and traced it to a Unified Access Gateway bottleneck.
- **Result:** Resolved after UAG and session routing tuning; no further reports from the affected user.

### 6. Scoped Graph API access (security standards)

- **Situation:** A custom Python app needed to send email as certain users.
- **Action:** Worked with the Data Scientist to use RBAC tied to a management scope.
- **Result:** Access limited to one group instead of the whole tenant.

---

## Answers for the gaps

**Windows Server (a strength):** "I've administered Windows Server from 2012 R2 through 2025. Beyond Active Directory and file shares, I've used it to run thin client management, remote display management, Omnissa DEM, and App Volumes."

**Red Hat Linux:** "My production Linux experience is on Ubuntu. I set up and maintain our GitLab server on Ubuntu Server 24.04 LTS, including upgrades and SSH keys. I haven't run Red Hat in production. systemd, SSH, permissions, and logs carry over; what I'd need to ramp up on is dnf, SELinux, firewalld, and subscription management."

**Oracle and database design:** "I haven't worked with Oracle or designed databases. My data work has been querying and maintenance reports with our Data Scientist. I can support the server side of a database, and I'd lean on your DBAs while I learn Oracle."

**Exchange:** "I administered Exchange Online as part of a 56-user Microsoft 365 tenant." Don't imply on-premises Exchange.

**Law and compliance:** "I'm familiar with FERPA and its protection of student education records. In practice, that means least-privilege access and regular reviews, which I already do: I review group memberships quarterly."

---

## Likely questions

1. Walk us through your background. Why Cal State LA?
2. Describe your VMware experience. How do you patch hosts without downtime?
3. A production server is down. What do you do first?
4. Describe your backup and recovery experience. How do you know a backup works?
5. How would you separate web, application, and database servers?
6. What is your Linux experience? Red Hat?
7. How do you monitor many systems at once?
8. Tell us about a change that went wrong.
9. How would you protect student data on a server you manage?
10. How have you worked with people from different backgrounds? **[FILL IN]** The posting requires this, and the inventory has no story for it.

## Questions to ask

- What is the mix of Windows, Red Hat, and VMware today?
- Are any Red Hat 7 systems still in service, and is there a migration plan?
- Who owns Oracle: a DBA team or this role?
- How often is the disaster recovery plan tested?
- What should this person accomplish in the first six months?

---

## Before the interview

- [ ] Complete the **[FILL IN]** items
- [ ] Know your environment cold (lesson from the Whittier interview): ESXi and vCenter versions, host models, storage, HP Aruba switch models and firmware. FortiGate 200F runs FortiOS 7.4.12.
- [ ] Be able to explain VCA's DHCP scopes and how they map to VLANs and sites
- [ ] Try dnf, firewall-cmd, and SELinux on a Rocky or AlmaLinux VM
- [ ] Review FERPA basics, California's Information Practices Act, and CSU's information security policy
- [ ] Prepare a short answer on employment gaps (see career inventory)

## Post-Interview: Round 1 Questions (2026-12-17)

Recalled after the interview and grouped by theme. Each question has what they were likely assessing and an answer built from `master/career_inventory.md`, for a second round or a similar role. Strength ratings: **Strong** (solid evidence), **Partial** (some evidence, gaps), **Gap** (study area).

### How it went (fill in while it's fresh)

- Questions that felt strong: **[FILL IN]**
- Questions that felt weak or that you'd answer differently: **[FILL IN]**
- Anything about the team, environment, or next steps they mentioned: **[FILL IN]**

---

### A. Environment and scope

#### A1. How many servers do you manage? *(Partial)*

**What they're assessing:** Whether your scale matches theirs, and whether you know your own environment.

**Answer outline:**
- Give exact numbers: physical ESXi hosts, Windows Server VMs, Linux servers, and storage appliances. **[FILL IN] counts**
- Put scale in context: 120 VDI users, 7+ instant clone pools, 3 sites (LA, Denver, Orange).
- If the number is small, emphasize breadth: "Small enough that I own every layer: hypervisor, OS, storage, firewall."

**Lesson (also from Whittier):** this is the second interview to ask for specifics about your environment. Keep a one-page inventory with counts, models, and versions.

#### A2. What Linux distributions have you worked with? *(Partial)*

**What they're assessing:** Red Hat experience (required in the posting).

**Answer outline:**
- Production: Ubuntu Server 24.04 LTS running your self-hosted GitLab. You set it up, maintain it, manage SSH keys, and upgraded GitLab to 19.0.1-ee.
- Also WSL for internal tooling.
- Be direct about RHEL: no production time; systemd, SSH, permissions, and logs carry over; you'd ramp up on dnf, SELinux, firewalld, and subscription-manager.
- Stronger after hands-on work: build a Rocky or AlmaLinux VM in the homelab before any second round.

#### A3. How do you manage a hybrid environment (endpoints, Entra ID, SaaS, IaaS, on-premises infrastructure)? *(Strong except IaaS)*

**What they're assessing:** Whether you can run on-premises and cloud systems as one environment.

**Answer outline:**
- **Identity:** on-premises Active Directory plus Entra ID for 120+ accounts; you standardized email addresses across AD, Entra ID, and SaaS before the Ajera SSO rollout so every login matched.
- **Endpoints:** Intune compliance policies, Autopilot provisioning, LAPS for rotating local admin passwords, ScreenConnect for remote support.
- **SaaS:** SSO, MFA, and Conditional Access for Zoom, Bluebeam, GitHub, GitLab, Ajera, and Microsoft 365.
- **On-premises:** ESXi hosts, Horizon VDI, Windows Servers, FortiGate firewall, TrueNAS storage.
- **IaaS:** honest limit. Cloud storage only (Wasabi at VCA; Amazon S3 and Glacier at Flex; a Google Cloud cost audit). No Azure or AWS virtual machines on record. **[FILL IN] if you have more**

---

### B. Change management, upgrades, and migrations

#### B1. Walk us through your upgrade process. *(Strong)*

**What they're assessing:** Whether you upgrade safely, with testing and a way back.

**Answer outline (a repeatable process):**
1. Read release notes and check compatibility (for example, Horizon, VMware Tools, and FSLogix versions together).
2. Take a backup or snapshot first.
3. Test on a non-production target: you validate gold image snapshots on test pools before pushing them to production pools.
4. Schedule a window and notify users.
5. Upgrade in an order that keeps services up: use vMotion to move live workloads off an ESXi host, then patch it.
6. Verify, then document.

**Examples:** ESXi host updates (including fixing the failed vGPU driver on Host 10 over SSH), Horizon connection server upgrades, FortiGate firmware upgrades, and the GitLab upgrade to 19.0.1-ee.

#### B2. Describe a server migration you've done. *(Partial)*

**What they're assessing:** Planning, cutover, and data integrity.

**Answer outline:**
- **Best data migration:** moved 200,000+ building files to SharePoint with Microsoft's migration agent on a dedicated sync VM, then wrote a Python and Graph API script to generate 700+ share links for clients.
- **Platform migration:** rebuilt the VDI instant clone pools from Windows 10 to Windows 11 ahead of end of support.
- **Windows Server:** if you moved services off 2012 R2 to newer versions, that's your most on-target example. **[FILL IN] what moved, how you cut over, any downtime**

#### B3. How do you run a migration and manage stakeholder expectations? *(Strong)*

**What they're assessing:** Communication, not just technical steps.

**Answer outline: the RingCentral and Teams consolidation to Zoom**
- Why: better VDI compatibility and less to manage.
- Stakeholders: **[FILL IN] who you aligned with (leadership, department leads, front desk)**
- Expectations: timeline, what would change for users, training, and support during cutover. **[FILL IN] specifics**
- Supporting examples: the M&A integration (onboarded the acquired company's users, data, and hardware in 1–2 months with little visibility into their setup), and vetting new applications with department leads before integrating them.

---

### C. Operations

#### C1. How do you prioritize critical tickets? *(Strong)*

**What they're assessing:** Judgment under pressure.

**Answer outline:**
- Rank by **impact** (how many people, and whether it's customer-facing) and **urgency** (whether work is fully stopped).
- An outage affecting many users or a security incident beats one person's issue.
- Example: the inbound Zoom Phone queue where callers couldn't hear agents. It was customer-facing, so it went to the top.
- Communicate: tell affected users it's being worked on, give updates, and escalate when needed.

#### C2. What is the most complex script or tool you've built? *(Strong)*

**What they're assessing:** Systems-level programming (listed in the posting).

**Answer outline: the SharePoint share-link tool**
- **Problem:** after migrating 200,000+ files, the Benchmarking team needed the right link for each building client.
- **Build:** a Python script using the Microsoft Graph API to generate 700+ anonymous share links and map them to clients.
- **Details to have ready:** **[FILL IN] how it authenticated, how it handled errors and API throttling, what the output looked like**
- **Backups if asked for more:** a PowerShell AD audit that filtered out terminated users and produced CSV reports; scripts pushed through DEM before login; a Python dashboard cycler for networked displays.
- Mention that you peer-review AI-assisted code before using it in production.

#### C3. Building an application end to end: what are the security considerations (network, API, access)? *(Partial to Strong)*

**What they're assessing:** Whether you think about security across all layers.

**Answer outline, by layer:**
- **Network:** isolate development from production. You put a Python dev machine on an isolated guest network, and you use a DMZ for anything reached from outside (the 10ZiG connection server). Expose only the ports the app needs.
- **API:** least-privilege permissions. Your Graph API setup used RBAC scoped to one group instead of tenant-wide access. Keep secrets out of code, and rotate them.
- **Access:** SSO and MFA on the code platform, SSH keys for GitLab, role-based repository permissions.
- **Code:** version control in a self-hosted GitLab, code review before production, patch dependencies.
- **Data:** encrypt in transit and at rest; for student data, FERPA limits who can see it.
- **Operations:** logging and monitoring, so problems are noticed early.

---

### D. Storage, availability, and recovery

#### D1. Follow-up on SAN configuration *(Gap; study area)*

**What they're assessing:** Hands-on storage experience behind the VMware work.

**Answer outline:**
- What you have: TrueNAS storage and ESXi datastores; you assisted with the rebuild after the datastore appliance failed. **[FILL IN] how VCA's storage connects to the hosts (iSCSI or NFS, and dedicated storage network?)**
- **Study before any second round:**
  - iSCSI vs. Fibre Channel vs. NFS, and when each is used
  - LUNs, LUN masking, and zoning
  - Multipathing (more than one path to storage, for redundancy and throughput)
  - Separating storage traffic on its own VLAN or network
  - VMFS datastores, and storage capacity and performance monitoring

#### D2. How do you design for high availability (for example, clustering Omnissa Horizon)? *(Partial; study area)*

**What they're assessing:** Whether you design to avoid single points of failure, not just recover from them.

**Answer outline:**
- **Horizon:** multiple connection servers (replicas) behind a load balancer, and redundant UAGs for remote access. **[FILL IN] how many VCA runs**
- **vSphere:** HA restarts VMs on another host when one fails; DRS balances load; vMotion moves running VMs with no downtime (which you use for patching).
- **Below that:** redundant power (you install and service UPS units), redundant network paths, and storage with multipathing.
- Be honest about what you've built vs. what you know.

#### D3. Disaster recovery across power, network, applications, and hardware *(Strong to Partial)*

**What they're assessing:** Whether you think through every layer.

**Answer outline, by layer:**
- **Power:** server-grade UPS units, which you installed and service. **[FILL IN] generator or graceful-shutdown setup**
- **Network:** firewall config backups and documented changes; the Denver firewall rule rollback shows recovery from your own mistake.
- **Applications and data:** VM backups to drives stored offsite; Structural and Sustainability project data backed up to redundant file servers and Wasabi.
- **Hardware:** assisted the IT Director in rebuilding the VDI after the datastore appliance failed.

#### D4. What is your recovery process? *(Partial)*

**What they're assessing:** Whether recovery is planned and practiced, not improvised.

**Answer outline:**
1. **Assess:** what's down, how many people are affected, and whether it's a security incident.
2. **Communicate:** tell leadership and affected users, and keep updating them.
3. **Restore in priority order:** core infrastructure first (power, network, storage, identity), then the most critical applications.
4. **Verify:** confirm data integrity and that services work for users.
5. **Review afterward:** document the cause and what to change.

**Terms to use correctly:**
- **RTO (recovery time objective):** how long a service can be down.
- **RPO (recovery point objective):** how much data loss is acceptable.

**Backup basics:** follow the 3-2-1 rule (three copies, two types of media, one offsite), and test restores regularly. A backup you haven't restored from isn't proven.

**Datastore story:** **[FILL IN] recovery order, time to recover, what changed afterward**

---

### E. Working with people

#### E1. How would you foster cultural diversity and an inclusive, respectful environment? *(Partial; needs a personal story)*

**What they're assessing:** The posting requires "demonstrated interest and/or ability in working in a multicultural/multiethnic environment." Cal State LA's students, faculty, and staff come from a very wide range of backgrounds, languages, ages, and comfort levels with technology. They want to see that you'll serve all of them with the same patience and respect, and that you can show it with examples, not only values.

**Answer outline:**

1. **Start from why it matters to you.** One or two sentences on what diversity means to you personally. **[FILL IN] your background, languages you speak, or a community or experience that shaped how you see this. Keep it genuine and short.**

2. **Meet people where they are.**
   - Don't assume what someone already knows about technology, and don't make anyone feel bad for asking.
   - Explain things in plain language instead of jargon, and check that the explanation landed.
   - Example: coaching a coworker through a LastPass login problem and password manager habits, without making them feel at fault.

3. **Make help and documentation usable by everyone.**
   - Write guides that are clear and easy to follow. You already write and publish how-to guides on VCA's SharePoint intranet and post Zoom training recordings so people can learn at their own pace.
   - Think about accessibility: screen readers, captions on recordings, and readable formatting. CSU has a systemwide Accessible Technology Initiative, so mentioning accessibility shows you know the setting.
   - Offer more than one way to get help (in person, remote session, written steps), since people learn differently.

4. **Listen and treat every request with the same care.**
   - Every user gets the same priority rules and respect, whatever their role or title.
   - Ask questions and listen before fixing; people describe problems differently, and listening is how you find the real issue.

5. **Bring it back to the team.**
   - Be open to people with different working styles and backgrounds on the IT team itself.
   - Respect differences in schedules, holidays, and communication preferences.

**Closing line (adapt in your own words):**
> "To me, good IT support is respectful support. The people I help come from every background and every level of comfort with technology, and my job is to make each of them feel heard and leave able to do their work. That's how I try to work every day, and it's a big part of why a campus like Cal State LA appeals to me."

**Avoid:** generic statements with no example, or claiming formal diversity, equity, and inclusion work you haven't done.

---

### F. Security

#### F1. How do you handle system vulnerabilities and cyber threats? How do you manage patching? *(Strong on patching and detection; Partial on vulnerability scanning)*

**What they're assessing:** This was a multi-part question, so they want a full process, not one tool: how you find vulnerabilities, decide what to fix first, patch safely, protect systems you can't patch yet, and detect and respond to attacks. The posting asks for "network security measures, strategies, tactics, and systems" and the ability to "establish data security standards and procedures."

**Answer structure:** say up front that you'll cover it in steps ("find it, rank it, fix it, check it, watch for attacks"), then go through them. With multi-part questions it's easy to lose your place; a stated structure keeps you and the panel on track.

**1. Find out what's vulnerable**
- Keep an accurate inventory first. You can't patch what you don't know about. You maintain hardware inventory and lifecycle records for 100+ endpoints across 3 sites.
- Watch vendor security advisories for what you run: VMware/Omnissa, Fortinet, Microsoft, and others.
- **[FILL IN] any vulnerability scanner you've used (Nessus, Qualys, Defender Vulnerability Management, FortiGate's built-in checks).** If none, say you rely on vendor advisories and Defender, and you'd use the campus's scanning tools.

**2. Rank by risk**
- Fix the most dangerous issues first: the severity score (CVSS), whether attackers are already exploiting it (CISA's Known Exploited Vulnerabilities list), and how exposed the system is (internet-facing or internal).
- Example ordering: a known-exploited flaw on the internet-facing firewall or remote access gateway gets fixed right away; a low-severity bug on an internal server waits for the normal monthly window.

**3. Patch safely**
- Test, then roll out in stages, then go to production. Your VDI process does this: build and validate on test pools before pushing to the production pools.
- Avoid downtime: you move live workloads with vMotion before patching ESXi hosts.
- Control update timing: you use Group Policy to control update channels so non-persistent desktops don't auto-update outside the managed image.
- Breadth of what you patch: ESXi hosts, Horizon connection servers, FortiGate firmware, Windows and VDI images (Teams, FSLogix, VMware Tools, Horizon Client), GitLab, and Intune-managed endpoints.
- Have a way back: snapshots or backups before changes, and documented steps (the Denver firewall rollback shows why).

**4. Protect systems you can't patch yet**
- Limit exposure with firewall rules and segmentation. You've isolated a dev machine on a guest network and placed the thin client connection server in a DMZ.
- Turn off or restrict the vulnerable feature or service if the vendor offers a workaround.
- Watch those systems more closely until the patch is in.

**5. Reduce what attackers can use**
- Least privilege: access reviews every quarter, and scoped API permissions instead of tenant-wide access.
- Strong sign-in: MFA, Duo, SSO, and Conditional Access across your SaaS apps.
- LAPS, so local admin passwords rotate automatically instead of one shared password everywhere.
- Instant clone desktops are rebuilt from a clean image, which limits how long anything malicious can persist.

**6. Detect and respond**
- Darktrace for monitoring and triaging security incidents; you tuned it to cut false positives without losing real detections.
- Microsoft Defender plus a third-party agent for malware detection on endpoints.
- FortiGate log review.
- Response basics: contain (isolate the device or account), investigate, fix the cause, recover, and write up what happened.

**7. Bring users along**
- Users delaying updates is a real risk. Example ticket: a user put off a security update for about a week, and the forced reboot left the machine at a black screen. You fixed it through Safe Mode with a local admin account. That's a good case for enforcing patch deadlines and explaining to users why updates matter.

**Closing line:**
> "I treat it as an ongoing cycle, not a one-time task: know what we have, fix the riskiest things first, patch in a tested way that doesn't take services down, and keep watching, because some attacks get through no matter how current you are."

**Background:** CompTIA Security+ covers this material, so it's fair to mention as the foundation behind your process.

---

### G. Major system upgrades

#### G1. How do you handle major infrastructure upgrades, such as vCenter, ESXi, or Windows Server? *(Strong on ESXi and Horizon; Partial on vCenter)*

**What they're assessing:** B1 covers your general upgrade habits. This question goes deeper: whether you know the right **order** for upgrading connected systems, how you check **compatibility**, and how you keep services running. With VMware as the one desired qualification, expect follow-ups on vSphere specifically.

**Start with the rule that applies to all of them:**
> "Before a major upgrade, I check that everything that depends on that system supports the new version, I back it up so I can get back to a known good state, and I upgrade in the order the vendor requires. Usually that means management systems first, then the hosts or servers, then the agents and clients."

---

**vSphere (vCenter and ESXi)**

**Your hands-on experience:**
- Updated ESXi hosts by moving live workloads off each one with vMotion first, so users weren't affected.
- Fixed a failed vGPU driver update on Host 10 by connecting over SSH and unloading the NVIDIA kernel module before finishing the remediation.
- Configured virtual NICs on Dell EMC ESXi hosts during a new server build.
- Built and validated snapshots in vCenter on test pools before production.
- **[FILL IN] Have you upgraded vCenter itself, or only ESXi hosts? Which versions are you running?** Say only what you've done; the steps below cover the rest as knowledge.

**The process, in order:**
1. **Check compatibility.** Use Broadcom's interoperability matrix to confirm vCenter, ESXi, Horizon, backup software, and drivers (such as NVIDIA vGPU) all support the target version. Check that the server hardware is on the compatibility list for the new ESXi version.
2. **Back up vCenter.** Take a file-based backup of the vCenter appliance and a snapshot before upgrading.
3. **Upgrade vCenter first.** vCenter has to be at the same version as the hosts or newer, so it always goes before ESXi.
4. **Upgrade hosts one at a time.**
   - Put the host in maintenance mode. DRS (or you, manually with vMotion) moves its VMs to other hosts.
   - Apply the update with vSphere Lifecycle Manager, or manually for special cases like the vGPU driver.
   - Reboot, check the host is healthy, take it out of maintenance mode, and move to the next one.
   - Make sure the remaining hosts have enough capacity to carry the load while one is down.
5. **Update VMware Tools on the VMs**, and update VM hardware versions only when needed and in a maintenance window.
6. **Verify and document.**

**Horizon VDI (related, and a strength):**
- Upgrade order matters here too: connection servers, then the Unified Access Gateways, then the agents in the gold images, then Horizon Clients on user devices.
- You've upgraded Horizon connection servers, and you test new gold images on test pools before pushing them to production pools.

**Licensing (good to know):** since Broadcom bought VMware, licensing has changed to subscriptions, which is driving many organizations to re-plan upgrades. Asking how Cal State LA is handling it shows you follow the field.

---

**Windows Server**

**Your experience:** you've administered Windows Server from 2012 R2 through 2025, running Active Directory, DHCP, file shares, the 10ZiG thin client manager, remote display management, DEM, and App Volumes.

**Two ways to do it:**
- **In-place upgrade:** upgrade the existing server's operating system. Faster, but carries over old problems, and it's only supported between certain versions.
- **New build and migrate (usually preferred):** build a clean server on the new version, move the roles and data over, test, cut over, and retire the old server. Cleaner, and the old server stays available as a fallback.

**Role-specific steps:**
- **Domain controllers:** add a new domain controller on the new version, move the FSMO roles to it, confirm replication is healthy, then demote and remove the old one. Raise the domain and forest functional levels only after all old domain controllers are gone.
- **File servers:** copy data with permissions intact, then point users at the new server. Use a DFS namespace if you have one, so paths don't change.
- **Application servers** (like the thin client manager): check the vendor supports the new Windows Server version before you start.

**[FILL IN] Have you moved services off a 2012 R2 server to a newer version?** If yes, this is your best story for the question: what moved, how you cut over, and whether users noticed. 2012 R2 reached end of support in October 2023, so retiring it is an easy example of upgrading for security.

---

**Stakeholders and timing (from B3):**
- Schedule upgrades in maintenance windows, and on a campus, avoid busy times like the start of term, registration, and finals.
- Tell affected users and departments ahead of time, keep them updated, and confirm afterward that everything works.

**Closing line:**
> "The order and the compatibility checks are what make a major upgrade safe. I'd rather spend the time up front confirming everything supports the new version than find out mid-upgrade that something doesn't."

---

### H. Development methodology

#### H1. What is your development process for an app or script, from start to finish? Who are the stakeholders, and what are the main parts of what you build? *(Partial to Strong)*

**What they're assessing:** C2 covers *what* you've built and C3 covers *security*. This question is about *how* you work: whether you start from the users' needs, build in small tested steps, and leave behind something others can run and maintain. The posting asks for "application programming techniques and procedures" and "systems-level programming in a distributed, networked environment."

**Opening line:**
> "I start with the problem and the people who have it, not the code. Then I build the smallest version that works, test it with real data, and document it so someone else can run it."

---

**1. The process, in steps**

1. **Understand the problem.** Talk to the people who need it. What are they doing by hand now, what does "done" look like, and how will they use the output?
2. **Plan.** Decide on inputs, outputs, which systems it has to touch, what access it needs (least privilege), and how you'll know it worked.
3. **Build in small steps.** Get a basic working version first, then add to it. Keep the code in version control (your self-hosted GitLab, or git as you use for DEM configs).
4. **Test.** Run it against test or sample data before production, and test the failure cases too: bad input, missing permissions, network errors.
5. **Review.** You peer-review all AI-assisted code before it goes into production, even internal tools. You use Claude Code to research approaches and audit existing scripts, but you check the result yourself.
6. **Deploy carefully.** Start with a small run or a pilot group, confirm the results, then run it fully.
7. **Hand off and document.** Write how to run it, what it needs, and how to fix common problems. At Five Acres you wrote the deployment and maintenance documentation for the web app you extended; at VCA you maintain runbooks for your automation scripts.
8. **Maintain.** Check in with the users afterward, fix issues, and update it when the systems it depends on change.

**Methodology terms (if they ask):** this is an **iterative** (Agile-style) approach: build a little, get feedback, improve. For larger campus projects with fixed requirements and sign-offs, you'd follow the team's process, including formal change management.

---

**2. Stakeholders**

| Stakeholder | What they need from you | Your example |
| --- | --- | --- |
| End users / the requesting team | Something that solves their actual problem and is easy to use | Benchmarking team needed the right share link for each building client |
| Department or team leads | To know scope, timeline, and how it changes their team's work | Vetting applications with department leads before integrating them |
| Technical partners | Shared design decisions, access, and data | Worked with the Data Scientist on scoped Graph API access and on data queries and reports |
| IT leadership / your manager | Approval, priority, and that it's secure and supportable | **[FILL IN] how you got sign-off at VCA** |
| Security and compliance | Least privilege, data protection; on campus, FERPA for student data | Group-scoped RBAC instead of tenant-wide access |
| Whoever maintains it next | Documentation and clean, readable code | Runbooks and inline comments |

**On a campus, add:** the campus information security office, data owners for any student or employee data, and the departments whose work the tool changes.

---

**3. Components of what you build**

Describe a script or app in parts. It shows you design it instead of just writing it:

- **Input:** where the data comes from (a CSV, Active Directory, an API, a file share).
- **Authentication and access:** how it signs in, and with only the permissions it needs. Keep secrets out of the code.
- **Core logic:** the processing itself (filtering, matching, transforming).
- **Error handling and retries:** what happens with bad data, missing permissions, or an API limiting requests (throttling).
- **Logging:** a record of what it did, so you can troubleshoot and audit.
- **Output:** a report, a file, a change in a system, or a display.
- **Configuration:** settings kept separate from the code, so it can run in test and production without edits.
- **Scheduling or triggering:** run by hand, on a schedule, or by an event.

---

**4. Worked example: the SharePoint share-link tool**

Walk through it using the parts above:

- **Problem and stakeholders:** after migrating 200,000+ building files to SharePoint, the Benchmarking team needed to send each building client the right links.
- **Input:** the migrated files in SharePoint and a client-to-building mapping. **[FILL IN] where the mapping came from**
- **Authentication:** Microsoft Graph API. **[FILL IN] app registration and permission scope**
- **Logic:** generate an anonymous share link per item and match it to the right client.
- **Error handling and logging:** **[FILL IN] how it handled failures and API throttling**
- **Output:** 700+ share links, organized for the Benchmarking team to send. **[FILL IN] format (CSV, spreadsheet)**
- **Testing and rollout:** **[FILL IN] did you test on a small set first?**

**Backup examples:**
- **PowerShell AD audit:** reads Active Directory, filters out terminated users, and outputs a structured CSV for review.
- **Python dashboard cycler:** uses pyautogui to cycle the CALog and PC Tracker dashboards on networked displays, so no one has to recast them by hand.
- **Five Acres web app:** extended an internal app that used regular expressions to clean child incident report data for the research team, and documented its deployment and maintenance.

**Closing line:**
> "Whether it's a fifty-line script or an app, I follow the same approach: understand who it's for, build it in small tested pieces with only the access it needs, and leave it documented so it doesn't depend on me."
