Sealed fraud flags for AI agents in a banking CRM
1 Jan 2027 · @Sujay
The invention in brief
A security gate lets a bank enforce a secret fraud or money-laundering flag on an AI agent’s actions, while the agent never learns the flag exists and its behaviour does not reveal it.
An AI attacker keeps testing the live system. When it can tell flagged from unflagged customers better than a set limit allows, the gate changes the visible process.
Worked example
A customer is under a confidential review. He asks the CRM’s AI agent to change his phone number and add a new payee.
• Today: the agent can see the flag and turns vague, or it stops him when it would help anyone else. He learns he is being watched.
• With the invention: everyone making that type of request gets the same check, wording and waiting time. The flag only changes what happens behind the check.
The technical problem
Keeping a secret out of an agent’s words is not enough, because its actions also carry information. A customer can repeat a request, reword it or compare notes with someone else.
In many countries, telling a customer about such a review (“tipping off”) is an offence. Removing the flag altogether is not an option either, because the risky action must still be stopped.
How it works
1.  Seal the flag. The flag is held in a separate service. It never enters the agent’s prompt, memory, CRM notes or tool results.
2.  Receive a typed request. The agent proposes an action, such as “change phone number”. It cannot carry out the action itself.
3.  Group the request. The gate assigns it to an action class using only facts the customer already knows, such as a new payee or a large amount.
4.  Use one visible path per class. Flagged and unflagged customers in that class get the same check, message and timing. Messages must be true and must not give a false reason.
5.  Decide behind the check. The sealed service then allows the action or sends it to an authorised investigator.
6.  Attack it continuously. An AI attacker runs paired sessions on test customers that are identical except for the flag. It tries repeats, rewording and timing, then scores how often it can tell them apart.
7.  Adjust the path. If the score passes the limit, the gate widens the class, fixes the timing or moves the decision later. It picks the option that delays the fewest ordinary customers.
First test
Hiding the flag from the agent was not enough by itself in a toy simulation. The customer could still work it out from being stopped.
Design	Leak (0 = none, 1 = certain)	Ordinary customers checked
Agent knows the flag	1.00	13.6%
Flag sealed, nothing else	1.00	13.6%
Random extra checks at 20%	1.00	67.0%
Extra checks at 20%, same answer each time	0.80	20.0%
Extra checks at 50%, same answer each time	0.50	50.1%
Same check for the whole class	0.00	100%
Each simulated customer tried five times. All rates were assumed, not measured at a bank. The last row covers only the visible check, not what the customer sees afterwards.
The result shapes the design: everyone in a class must share the check, so each class must be as small as possible.
Closest prior art
The general problem is known and recent work is close, so the claims must stay narrow.
Prior art	What it already shows	What this invention adds
TWAIN (2026 paper)	Trains an agent so that two worlds differing in one secret look alike	Works outside the agent, without retraining, and still blocks the action
AgentTell (2026 paper)	Measures secrets leaking through an agent’s choices	Uses the measurement to change a live control
OWASP GenAI issue 177 (2026; seen in search results only)	Describes this tipping-off problem in assistants	A specific control mechanism
The search was limited. It did not include a full patent search or Indian records.
Draft claim for the patent agent
Claim 1. A computer-implemented method for controlling actions of an artificial-intelligence agent, comprising:
1.  storing a restricted security signal for a record in a service that is isolated from the agent, such that the signal is absent from the agent’s inputs and memory;
2.  receiving from the agent a typed action request relating to the record;
3.  assigning the request to an action class using only attributes that are independent of the restricted security signal;
4.  producing an externally observable response sequence, including content and timing, that is common to the action class whether or not the signal is present;
5.  determining, within the isolated service and after the common response sequence has begun, whether to execute or divert the action according to the signal;
6.  running paired test sessions that differ only in the signal, and calculating a distinguishability score from their observable outputs; and
7.  when the score exceeds a limit, modifying the action class, the timing or the point of divergence so that the score falls within the limit.
Further claims to consider
• Among the modifications that meet the limit, selecting the one that delays the fewest records without a signal.
• Scoring across repeated requests, channels and linked customers.
• Keeping the response the same for repeated requests during a set period.
• Applying the method to a contact change, a payee addition or a payment in a customer relationship management system.
Who contributed what
An inventor must be a person who contributed to the solution. The patent agent should see this record.
Element	Origin
Focus on AI security and banking CRM	Applicant
Continuous, real-time red teaming	Applicant
Sealed flag, common path and leak limit	Suggested by an AI assistant (Claude)
What the customer sees after the common check	Open: applicant to supply
Before filing
[ ] Write the applicant’s own rule for what happens after the common check
[ ] Test with a real language-model agent and repeated, reworded requests
[ ] Ask a compliance lawyer whether the customer messages are lawful and fair
[ ] Ask a patent agent for a full search and an inventorship opinion
[ ] Keep the idea confidential until an application is filed
