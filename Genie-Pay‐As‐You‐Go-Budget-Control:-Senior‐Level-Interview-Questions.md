*  Billing model and pricing
1. Walk me through how Genie is billed. What is free, what is billed, and what is a separate charge?
  
Databricks Genie billing is mainly consumption-based.
- First, users get some free usage.
- Second, if Genie Code usage exceeds the free monthly allowance, additional usage is billed in DBUs.
- Third, Genie One and Genie Agents are currently free for individual users under the promotional offer.
- Finally, SQL Warehouse compute, storage and cloud infrastructure are charged separately.
So, we need to understand that Genie AI usage and compute costs are two different things.
______________________________________________________________________________________________________________________________________________
2. How do Genie One, Genie Agents and Genie Code differ in billing treatment today?

______________________________________________________________________________________________________________________________________________

3. A finance lead asks, “If we set the Genie budget to $0, is Genie disabled?” What do you say?
______________________________________________________________________________________________________________________________________________

4. What happens to your budget strategy on February 1, 2027, when the promotions expire?
______________________________________________________________________________________________________________________________________________

* Budget design and governance

1.How would you design a budget framework for 5,000 users across developers, business analysts and automated service principals?

______________________________________________________________________________________________________________________________________________

2.The blog recommends “alerts before blocks.” Argue for it, then argue against it. When would you block?

______________________________________________________________________________________________________________________________________________

3.The blog recommends “alerts before blocks.” Argue for it, then argue against it. When would you block?

______________________________________________________________________________________________________________________________________________

4.How do you scope a budget, and how do you make sure it captures only Genie?

______________________________________________________________________________________________________________________________________________

5.All three Genie products share one budget tag. How do you handle a requirement to budget them differently?

______________________________________________________________________________________________________________________________________________

6.Are budgets a hard guarantee? How do you explain that to a CFO?

______________________________________________________________________________________________________________________________________________


* Observability and FinOps

1.Which system tables do you use for Genie cost analysis, and which filters are essential?
______________________________________________________________________________________________________________________________________________

2.How do you distinguish free from paid usage in the data?
______________________________________________________________________________________________________________________________________________

3.Why does the curated view use a LEFT JOIN to list_prices? What breaks with an INNER JOIN?
______________________________________________________________________________________________________________________________________________

4.The post warns about double-counting during the promotion. Explain the trap.
______________________________________________________________________________________________________________________________________________

5.Your list-price estimate shows $40K. Finance sees $31K on the invoice. What are the possible reasons?
______________________________________________________________________________________________________________________________________________

6.Why aggregate usage_quantity rather than trust raw rows?
______________________________________________________________________________________________________________________________________________

7.What does system.access.assistant_events cover, and why is it not your billing source?
______________________________________________________________________________________________________________________________________________


* Security, privacy and data sharing
1.Why publish curated views instead of granting analysts access to system tables?
2.The daily view exposes user_identity. What are your concerns before sharing it?
3.Who needs what permissions to create those views?

* Genie One MCP and agent integration
1.How would you expose Genie to external agents without losing governance?
2.On-behalf-of-user versus shared identity: which do you choose for interactive use, and what are the cost implications?
3.What is your migration advice for clients using /api/2.0/mcp/genie?

* Scenario and leadership questions
1.Genie costs spike 4x in a week. Walk me through your investigation.
2.The business says “cost controls will kill adoption.” How do you respond?
3.Design a chargeback model for Genie across 10 business units.
4.What KPIs would you put on a Genie adoption and cost dashboard?

 