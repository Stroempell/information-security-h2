# information-security-h2
## Subtask x) - Intelligence-Driven Computer Network Defense

### Summary
Organizations previously used processes to handle automated worms and viruses **after** the compromise. The same methods can't be used for Advanced Persistent Threats (APT). These threats use advanced tools, zero-days etc. over long periods.  

The cyber kill chain breaks down intrusions into phases: 
  - reconnaissance
  - weaponization
  - delivery
  - exploitation
  - installation
  - C2
  - actions on objectives
Defenders can disrupt any stage through detection, denial, disruption, degradation, deception or destruction.  
  
Intelligence-driven computer network defense focuses on attackers' capabilities and motives, using indicators (atomic, computed, behavioral) to anticipate and block attacks. Analyzing the entire kill chain gives a more resilient security; if attackers repeat any steps, it exposes weaknesses that defenders can patch.  
  
A case study was also done, with socially engineered emails with malicious attachments (PDF and Powerpoint zero-day). They were stopped by identifying repeating indicators. This once again proves that analysis of the cyber kill chain *is* effective.
  
Interested in a more thorough explanation? Read the description down below. If not, jump to the [next](#tactics-tools-and-procedures) topic.

### Description

#### Introduction
- Up to now, organizations relied on technologies and processes to mitigate risks for automated viruses and worms. These use the following assumptions: 
  - Response happens after point of compromise
  - Compromise is result of fixable flax
- Now, there is a new class of threat (e.g. information leak about military). These are classified under Advanced Persistent Threats, or APT
- In 2005, the UK and US issued alerts describing targeted, socially engineered emails. Their goal is to extract infromation. They were over a significated period of time and evade firewalls. 
- Multiple intrusions happend in 2007 in the US, mostly from China, targeting US military and government systems. 
- APT don't have easy fixes. APT actors use advanced tools, zero-day exploits etc. that patching can't detect or mitigate. Responses to this can't be solved the same way as previous threats; a different way of thinking is necessary (to also anticipate them). 
- Kill chain describes structure of intrusion. Each phase has corresponding measures to take. 

#### Related work
- USA Department of Defense uses kill join, along with US airforce. They're also used to model IED (improvised explosives) attacks and terrorist attacks.
- Early phase based models have been used in information security, but were more focused on post-compromise countermeasures than early detection. 

#### Intelligence-driven Computer Network Defense
- Intelligence-driven computer network defense is a risk management strategy. It addreses the sources of the risk, including the threat actors' capabilities and motives. The strategy is a continuous process. 
- The effect is more resilient security. APT actors repeatedly try to intrude in systems and adjust their method based on success. In a kill chain model, if just one of the components is mitigated, it breaks the chain. If defenders implement countermeasures faster than attackers, attackers don't have an inherent advantage.
- The fundamental component is the indicator (= piece of information that describes intrusion)
  - atomic - can't be broken down in smaller parts. (e.g. ip addresses, email addresses)
  - computed - dirved from data involved in accident. (e.g. hash values, regex)
  - behavioral - collection of computed and atomic indicators. (e.g. using a certain regex expression to an ip address, they generated network traffic. after, it was replaced by one matching a certain hash value)
  - cyber kill chain:  
    1. reconnaissance - research (mail listing, social relationships etc.)
    2. weaponization - (couple remote access trojan with deliverable payload - e.g. pdf)
    3. delivery (e.g. email attachments, website, USB drive)
    4. exploitation (weapon targets certain service e.g. task scheduler)
    5. installation (installation of backdoor to have persistent access)
    6. command and control (C2) (compromised target must interact with interact with internet)
    7. actions on objectives (intruders can do what they want to do e.g. steal data)
- actions to take are: 
  - detect
  - deny (firewall)
  - disrupt (disconnect)
  - degrade (bad connection)
  - deceive (dns redirect, 'honeypot')
  - destroy
- if attacker exploits zero-day but uses same tools, defender can protect against tools
- all attacks should be analyzed and the kill chain must be followed to see if there might be other vulnerabilities *if* the attack was successful.

#### Case study
- Email coming from someone that really worked at company had malicous attachment. File uses known but unpatched vulnerability.
- In pdf there was a real file and the malicious, portable executable (PE). The files were encrypted. While opening the files, the PE would execute the malicious code and also a legit template. Every step in the kill chain was executed, apart from action on objectives.
- Another attempt was made using the same method, but another IP. It was also not acted on.
- Finally, a different method was used, yet it was sent to the same IP address. It was a zero-day exploit for powerpoint. 
- Analyzing all the indicators, the defenders found similarities between them and protect against them. 

#### Summary
- Analyzing the whole chain is important for APT. Older processes that focus on vulnerabilities are insufficient. It's essential to understand the attacker, their methods and motives. 
- If the attacker repeats any steps, it's a liability for them. 

## a) Tactics, tools and procedures
- Tactic (the attackers' goal): **Impact** - The attacker wants to manipulate, interrupt, or destroy your systems and data.
- Technique (how does the attacker want to achieve their goal): **Brute force** - gain access to a password; systematically guessing it using repetitive or iterative mechanisms
  - Subtechnique (more specific description of a certain technique, a level lower): **Password guessing** - with or without knowledge, trying to guess the password
- Procedure (specific implementation of a certain technique):  SpeakUp uses a pre-defined list of usernames and passwords to try to log in to administrative panels

## b) Install Debian image
Done
## d) Install linux on a VM
Alma linux is installed.  


## References
- Karvinen 2024: Information Security Course, https://terokarvinen.com/information-security/
- Hutchins et al 2011: Intelligence-Driven Computer Network Defense Informed by Analysis of Adversary Campaigns and Intrusion Kill Chains: https://lockheedmartin.com/content/dam/lockheed-martin/rms/documents/cyber/LM-White-Paper-Intel-Driven-Defense.pdf
- MITRE ATT&CK Matrix for Enterprise: https://attack.mitre.org/
